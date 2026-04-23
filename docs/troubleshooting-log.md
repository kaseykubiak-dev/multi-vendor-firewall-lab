# Troubleshooting Log

All 26 issues encountered and resolved during this lab. Documented as a reference for anyone attempting to reproduce the environment or running into the same problems in production.

---

## Environment / Platform

**Issue 1 — Hyper-V conflict with VMware Workstation**
- **Symptom:** VMware Workstation couldn't start VMs; hardware virtualization unavailable.
- **Root cause:** Windows had Hyper-V / Core Isolation (Memory Integrity) enabled, blocking VMware from accessing hardware virtualization.
- **Fix:** `bcdedit /set hypervisorlaunchtype off` + reboot. Memory Integrity alone wasn't enough — the full hypervisor needed to be disabled.
- **Side effect:** WSL2 and Docker Desktop will not work while this is set. Toggle back with `bcdedit /set hypervisorlaunchtype auto` + reboot when needed.

**Issue 2 — GNS3 VM network interface confusion**
- **Symptom:** Unclear which GNS3 VM interface to use for management vs. lab connectivity.
- **Root cause:** GNS3 VM has two relevant interfaces — eth0 (VMnet1, host-only) and eth1 (VMnet8, NAT). The management GUI uses eth0; eth1 (VMnet8) is reachable from the Windows host and is what provides NAT cloud connectivity.
- **Fix:** Confirmed via `ifconfig` on GNS3 VM. eth0 = 192.168.182.x (host-only); eth1 = 192.168.60.x (NAT).

---

## pfSense

**Issue 3 — Wrong pfSense installer**
- **Symptom:** Downloaded installer from pfsense.org and GNS3 couldn't use it.
- **Root cause:** pfsense.org now redirects to the Netgate online installer, which requires internet access during install and is not compatible with GNS3. GNS3 requires the legacy offline ISO.
- **Fix:** Use the legacy ISO from `https://atxfiles.netgate.com/mirror/downloads/` — specifically `pfSense-CE-2.7.2-RELEASE-amd64.iso`.

**Issue 4 — pfSense OPT interfaces implicit deny**
- **Symptom:** No traffic flowing through OPT1 (DMZ) or OPT2 (Guest) interfaces even after assigning IPs.
- **Root cause:** pfSense's LAN interface has a default allow-all rule. OPT interfaces (OPT1, OPT2, OPT3) have no default rules — all traffic is implicitly denied.
- **Fix:** Add explicit allow/deny rules to each OPT interface tab. Rules are not active until "Apply Changes" is clicked.

**Issue 5 — pfSense OPT3 management lockout**
- **Symptom:** After applying firewall rule changes on OPT3 (Management), GUI access at 192.168.60.200 was lost.
- **Root cause:** Applied rule changes that removed the implicit access on OPT3 without adding an explicit allow rule first.
- **Fix:** Console access → `pfctl -d` (disables packet filter entirely) → add allow-all rule on OPT3 → "Apply Changes" → `pfctl -e` (re-enables packet filter).

**Issue 6 — pfSense rules not taking effect**
- **Symptom:** Rule changes visible in GUI but traffic behavior unchanged.
- **Root cause:** pfSense rule changes require "Apply Changes" to become active. Also: rule reordering without applying left old permissive rules active.
- **Fix:** Always click "Apply Changes" after any rule modification. Verify rule order — block rules must be above allow rules (first match wins).

---

## FortiGate

**Issue 7 — Wrong Fortinet image downloaded**
- **Symptom:** FortiGate image booted but serial number started with `FFVM` instead of `FGVM`.
- **Root cause:** Downloaded FortiFirewall image instead of FortiGate image. The eval license activation process only works with FortiGate images (FGVM serial prefix).
- **Fix:** Re-download from support.fortinet.com → VM Images → Product: **FortiGate** (not FortiFirewall) → Platform: KVM.

