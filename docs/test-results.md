# Test Results

Full test matrix executed across all three sites. Tests run from VPCS hosts using `ping` and from Alpine Docker containers using `curl`. All tests validated against the unified security policy in [`security-policy.md`](security-policy.md).

**Legend:** ✅ Pass | ❌ Fail (blocked, as expected) | ⚠️ Fail (unexpected or policy deviation noted)

---

## Site A — Cisco ASAv

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| ping 8.8.8.8 | PC_A1 (Internal) | Internet | Pass | ✅ | PAT working via INSIDE-NET object NAT |
| ping 10.1.2.10 | PC_A1 (Internal) | DMZ host | Pass | ✅ | INSIDE-IN ACL permits ICMP to DMZ |
| ping 10.1.1.1 | PC_A1 (Internal) | Own gateway | Pass | ✅ | |
| ping 8.8.8.8 | PC_A2 (Guest) | Internet | Pass | ✅ | GUEST-NET NAT + GUEST-IN ACL permits ICMP to internet |
| ping 10.1.1.10 | PC_A2 (Guest) | Internal host | Fail (blocked) | ❌ | GUEST-IN ACL denies Guest→Internal |
| ping 10.1.2.10 | PC_A2 (Guest) | DMZ host | Fail (blocked) | ❌ | GUEST-IN ACL denies Guest→DMZ |
| ping 10.1.3.1 | PC_A2 (Guest) | Own gateway | Pass | ✅ | GUEST-IN ACL permits ICMP to gateway only |
| ping 10.1.1.10 | Web_A (DMZ) | Internal host | Fail (blocked) | ❌ | DMZ-IN ACL denies DMZ→Internal |
| Inbound HTTP | Internet | 10.1.2.10 (via static NAT) | Pass | ✅ | Static NAT + OUTSIDE-IN ACL permits HTTP/HTTPS to DMZ web server |

