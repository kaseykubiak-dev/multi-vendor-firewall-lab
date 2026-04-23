# VPN Deep Dive: Cross-Vendor IPsec (ASAv ↔ FortiGate)

This document covers the site-to-site IKEv2 IPsec tunnel between Site A (Cisco ASAv) and Site B (FortiGate). Cross-vendor VPN is one of the most technically demanding parts of this lab — it requires understanding both vendors' IKE/IPsec implementations and aligning them precisely. Every parameter mismatch produces a failed tunnel.

---

## How IPsec Works (Conceptual)

IPsec VPN negotiation happens in two phases:

**Phase 1 (IKE SA):** The two firewalls establish a secure management channel. They authenticate each other (via pre-shared key or certificate) and agree on encryption parameters for the management tunnel. This uses the IKE (Internet Key Exchange) protocol. Think of it as agreeing on a secure language before discussing anything sensitive.

**Phase 2 (IPsec SA / Child SA):** With the management channel secure, the firewalls negotiate parameters for the actual data encryption — the ESP (Encapsulating Security Payload) tunnel that carries user traffic. This is what protects packets moving between the two sites.

Both phases must agree on:
- **Encryption algorithm** — what cipher to use (AES-256, DES, etc.)
- **Integrity/hash algorithm** — how to verify packets weren't tampered with (SHA-256, SHA-1, MD5)
- **DH Group** — Diffie-Hellman group for key exchange (determines key strength)
- **Authentication method** — pre-shared key or certificates
- **Lifetime** — how long before renegotiation

If any parameter doesn't match, the tunnel fails. This is the single most common cause of VPN issues in cross-vendor deployments.

---

## Lab Topology

```
Site A (ASAv)                                    Site B (FortiGate)
192.168.122.130 (WAN) ═══════ IPsec ════════ 192.168.122.245 (WAN)

10.1.1.0/24 (Internal) ←── encrypted tunnel ──→ 10.2.1.0/24 (Internal)
```

Shared WAN: `192.168.122.0/24` (GNS3 VM NAT cloud / virbr0)

---

## Negotiated Parameters

| Parameter | Target (production) | Actual (lab) | Reason for deviation |
|-----------|--------------------|--------------|--------------------|
| IKE version | IKEv2 | IKEv2 | ✅ Matched |
| Phase 1 encryption | AES-256 | DES | FortiGate eval limits to DES only |
| Phase 1 integrity | SHA-256 | SHA-1 | FortiGate eval silently downgraded |
| DH Group | Group 14 | Group 20 (ECP384) | FortiGate eval forced group 20/21 |
| Phase 2 encryption | AES-256 | DES | FortiGate eval limit |
| Phase 2 integrity | SHA-256 | SHA-1 | FortiGate eval silently downgraded |
| PFS | Enabled | Disabled | DH group alignment failures; disabled to bring tunnel up |
| Authentication | Pre-shared key | Pre-shared key | ✅ Matched |
| Phase 1 lifetime | 86400 sec | 86400 sec | ✅ Matched |
| Phase 2 lifetime | 43200 sec | 43200 sec | ✅ Matched |
| Proxy IDs | Specific subnets | 0.0.0.0/0 ↔ 0.0.0.0/0 | FortiGate eval prevented setting specific proxy IDs |

---

## ASAv Configuration