**Issue 8 — FortiGate DNS source-ip blocking IP change**
- **Symptom:** Couldn't change FortiGate interface IPs — commands failed or DNS stopped working after IP change.
- **Root cause:** FortiGate DNS config had a `source-ip` setting bound to the old interface IP. Changing the interface IP invalidated the DNS source binding.
- **Fix:** `config system dns → unset source-ip → end` before changing interface IPs.

**Issue 9 — FortiGuard license activation rate limiting (HTTP 429)**
- **Symptom:** `execute vm-license` failed repeatedly; after multiple attempts, requests returned 429 Too Many Requests.
- **Root cause:** Multiple rapid activation attempts triggered Fortinet's rate limiter on the licensing server.
- **Fix:** Wait several hours for the rate limit to clear, then retry. The eventual successful `execute vm-license` worked on the first attempt after the wait.

**Issue 10 — FortiGate eval license activation failing (TLS handshake)**
- **Symptom:** `execute vm-license` returned `__upd_fix_rx_pkg[1009]-Failed, length=24, no res header.`
- **Root cause:** TLS handshake issue between the unlicensed VM's restricted cipher suite and Fortinet's licensing server. The guard.fortinet.com hostname referenced in some docs doesn't exist — actual licensing uses update.fortiguard.net.
- **Fix:** Resolved by waiting for rate limit to clear (Issue 9). The eventual successful attempt connected to the correct endpoint.

**Issue 11 — Unlicensed FortiGate silently dropping forwarded traffic**
- **Symptom:** Firewall policies configured and verified, but no traffic passing between zones.
- **Root cause:** With `License Status: Invalid`, FortiGate processes packets through the flow engine (DNAT check, route lookup) but drops all forwarded traffic before the policy engine evaluates them. Confirmed via `diagnose debug flow` — packets reached `iprope_dnat_check` and route lookup but never reached `iprope_fwd_check`.
- **Fix:** Activate the eval license. Traffic forwarding works immediately after license activation.
- **Note:** This is intentional Fortinet behavior, not a bug. Always verify `get system status` before troubleshooting a FortiGate that appears configured but passes no traffic.

**Issue 12 — FortiGate port4 VDOM error after license reboot**
- **Symptom:** After license activation and reboot, port4 lost its VDOM association and couldn't be configured.
- **Root cause:** License activation reboot reset some interface VDOM bindings.
- **Fix:** `config system interface → edit port4 → set vdom "root" → end`. Ultimately port4 couldn't be used anyway due to the 3-interface eval limit.

**Issue 13 — FortiGate 3-route limit dropping default route**
- **Symptom:** Hosts could reach the FortiGate gateway but couldn't get traffic out to the internet, even with policies in place.
- **Root cause:** FortiGate eval license enforces a 3-route limit. Connected routes count toward this limit. With 4 zone interfaces (port1-4), there were 4+ connected routes, exceeding the limit. The default route was silently ignored — packets found routes to connected networks but had no path to 0.0.0.0/0.
- **Fix:** License activation removed the route limit. Also resolved by reducing to 3 interfaces (removing port4 IP assignment).

---

## Cisco ASA

**Issue 14 — ASAv ICMP replies dropped**
- **Symptom:** Pings from INSIDE hosts to the internet left the firewall but replies never came back.
- **Root cause:** ASA does not track ICMP sessions by default. Pings match the outbound ACL permit and leave the firewall, but the return ICMP reply has no session table entry to match and is dropped.
- **Fix:** Add `inspect icmp` to the global policy map:
  ```
  policy-map global_policy
   class inspection_default
    inspect icmp
  ```

**Issue 15 — ACLs override security levels**
- **Symptom:** After applying ACLs to interfaces, traffic that should have been implicitly permitted by security levels was being dropped.
- **Root cause:** Once an `access-group` is applied to an interface, security level implicit behavior is completely replaced. The ACL becomes the sole authority — nothing is permitted unless explicitly allowed in the ACL.
- **Fix:** Ensure ACLs include all required permits before applying. Don't rely on security levels once ACLs are in use.