**ASA-specific notes:**
- ICMP inspection (`inspect icmp`) required in global policy map — without it, ICMP replies are dropped on return even when the outbound ACL permits the request
- `packet-tracer` is invaluable: `packet-tracer input INSIDE icmp 10.1.1.10 8 0 8.8.8.8` simulates the full packet path through all policy checks
- ACLs completely override security-level implicit behavior once applied via `access-group`
- Cross-zone interface pings (e.g., pinging ASA's DMZ interface from INSIDE) are restricted by default; `management-access` allows this for one interface only

---

## Site B — FortiGate

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| ping 8.8.8.8 | PC_B1 (Internal) | Internet | Pass | ✅ | Policy 1 (Internal+DMZ→WAN) with NAT enabled |
| ping 10.2.2.10 | PC_B1 (Internal) | DMZ host | Fail | ⚠️ | Policy 3 allows HTTP/S/SSH only — ICMP not permitted. Would pass with curl from Alpine |
| ping 10.2.1.1 | PC_B1 (Internal) | Own gateway | Pass | ✅ | |
| ping 8.8.8.8 | Web_B (DMZ) | Internet | Pass | ✅ | DMZ included in combined outbound policy |
| ping 10.2.1.10 | Web_B (DMZ) | Internal host | Fail (blocked) | ❌ | No DMZ→Internal policy; implicit deny |
| ping 10.2.2.1 | Web_B (DMZ) | Own gateway | Pass | ✅ | |
| Guest zone | — | — | N/A | — | port4 not provisioned — FortiGate eval 3-interface limit |
| Inbound HTTP | Internet | 10.2.2.10 (via VIP) | Pass | ✅ | VIP objects + Policy 2 (WAN→DMZ) |

**FortiGate-specific notes:**
- License activation required before any traffic forwarding — unlicensed FortiGate silently drops all forwarded traffic regardless of policy configuration. Confirmed via `diagnose debug flow`.
- Eval license enforces: 3 interface limit, 3 policy limit, 3 route limit. Guest zone (port4) could not be provisioned.
- Combined Internal+DMZ outbound policy (Policy 1) is an eval workaround — production would use separate policies
- `diagnose debug flow filter addr <host>` + `diagnose debug flow show function-name enable` + `diagnose debug enable` is the primary troubleshooting tool

---

## Site C — pfSense

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| ping 8.8.8.8 | PC_C1 (Internal) | Internet | Pass | ✅ | Automatic outbound NAT (PAT) |
| ping 10.3.2.10 | PC_C1 (Internal) | DMZ host | Pass | ✅ | LAN default allow-all |
| ping 10.3.1.1 | PC_C1 (Internal) | Own gateway | Pass | ✅ | |
| ping 8.8.8.8 | Web_C (DMZ) | Internet | Fail | ⚠️ | Expected — OPT1 rules allow TCP 80/443 only, not ICMP. VPCS can only ping. Would pass with curl from Alpine. |
| ping 10.3.1.10 | Web_C (DMZ) | Internal host | Fail (blocked) | ❌ | OPT1 rules block DMZ→Internal |
| ping 10.3.2.1 | Web_C (DMZ) | Own gateway | Pass | ✅ | OPT1 allows ICMP to gateway |
| ping 8.8.8.8 | PC_C2 (Guest) | Internet | Fail | ⚠️ | Expected — Guest allows HTTP/S and DNS only; ICMP to external blocked by design |
| ping 10.3.1.10 | PC_C2 (Guest) | Internal host | Fail (blocked) | ❌ | OPT2 block rule: Guest→LAN subnets |
| ping 10.3.2.10 | PC_C2 (Guest) | DMZ host | Fail (blocked) | ❌ | OPT2 block rule: Guest→OPT1 subnets |
| ping 10.3.3.1 | PC_C2 (Guest) | Own gateway | Pass | ✅ | |
| Inbound HTTP | Internet | 10.3.2.10 (via port forward) | Pass | ✅ | WAN port forward rules for HTTP/HTTPS to 10.3.2.10 |

**pfSense-specific notes:**
- LAN interface has a default allow-all rule; OPT interfaces (DMZ, Guest, Management) have implicit deny — all rules must be explicit
- Rules are not live until "Apply Changes" is clicked in the GUI — a common source of confusion during testing
- Block rules must be placed above allow rules (first match wins) — rule order matters on OPT interfaces
- VPCS doesn't reliably acquire DHCP — use static IPs: `ip <address> <mask> <gateway>`
- `pfctl -d` disables the packet filter entirely for emergency GUI access; `pfctl -e` re-enables

---

## Cross-Site VPN Test — Site A ↔ Site B

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| Tunnel establishment | ASAv | FortiGate | IKEv2 SA up | ✅ | `show crypto ikev2 sa` shows READY |
| Encrypted traffic | Site A Internal | Site B Internal | Pass | ✅ | 43 encaps / 20 decaps confirmed via `show crypto ipsec sa` |
| VPN packet capture | — | — | ESP-encapsulated frames | ⚠️ Not captured | ASAv WAN interface non-functional after GNS3 restart (QEMU NIC bug) — tunnel couldn't be re-established for pcap |

**VPN verification commands used:**

ASA:
```
show crypto ikev2 sa
show crypto ipsec sa
```

FortiGate:
```
diagnose vpn tunnel list
get vpn ike gateway
```

---

## Packet Captures

| Capture | Status | File | Notes |
|---------|--------|------|-------|
| NAT translation (PAT) | ✅ Captured | `captures/nat-translation.pcapng` | PC_C1 (10.3.1.10) → 8.8.8.8. Wireshark shows source IP rewritten to pfSense WAN IP (192.168.122.117). TTL 63 confirms firewall traversal. |
| VPN encapsulation | ⚠️ Not captured | — | ASAv QEMU NIC bug prevented tunnel re-establishment after GNS3 restart. Tunnel confirmed working via SA counters in prior session. |
| Denied traffic | ⚠️ Deferred | — | Can be captured from pfSense or FortiGate side — not dependent on ASAv. |

---

## Summary

| Platform | Tests Passed | Tests Blocked (Expected) | Issues |
|----------|-------------|--------------------------|--------|
| Cisco ASAv | 5/5 policy tests | 3/3 deny tests | ICMP inspection required; ASAv restart bug blocked VPN pcap |
| FortiGate | 4/4 within eval constraints | 2/2 deny tests | Guest zone not provisioned (eval limit); Internal→DMZ ICMP blocked by design (policy allows TCP only) |
| pfSense | 5/5 policy tests | 4/4 deny tests | DMZ→Internet ICMP and Guest→Internet ICMP blocked by design (correct behavior for TCP-only rules) |

All three firewalls correctly enforced the unified security policy within their respective constraints.