```
! ============================================================
! PHASE 1: IKEv2 Policy
! Defines acceptable encryption parameters for the management
! tunnel. ASA tries policies lowest-number first until a match.
! ============================================================
crypto ikev2 policy 10
 encryption des
 integrity sha
 group 20
 prf sha
 lifetime seconds 86400

! ============================================================
! PHASE 1: Tunnel Group (Peer Definition)
! Defines the remote peer and pre-shared key.
! "ipsec-l2l" = IPsec LAN-to-LAN (site-to-site).
! ============================================================
tunnel-group <FORTIGATE-WAN-IP> type ipsec-l2l
tunnel-group <FORTIGATE-WAN-IP> ipsec-attributes
 ikev2 local-authentication pre-shared-key <PSK-PLACEHOLDER>
 ikev2 remote-authentication pre-shared-key <PSK-PLACEHOLDER>

! ============================================================
! PHASE 2: IPsec Proposal (ESP Parameters)
! Defines encryption for actual user data inside the tunnel.
! Separate from Phase 1 — Phase 1 protects the negotiation,
! Phase 2 protects the data.
! ============================================================
crypto ipsec ikev2 ipsec-proposal VPN-PROPOSAL
 protocol esp encryption des
 protocol esp integrity sha-1

! ============================================================
! CRYPTO MAP: Ties everything together
! - WHICH traffic to encrypt (match address → ACL)
! - WHO to send it to (set peer)
! - HOW to encrypt it (set ipsec-proposal)
! - WHICH interface to apply to (crypto map interface)
! ============================================================
crypto map VPNMAP 10 match address VPN-TRAFFIC
crypto map VPNMAP 10 set peer <FORTIGATE-WAN-IP>
crypto map VPNMAP 10 set ikev2 ipsec-proposal VPN-PROPOSAL
crypto map VPNMAP interface OUTSIDE

! ============================================================
! INTERESTING TRAFFIC ACL
! Defines what traffic triggers VPN and gets encrypted.
! Using any4/any4 because FortiGate eval can't set specific
! proxy IDs — both sides must use 0.0.0.0/0.
! Production: use specific subnets (10.1.1.0/24 ↔ 10.2.1.0/24)
! ============================================================
access-list VPN-TRAFFIC extended permit ip any4 any4

! ============================================================
! NAT EXEMPTION (Critical)
! Without this, VPN traffic gets PAT'd to the ASA's WAN IP,
! breaking the tunnel — the remote site expects the original
! internal source IP.
! "no-proxy-arp route-lookup" are required options.
! ============================================================
object network SITE-A-Internal
 subnet 10.1.1.0 255.255.255.0
object network SITE-B-Internal
 subnet 10.2.1.0 255.255.255.0

nat (INSIDE,OUTSIDE) source static SITE-A-Internal SITE-A-Internal \
 destination static SITE-B-Internal SITE-B-Internal \
 no-proxy-arp route-lookup

! ============================================================
! ENABLE IKEv2 ON OUTSIDE INTERFACE
! ============================================================
crypto ikev2 enable OUTSIDE

! ============================================================
! BYPASS ACL FOR VPN TRAFFIC
! Tells ASA to skip the OUTSIDE-IN ACL for decrypted VPN
! traffic. Without this, decrypted packets hit the inbound ACL
! and may be denied.
! ============================================================
sysopt connection permit-vpn

! ============================================================
! ICMP INSPECTION (Required for ping through tunnel)
! ============================================================
policy-map global_policy
 class inspection_default
  inspect icmp
```

**ASA VPN architecture:** Component-based. Each piece (IKE policy, tunnel group, IPsec proposal, crypto map, ACL, NAT exemption) is configured independently and referenced by name. The crypto map ties them all together. Most verbose approach but gives maximum granular control over every parameter.

---

## FortiGate Configuration

```
! ============================================================
! PHASE 1: IKE SA Configuration
! Creates a virtual tunnel interface that other config
! (policies, routes) references by name.
! ============================================================
config vpn ipsec phase1-interface
edit "SiteA-VPN"
 set interface "port1"
 set peertype any
 set proposal des-sha1
 set remote-gw <ASAv-WAN-IP>
 set psksecret <PSK-PLACEHOLDER>
 set ike-version 2
 set keylife 86400
next
end

! NOTE: The eval license overrides proposal settings.
! Specifying des-sha256 saves as des-md5 des-sha1.
! DH groups are forced to 20/21 regardless of configuration.
! Always verify with: show vpn ipsec phase1-interface

! ============================================================
! PHASE 2: IPsec SA Configuration
! ============================================================
config vpn ipsec phase2-interface
edit "SiteA-VPN-P2"
 set phase1name "SiteA-VPN"
 set proposal des-sha1
 set pfs disable
next
end

! NOTE: src-subnet/dst-subnet (proxy IDs) cannot be set on
! the FortiGate eval — defaults to 0.0.0.0/0 ↔ 0.0.0.0/0.
! This is why the ASA's VPN-TRAFFIC ACL uses any4/any4.

! ============================================================
! FIREWALL POLICIES (VPN traffic requires explicit policies)
! FortiGate requires policies referencing the tunnel interface
! to permit traffic in/out of the VPN.
! ============================================================
config firewall policy
edit 1
 set srcintf "port2" "port3" "SiteA-VPN"
 set dstintf "port1" "SiteA-VPN"
 set action accept
 set srcaddr "all"
 set dstaddr "all"
 set schedule "always"
 set service "ALL"
 set nat enable
next
end

! ============================================================
! STATIC ROUTE (Required — route-based VPN)
! FortiGate must know that Site A's internal subnet is
! reachable through the tunnel interface.
! ============================================================
config router static
edit 2
 set dst 10.1.1.0 255.255.255.0
 set device "SiteA-VPN"
next
end
```