**Issue 16 — Broad ICMP permits in ACLs interfering with management-plane**
- **Symptom:** Adding blanket `permit icmp any any` rules caused unexpected behavior with cross-zone interface pings and management access.
- **Root cause:** Broad ICMP permits in interface ACLs can interfere with the ASA's management-plane traffic handling. The ASA treats traffic destined for its own interfaces differently from transit traffic.
- **Fix:** Remove broad ICMP permits. Keep only specific ICMP rules (e.g., permit ICMP from zone to own gateway IP only). Use `management-access` command if cross-zone interface pings are needed (limited to one interface at a time).

**Issue 17 — ASAv loses WAN connectivity after GNS3 restart (UNRESOLVED)**
- **Symptom:** After GNS3 VM suspend/resume, ASAv WAN interface stopped passing traffic. DHCP wouldn't assign; static IP assigned but couldn't ping gateway. ARP table populated correctly; interface showed up/up; `show asp drop` showed `l2_acl` and `acl-drop`.
- **Root cause:** QEMU virtual NIC state corruption after VM suspend/resume. Specific to ASAv — pfSense and FortiGate recovered cleanly from the same restart.
- **Attempted fixes:** Interface bounce, full node stop/start, delete and reimport node, delete and redraw cables, connect to separate NAT cloud. None resolved the issue.
- **Impact:** VPN packet capture couldn't be completed — tunnel couldn't be re-established. VPN was proven working via SA counters (43 encaps / 20 decaps) in the prior session.
- **Workaround:** None found. This appears to be a GNS3/ASAv QEMU platform-specific bug.

---

## Cross-Vendor VPN

**Issue 18 — VPN Phase 2 NO_PROPOSAL_CHOSEN**
- **Symptom:** Phase 1 (IKE SA) established. Phase 2 failed repeatedly.
- **Root cause:** ESP integrity mismatch (ASA sha-256, FortiGate eval forced sha-1) and PFS DH group mismatch.
- **Fix:** Set both sides to `des` + `sha-1`, disabled PFS on both sides.
- **Full detail:** See [`vpn-deep-dive.md`](vpn-deep-dive.md) — Issue 1.

**Issue 19 — Crypto map missing ACL reference**
- **Symptom:** `Crypto map VPNMAP seq 10 is incomplete due to missing ACL`.
- **Root cause:** Deleted and recreated the VPN-TRAFFIC ACL, which silently broke the crypto map's `match address` binding.
- **Fix:** Re-add `crypto map VPNMAP 10 match address VPN-TRAFFIC`.
- **Full detail:** See [`vpn-deep-dive.md`](vpn-deep-dive.md) — Issue 2.

**Issue 20 — VPN proxy ID mismatch**
- **Symptom:** Phase 2 still failing with matching crypto proposals.
- **Root cause:** FortiGate eval prevented setting specific proxy IDs — defaulted to 0.0.0.0/0. ASA had specific subnets in VPN-TRAFFIC ACL.
- **Fix:** Changed ASA ACL to `permit ip any4 any4`.
- **Full detail:** See [`vpn-deep-dive.md`](vpn-deep-dive.md) — Issue 3.

**Issue 21 — ipsec-spoof drop on ASA**
- **Symptom:** `packet-tracer` showed `Drop-reason: (ipsec-spoof) IPSEC Spoof detected`.
- **Root cause:** `packet-tracer` limitation — cannot simulate VPN decapsulation. Real traffic worked fine.
- **Fix:** Applied `sysopt connection permit-vpn`. Verified real tunnel with `show crypto ipsec sa` counters.
- **Full detail:** See [`vpn-deep-dive.md`](vpn-deep-dive.md) — Issue 4.

**Issue 22 — `ipsec-l2l` vs `ipsec-121` typo**
- **Symptom:** `tunnel-group` command failed or created an unexpected tunnel type.
- **Root cause:** Terminal font rendered lowercase letter `l` and number `1` identically. The command is `ipsec-l2l` (LAN-to-LAN), not `ipsec-121`.
- **Fix:** Type `ipsec-l2l` carefully; verify with `show running-config tunnel-group`.

**Issue 23 — FortiGate eval silently overriding VPN proposals**
- **Symptom:** Phase 2 continued failing even after setting matching proposals. FortiGate running config showed different values than configured.
- **Root cause:** FortiGate eval license silently overrode `des-sha256` to `des-md5 des-sha1`. DH groups forced to 20/21 regardless of configuration.
- **Fix:** Read back actual saved config from FortiGate (`show vpn ipsec phase1-interface`), then matched ASA to whatever FortiGate actually saved.
- **Full detail:** See [`vpn-deep-dive.md`](vpn-deep-dive.md) — Issue 5.

**Issue 24 — GNS3 VM NAT subnet change after restart**
- **Symptom:** All firewall WAN IPs changed after GNS3 VM restart. VPN peer address was wrong.
- **Root cause:** GNS3 VM's virbr0 bridge changed subnet from 192.168.42.0/24 to 192.168.122.0/24 after restart. All firewalls with DHCP WAN got new IPs. VPN peer addresses in the tunnel config pointed to old IPs.
- **Fix:** DHCP renewal on all firewall WAN interfaces, then update VPN peer addresses on both ASA (`tunnel-group` and `crypto map set peer`) and FortiGate (`set remote-gw`).

---

## DMZ Web Servers

**Issue 25 — DMZ web server Docker container exits immediately**
- **Symptom:** Docker container started and immediately exited. Console not accessible.
- **Root cause:** GNS3 Docker template had a blank start command field. The container ran the Dockerfile CMD, then exited with no persistent process.
- **Fix:** Set start command to `/bin/sh` in the GNS3 Docker template settings. This keeps a shell open so the container persists.

**Issue 26 — nginx config syntax error in DMZ web server**
- **Symptom:** `nginx` and `nginx -s reload` both failed with `unexpected "}" in /etc/nginx/http.d/default.conf:8`.
- **Root cause:** The Dockerfile echo commands produced a malformed nginx config — likely due to shell escaping issues when building the image.
- **Fix:** Manually rewrite `default.conf` on each container boot using echo:
  ```sh
  echo 'server {' > /etc/nginx/http.d/default.conf
  echo '    listen 80 default_server;' >> /etc/nginx/http.d/default.conf
  echo '    listen [::]:80 default_server;' >> /etc/nginx/http.d/default.conf
  echo '    root /var/lib/nginx/html;' >> /etc/nginx/http.d/default.conf
  echo '    index index.html;' >> /etc/nginx/http.d/default.conf
  echo '    location / {' >> /etc/nginx/http.d/default.conf
  echo '        try_files $uri $uri/ =404;' >> /etc/nginx/http.d/default.conf
  echo '    }' >> /etc/nginx/http.d/default.conf
  echo '}' >> /etc/nginx/http.d/default.conf
  nginx
  ```
- **Long-term fix:** Rebuild the Docker image on the GNS3 VM with a corrected nginx config and set start command to `/bin/sh -c "nginx && /bin/sh"`.

---

## Quick Reference: VPCS and Container Re-IP Commands

These are needed after every GNS3 restart since VPCS doesn't reliably acquire DHCP.

**Site A:**
```
PC_A1: ip 10.1.1.10 255.255.255.0 10.1.1.1
PC_A2: ip 10.1.3.10 255.255.255.0 10.1.3.1
```

**Site B:**
```
PC_B1: ip 10.2.1.10 255.255.255.0 10.2.1.1
```

**Site C:**
```
PC_C1: ip 10.3.1.10 255.255.255.0 10.3.1.1
PC_C2: ip 10.3.3.10 255.255.255.0 10.3.3.1
```

**DMZ web servers (all three — fix nginx then assign IP):**
```sh
# Fix nginx config (see Issue 26 above), then:
Web_A: ip addr add 10.1.2.10/24 dev eth0 && ip route add default via 10.1.2.1
Web_B: ip addr add 10.2.2.10/24 dev eth0 && ip route add default via 10.2.2.1
Web_C: ip addr add 10.3.2.10/24 dev eth0 && ip route add default via 10.3.2.1
```

**Syslog server:**
```sh
ip addr add 192.168.122.20/24 dev eth0
ip route add default via 192.168.122.1
rsyslogd
```