**FortiGate VPN architecture:** Interface-based (route-based VPN). Phase 1 creates a virtual tunnel interface that behaves like any other network interface. You then create firewall policies and static routes referencing that interface. If you understand FortiGate interfaces and policies, VPN configuration follows the same logic — more intuitive than ASA's component-based approach.

---

## Architecture Comparison

| Aspect | Cisco ASA | FortiGate |
|--------|-----------|-----------|
| VPN model | Crypto map (policy-based) | Tunnel interface (route-based) |
| Traffic selection | ACL defines "interesting traffic" | Static route + firewall policy |
| Tunnel representation | No dedicated interface | Virtual tunnel interface |
| Firewall policy | `sysopt permit-vpn` or explicit ACL | Explicit policies on tunnel interface |
| NAT handling | Explicit twice-NAT exemption required | No NAT on VPN policy (NAT disabled per-policy) |
| Route requirement | Not needed — crypto map drives traffic | Static route required to remote subnet |
| Config components | 6+ (IKE policy, tunnel group, proposal, crypto map, ACL, NAT exemption) | 3 (phase1, phase2, policy + route) |
| Troubleshooting | `packet-tracer`, `debug crypto ikev2`, `show crypto ipsec sa` | `diagnose vpn ike log-filter`, `diagnose debug application ike`, `diagnose vpn tunnel list` |

---

## Troubleshooting Journey

Every issue below was encountered during this lab. Each one is representative of real cross-vendor VPN deployments.

### Issue 1: Phase 2 NO_PROPOSAL_CHOSEN

**Symptom:** Phase 1 (IKE SA) came up. Phase 2 failed repeatedly with `NO_PROPOSAL_CHOSEN`.

**Root cause #1:** ESP integrity mismatch. ASA had `sha-256`; FortiGate eval silently saved as `sha-1`. Even with matching config on both sides, FortiGate's proposal was actually different from what was configured.

**Root cause #2:** PFS DH group mismatch. FortiGate Phase 2 had PFS enabled with DH group 20/21. ASA had no PFS configured. When PFS was added to the ASA, the groups still didn't align.

**Fix:** Set both sides to `des` + `sha-1`, disabled PFS on both sides.

**Lesson:** On FortiGate eval, always verify what the config actually saved — `show vpn ipsec phase1-interface` and `show vpn ipsec phase2-interface`. What you configured and what saved are not always the same.

---

### Issue 2: Crypto Map Missing ACL Reference

**Symptom:** ASA debug showed `Crypto map VPNMAP seq 10 is incomplete due to missing ACL`. The `Expected Policies:` section was empty — the ASA couldn't determine what traffic to encrypt.

**Root cause:** The VPN-TRAFFIC ACL was deleted and recreated. This silently broke the `crypto map VPNMAP 10 match address VPN-TRAFFIC` binding. The crypto map retained the `match address` command referencing the ACL name, but because the ACL didn't exist, the binding was invalid.

**Fix:** Re-add `crypto map VPNMAP 10 match address VPN-TRAFFIC` and verify with `show running-config crypto map`.

**Lesson:** On ASA, deleting an ACL that a crypto map references can silently break the crypto map. Always run `show running-config crypto map` after any ACL changes when VPN is configured.

---

### Issue 3: Proxy ID Mismatch

**Symptom:** Phase 1 up. Phase 2 failed even with matching crypto proposals.

**Root cause:** FortiGate eval couldn't set specific proxy IDs (src-subnet/dst-subnet). It proposed `0.0.0.0/0 ↔ 0.0.0.0/0`. The ASA's VPN-TRAFFIC ACL specified `10.1.1.0/24 ↔ 10.2.1.0/24`. The proxy IDs didn't match, so Phase 2 never completed.

**Fix:** Changed ASA's VPN-TRAFFIC ACL to `permit ip any4 any4` to match the FortiGate's `0.0.0.0/0` proposal.

**Lesson:** Proxy IDs must match between peers. In production, both sides should use specific subnets. When troubleshooting Phase 2 failures where proposals match but the tunnel still won't come up, proxy IDs are the next thing to check.

---

### Issue 4: ipsec-spoof Drop (False Positive)

**Symptom:** `packet-tracer` on the ASA showed all checks passing, then `Drop-reason: (ipsec-spoof) IPSEC Spoof detected` at the end.

**Root cause:** `packet-tracer` cannot simulate VPN decapsulation. It sees traffic arriving on OUTSIDE with internal source IPs (10.2.1.x) and flags it as spoofed — because without simulating the VPN, it looks like an internal IP spoofed on the outside interface. Real VPN traffic goes through decapsulation first.

**Fix:** `sysopt connection permit-vpn` — tells the ASA to bypass the inbound ACL and anti-spoof checks for traffic decrypted from a VPN tunnel. The packet-tracer still shows the error, but real traffic passes successfully.

**Lesson:** `packet-tracer` has known limitations for VPN traffic. It's useful for policy verification but can't simulate the full VPN decapsulation path. Always verify actual tunnel health with `show crypto ipsec sa` — if encaps and decaps counters are incrementing, the tunnel is working regardless of what packet-tracer shows.

---

### Issue 5: FortiGate Eval Silently Overriding VPN Proposals

**Symptom:** Phase 2 still failing after setting matching proposals on both sides. `show vpn ipsec phase2-interface` on FortiGate showed different values than what was configured.

**Root cause:** The FortiGate eval license silently downgraded `des-sha256` to `des-md5 des-sha1`. DH groups were forced to 20/21 regardless of configuration. The FortiGate accepted the config commands without error but didn't actually apply them.

**Fix:** Read back the actual saved config from FortiGate and matched the ASA to whatever FortiGate actually saved.

**Lesson:** When troubleshooting cross-vendor VPN, don't assume the config you entered is the config that's active. Always read back the actual running config on both sides and align from there.

---

## Verification Commands

### ASA

```
show crypto ikev2 sa              ! Phase 1 status — look for READY
show crypto ikev2 sa detail       ! Detailed Phase 1 with parameters
show crypto ipsec sa              ! Phase 2 — check #pkts encaps / #pkts decaps
show running-config crypto map    ! Verify crypto map is complete
show running-config tunnel-group  ! Verify peer and PSK config
debug crypto ikev2 platform 127   ! Live Phase 1/2 negotiation debug
debug crypto ikev2 protocol 127   ! Protocol-level debug
undebug all                       ! Stop all debugging
packet-tracer input OUTSIDE tcp 10.2.1.10 12345 10.1.1.10 80
```

### FortiGate

```
show vpn ipsec phase1-interface        ! Verify Phase 1 config as saved
show vpn ipsec phase2-interface        ! Verify Phase 2 config as saved
diagnose vpn ike log-filter dst-addr4 <ASA-WAN-IP>
diagnose debug application ike -1      ! Enable IKE debug
diagnose debug enable                  ! Start debug output
diagnose debug disable                 ! Stop debug
diagnose debug reset                   ! Clear debug config
diagnose vpn tunnel list               ! Show active tunnels
diagnose vpn tunnel flush              ! Clear all tunnel SAs (force renegotiation)
get vpn ike gateway                    ! Show IKE gateway status
```

---

## Tunnel Confirmation

ASA `show crypto ipsec sa` output confirmed:
- `#pkts encaps: 43` — ASA encrypted and sent 43 packets to FortiGate
- `#pkts decaps: 20` — ASA received and decrypted 20 packets from FortiGate
- `Transform: esp-des esp-sha-hmac` — DES + SHA-1 confirmed
- Both inbound and outbound SPIs active

FortiGate IKE debug confirmed:
- `add IPsec SA: SPIs=55bf2362/f847e197` — Phase 2 SA created
- `sending SNMP tunnel UP trap` — Tunnel confirmed up
- `static tunnel up event` — Tunnel interface operational
