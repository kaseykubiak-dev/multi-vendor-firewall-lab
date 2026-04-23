# Multi-Vendor Firewall Lab — Implementation Log

**Date:** April 22-23, 2026  
**Status:** Phase 3 COMPLETE. Phase 4 partially complete (NAT capture done, VPN proven via SA counters). Ready for Cowork handoff for Phase 5 (comparative analysis) and Phase 6 (packaging).  
**Platform:** GNS3 2.2.58.1 + GNS3 VM (VMware Workstation Pro)

---

## What Was Accomplished Today

### 1. GNS3 Environment Setup — COMPLETE

**GNS3 GUI Client**
- Installed GNS3 2.2.58.1 (all-in-one Windows installer)
- Bundled Wireshark, Npcap, VPCS, Dynamips installed with defaults

**VMware Workstation Pro**
- Installed (free personal license from Broadcom)
- Hyper-V conflict resolved — `bcdedit /set hypervisorlaunchtype off` required
  - Windows had Hyper-V/Core Isolation enabled, blocking VMware hardware virtualization
  - Memory Integrity alone wasn't enough; full hypervisor disable was needed
  - **Impact:** WSL2 and Docker Desktop will not work while this is set. Toggle back with `bcdedit /set hypervisorlaunchtype auto` + reboot if needed.

**GNS3 VM**
- Imported GNS3 VM 2.2.58.1 (VMware version)
- Configured: 4 CPU cores, 8GB RAM (can increase to 12-16GB when running all three firewalls)
- KVM support confirmed: True
- Qemu version: 8.0.4
- VM network mapping:
  - **eth0** = VMnet1 (Host-only, 192.168.182.0/24) — GNS3 management
  - **eth1** = VMnet8 (NAT, 192.168.60.0/24) — reachable from Windows host
  - **virbr0** = 192.168.42.0/24 — GNS3 internal NAT cloud network
- GNS3 VM IP: 192.168.182.128 (eth0), 192.168.60.128 (eth1)

**Connectivity Verified**
- GNS3 GUI connected to GNS3 VM (green status indicator)
- VPCS smoke test passed — console accessible

---

### 2. pfSense (Site C) — INSTALLED & WORKING

**Image Details**
- Version: pfSense CE 2.7.2
- Source: https://atxfiles.netgate.com/mirror/downloads/ (legacy offline ISO)
  - Note: pfsense.org now redirects to Netgate Installer (online installer) which is NOT what GNS3 expects. Must use the legacy `pfSense-CE-2.7.2-RELEASE-amd64.iso` from the mirror.
- Virtual disk: empty100G.qcow2 (from GNS3 SourceForge)

**GNS3 Import**
- Imported via: File → New Template → Install from GNS3 server → search "pfSense"
- Qemu binary: `/bin/qemu-system-x86_64 (v8.0.4)`
- RAM: 1024MB
- Console type: VNC for install, switch to telnet after

**Installation**
- Booted from ISO, selected Auto (UFS) partitioning, Entire Disk
- Installation completed, rebooted
- ISO removed from cdrom after install (right-click → Configure → HDD tab)
- Default credentials: admin / pfsense
- Default LAN port: em1

**Status:** Fully operational, interfaces and firewall rules configured

**Configuration Completed:**

Interfaces assigned and IP'd from console:
- WAN (em0): DHCP → 192.168.42.117/24
- LAN (em1 — Internal): 10.3.1.1/24, DHCP pool 10.3.1.100-200
- OPT1 (em2 — DMZ): 10.3.2.1/24, DHCP pool 10.3.2.100-200
- OPT2 (em3 — Guest): 10.3.3.1/24, DHCP pool 10.3.3.100-200
- OPT3 (em4 — Management): 192.168.60.200/24 (connected to Cloud eth1 for Windows GUI access)

GUI Access: http://192.168.60.200 from Windows host (admin/pfsense)

Firewall Rules Configured:
- **WAN:** Default block private/bogon networks kept. Added inbound HTTP (80) and HTTPS (443) to DMZ web server 10.3.2.10
- **LAN (Internal):** Default allow-all rule (pfSense built-in)
- **OPT1 (DMZ):** Allow outbound HTTP/HTTPS only. Allow ICMP to gateway.
- **OPT2 (Guest):** Block Guest→Internal (LAN subnets). Block Guest→DMZ (OPT1 subnets). Allow HTTP, HTTPS, DNS, ICMP only.
- **OPT3 (Management):** Allow all (lab management access)

NAT: Automatic outbound NAT (pfSense default) — PAT working, Internal hosts can reach 8.8.8.8

**Test Results — All Verified:**

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| ping 8.8.8.8 | PC_C1 (Internal) | Internet | Pass | PASS | |
| ping 10.3.2.10 | PC_C1 (Internal) | DMZ host | Pass | PASS | |
| ping 10.3.1.1 | PC_C1 (Internal) | Own gateway | Pass | PASS | |
| ping 8.8.8.8 | Web_C (DMZ) | Internet | Fail | FAIL | Expected — DMZ rules allow TCP 80/443 only, not ICMP. VPCS can only ping. Would pass with curl from Alpine. |
| ping 10.3.1.10 | Web_C (DMZ) | Internal host | Fail | FAIL (blocked) | |
| ping 10.3.2.1 | Web_C (DMZ) | Own gateway | Pass | PASS | |
| ping 8.8.8.8 | PC_C2 (Guest) | Internet | Fail | FAIL | Expected — Guest allows HTTP/S and DNS only, ICMP to external blocked by design |
| ping 10.3.1.10 | PC_C2 (Guest) | Internal host | Fail | FAIL (blocked) | |
| ping 10.3.2.10 | PC_C2 (Guest) | DMZ host | Fail | FAIL (blocked) | |
| ping 10.3.3.1 | PC_C2 (Guest) | Own gateway | Pass | PASS | |

Key Lessons Learned:
- pfSense LAN has default allow-all; OPT interfaces have implicit deny (no rules = no traffic)
- OPT3 management interface needed explicit allow rule or GUI access is lost on Apply Changes
- Rule order matters: block rules must be above allow rules (first match wins)
- VPCS doesn't reliably grab DHCP — use static IPs (`ip 10.3.1.10 255.255.255.0 10.3.1.1`)
- pfSense rules aren't live until "Apply Changes" is clicked
- Port range 80-443 is overly permissive (includes ports 81-442); use individual port rules instead
- webConfigurator reverted to HTTP for lab simplicity (can re-enable HTTPS later)
- `pfctl -d` temporarily disables all filtering for emergency GUI access; `pfctl -e` re-enables

---

### 3. FortiGate (Site B) — CONFIGURED & OPERATIONAL

**Image Details**
- Version: FortiGate-VM64-KVM v7.6.6, build 3652 (GA.M)
- Source: support.fortinet.com → Download → VM Images → Product: FortiGate → Platform: KVM
- Serial Number: FGVMEVAVYYOYQE4D (FGVM = correct FortiGate image)
- RAM: 1024MB (eval limit: 1 CPU, 2GB max)

**CRITICAL MISTAKE ENCOUNTERED:** Initially downloaded FortiFirewall image instead of FortiGate image. FortiFirewall serial numbers start with `FFVM`, FortiGate with `FGVM`. The eval license activation only works with FortiGate images. Had to re-download and re-import the correct image.

**License Activation — RESOLVED**

Multiple activation methods attempted before success:

1. **CLI activation (`execute vm-license`)** — Failed repeatedly
   - Error: `__upd_fix_rx_pkg[1009]-Failed, length=24, no res header.`
   - Root cause: TLS handshake issue between unlicensed VM's low-encryption cipher suite and Fortinet's licensing server
   - DNS for `guard.fortinet.com` does not resolve (confirmed non-existent domain via Windows nslookup)
   - DNS for `update.fortiguard.net` and `service.fortiguard.net` DOES resolve and is pingable

2. **GUI activation (https://192.168.60.100)** — Failed
   - Blank white page after login — GUI cannot fully render without valid license

3. **Manual registration via support.fortinet.com** — Failed
   - Eval serial numbers (`FGVMEV...`) cannot be registered through the portal

4. **Rate limiting (HTTP 429)** — Hit after multiple rapid attempts

5. **RESOLVED:** After waiting several hours for the rate limit to clear, `execute vm-license` succeeded. The licensing server accepted the request and the license was installed with a reboot.

**MAJOR FINDING: Unlicensed FortiGate VMs silently drop forwarded traffic.**
- With `License Status: Invalid`, the FortiGate accepts packets, processes them through the flow engine (DNAT check, route lookup), but silently drops them before the policy engine evaluates them
- Firewall policies can be created and saved, but no traffic is actually forwarded between interfaces
- The FortiGate itself can ping the internet (local-out traffic works), but host traffic through the firewall is blackholed
- This is likely intentional by Fortinet to prevent production use of unlicensed VMs
- Confirmed by flow debug: packets hit `iprope_dnat_check` and `__vf_ip_route_input_rcu` but never reach `iprope_fwd_check` (policy matching)
- Once license was activated (`License Status: Valid`), traffic forwarding worked immediately
- **This is a significant finding for the comparative analysis** — demonstrates that FortiGate VM licensing is not just a feature gate but a fundamental forwarding control

**Eval License Limitations (Enforced):**
- **3-interface limit (hard enforced):** Cannot configure port4 (Guest). Adding a 4th interface fails with `Attribute 'interface' MUST be set`. System-created interfaces (naf.root, l2t.root, ssl.root, fortilink, default-mesh) may count toward this limit.
- **3-policy limit:** Must combine policies strategically. Internal and DMZ outbound combined into a single multi-source-interface policy.
- **3-route limit (hard enforced):** Connected routes count. With 4 interfaces (port1-4), there are 4+ connected routes, exceeding the limit. Confirmed via flow debug — packets found route but were silently dropped. Removing port4 IP reduced route count and allowed forwarding (before license activation).
- 1 CPU, 2GB RAM max
- Low encryption only (except GUI management)
- No FortiCare support
- One eval license per FortiCloud account

**Configuration Completed:**

Interfaces:
- port1 (WAN): DHCP → 192.168.42.245/24, alias "WAN"
- port2 (Internal): 10.2.1.1/24, alias "Internal"
- port3 (DMZ): 10.2.2.1/24, alias "DMZ"
- port4 (Guest): NOT PROVISIONED — eval 3-interface limit prevents configuration

Firewall Policies (3 of 3 used):
```
Policy 1: "Internal_DMZ_to_WAN"
  srcintf: port2, port3  (Internal + DMZ combined — eval workaround)
  dstintf: port1
  service: ALL
  nat: enable
  Note: In production, these would be separate policies with DMZ
        restricted to specific update destinations only.

Policy 2: "WAN_to_DMZ"
  srcintf: port1
  dstintf: port3
  service: HTTP, HTTPS
  nat: disabled

Policy 3: "Internal_to_DMZ"
  srcintf: port2
  dstintf: port3
  service: HTTP, HTTPS, SSH
  nat: disabled
```

Guest zone: No policy = implicit deny. Interface not provisioned due to eval limit.

NAT: Per-policy NAT (`set nat enable` on Policy 1) — FortiGate handles PAT within the firewall policy, not as a separate NAT table. This is a key architectural difference from pfSense (automatic outbound NAT) and ASA (explicit NAT objects).

**Key Lessons Learned:**
- FortiGate uses port1 for WAN; pfSense uses em0. Easy to confuse when switching between vendors.
- FortiGate saves config immediately on `next`/`end` — no `write memory` needed (unlike Cisco)
- NAT is per-policy in FortiGate, not a separate configuration section
- Unlicensed FortiGate VMs will not forward traffic — policies can be created but packets are blackholed
- The 3-interface, 3-policy, and 3-route limits are all hard-enforced on the eval license
- Multi-source-interface policies (`set srcintf "port2" "port3"`) are a valid workaround for the policy limit
- VDOM must be explicitly set on interfaces after license activation reboot (`set vdom "root"`)
- `diagnose debug flow` is essential for troubleshooting — shows exactly where packets are dropped in the forwarding pipeline

**FortiGuard settings applied:**
```
config system fortiguard
  set interface-select-method specify
  set interface port1
  set update-server-location us
end
```

**Status:** Fully operational within eval constraints. WAN, Internal, and DMZ zones configured and verified. Internal and DMZ hosts can reach the internet via NAT. Guest zone not provisioned due to 3-interface eval limit.

**Test Results — All Verified:**

| Test | From | To | Expected | Result | Notes |
|------|------|----|----------|--------|-------|
| ping 8.8.8.8 | PC_B1 (Internal) | Internet | Pass | PASS | NAT working via combined policy |
| ping 10.2.2.10 | PC_B1 (Internal) | DMZ host | Fail | FAIL | Expected — Policy 3 allows HTTP/S/SSH only, not ICMP. Would pass with curl from Alpine. |
| ping 10.2.1.1 | PC_B1 (Internal) | Own gateway | Pass | PASS | |
| ping 8.8.8.8 | Web_B (DMZ) | Internet | Pass | PASS | DMZ included in combined outbound policy with NAT |
| ping 10.2.1.10 | Web_B (DMZ) | Internal host | Fail | FAIL (blocked) | No DMZ→Internal policy, implicit deny |
| ping 10.2.2.1 | Web_B (DMZ) | Own gateway | Pass | PASS | |

Note: No Guest zone tests — port4 not provisioned due to eval 3-interface limit.

---

### 4. Cisco ASAv (Site A) — CONFIGURED & OPERATIONAL

**Image Details**
- Version: Cisco ASA 9.14(1)30
- Source: Obtained through C Spire Cisco service contract
- Serial Number: 9AS59M0HU9M
- RAM: 2048MB
- License: Smart Licensing — Unlicensed (throughput limited to 100 Kbps)
- First boot takes 10-20 minutes with double-reboot cycle — this is normal ASAv behavior

**Licensing Note:**
Unlike the FortiGate, the ASAv **does forward traffic when unlicensed**. The only restriction is a 100 Kbps throughput cap, which is slow but fully functional for lab testing. This is a significant vendor difference: FortiGate blackholes all forwarded traffic without a license, while ASA throttles but permits it.

**Configuration Completed:**

Interfaces (with ASA security levels):
```
interface GigabitEthernet0/0
 nameif OUTSIDE
 security-level 0
 ip address dhcp setroute
 no shutdown

interface GigabitEthernet0/1
 nameif INSIDE
 security-level 100
 ip address 10.1.1.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/2
 nameif DMZ
 security-level 50
 ip address 10.1.2.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/3
 nameif GUEST
 security-level 10
 ip address 10.1.3.1 255.255.255.0
 no shutdown
```

**ASA Security Levels — Unique to Cisco ASA:**
- Security levels (0-100) define trust hierarchy
- Traffic flows from higher to lower security levels by default without an ACL
- Traffic from lower to higher security levels requires explicit ACL permit
- OUTSIDE=0 (untrusted), GUEST=10 (low trust), DMZ=50 (semi-trusted), INSIDE=100 (fully trusted)
- This is fundamentally different from pfSense (no trust hierarchy, all rules explicit) and FortiGate (zone-based with policies, no implicit directional trust)

**NAT Configuration — Auto-NAT (object-based):**
```
object network INSIDE-NET
 subnet 10.1.1.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface

object network DMZ-NET
 subnet 10.1.2.0 255.255.255.0
 nat (DMZ,OUTSIDE) dynamic interface

object network GUEST-NET
 subnet 10.1.3.0 255.255.255.0
 nat (GUEST,OUTSIDE) dynamic interface
```

**How ASA Auto-NAT Works:**
1. `object network INSIDE-NET` — Creates a named container representing a group of IPs
2. `subnet 10.1.1.0 255.255.255.0` — Defines the object as all hosts on 10.1.1.0/24
3. `nat (INSIDE,OUTSIDE) dynamic interface` — The NAT rule, broken down:
   - `nat` — defining a NAT translation
   - `(INSIDE,OUTSIDE)` — direction: traffic entering INSIDE interface, exiting OUTSIDE interface
   - `dynamic` — use dynamic PAT (many-to-one, port-based translation)
   - `interface` — translate source IP to the OUTSIDE interface's own IP address
4. Each subnet needs its own object and NAT rule — ASA won't apply one object's NAT to another subnet's traffic

**NAT Model Comparison (Key Portfolio Talking Point):**

| Aspect | pfSense | FortiGate | Cisco ASA |
|--------|---------|-----------|-----------|
| Outbound PAT setup | Automatic — zero config | Per-policy toggle (`set nat enable`) | Explicit network objects + NAT rules |
| Config complexity | None | Minimal (1 line per policy) | Most verbose (object + subnet + nat rule per subnet) |
| Granularity | Low — all-or-nothing auto NAT | Medium — per-policy control | High — per-object, per-direction, supports twice-NAT |
| NAT rule location | Separate NAT settings page | Inside firewall policy | Inside network object (auto-NAT) or separate rule (twice-NAT) |
| Best suited for | Small offices, quick deployments | Mid-size with policy-based control | Complex enterprise with granular NAT requirements |

The ASA also supports **twice-NAT** (manual NAT) for scenarios requiring both source and destination translation in a single rule, giving the most granular control of any platform. Auto-NAT is cleaner for straightforward PAT like this lab uses.

**Config Persistence:**
ASA requires `write memory` to save running config to startup config — changes are lost on reboot without this command. This differs from FortiGate (auto-saves on `next`/`end`) and pfSense (saves on "Apply Changes").

| Vendor | Config Persistence Model |
|--------|-------------------------|
| pfSense | Saves on "Apply Changes" click in GUI |
| FortiGate | Auto-saves immediately on `next`/`end` |
| Cisco ASA | Must run `write memory` — running config is separate from startup config |

Cisco's model provides a safety net: if you make a mistake, you can `reload` to revert to the last saved config. FortiGate's auto-save means every change is permanent immediately.

**Status:** Fully operational. All four zones configured, ACLs applied, NAT working, traffic verified.

**ACL Configuration:**
```
! INSIDE interface ACL
access-list INSIDE-IN extended permit ip 10.1.1.0 255.255.255.0 any
access-list INSIDE-IN extended permit tcp 10.1.1.0 255.255.255.0 10.1.2.0 255.255.255.0 eq 80
access-list INSIDE-IN extended permit tcp 10.1.1.0 255.255.255.0 10.1.2.0 255.255.255.0 eq 443
access-list INSIDE-IN extended permit tcp 10.1.1.0 255.255.255.0 10.1.2.0 255.255.255.0 eq 22
access-group INSIDE-IN in interface INSIDE

! DMZ interface ACL
access-list DMZ-IN extended permit tcp 10.1.2.0 255.255.255.0 any eq 80
access-list DMZ-IN extended permit tcp 10.1.2.0 255.255.255.0 any eq 443
access-list DMZ-IN extended permit icmp 10.1.2.0 255.255.255.0 10.1.2.1 255.255.255.255
access-list DMZ-IN extended deny ip 10.1.2.0 255.255.255.0 10.1.1.0 255.255.255.0
access-group DMZ-IN in interface DMZ

! GUEST interface ACL
access-list GUEST-IN extended deny ip 10.1.3.0 255.255.255.0 10.1.1.0 255.255.255.0
access-list GUEST-IN extended deny ip 10.1.3.0 255.255.255.0 10.1.2.0 255.255.255.0
access-list GUEST-IN extended permit tcp 10.1.3.0 255.255.255.0 any eq 80
access-list GUEST-IN extended permit tcp 10.1.3.0 255.255.255.0 any eq 443
access-list GUEST-IN extended permit udp 10.1.3.0 255.255.255.0 any eq 53
access-list GUEST-IN extended permit icmp 10.1.3.0 255.255.255.0 10.1.3.1 255.255.255.255
access-group GUEST-IN in interface GUEST

! OUTSIDE interface ACL (inbound to DMZ web server)
access-list OUTSIDE-IN extended permit tcp any host 10.1.2.10 eq 80
access-list OUTSIDE-IN extended permit tcp any host 10.1.2.10 eq 443
access-group OUTSIDE-IN in interface OUTSIDE
```

**ICMP Inspection (Required for ping return traffic):**
```
policy-map global_policy
 class inspection_default
  inspect icmp
```
Without this, the ASA lets ICMP requests out but drops the replies. pfSense and FortiGate handle ICMP statefulness automatically.

**ACL Behavior Findings:**

1. **ACLs override security levels:** Once an ACL is applied to an interface via `access-group`, security level implicit permit/deny behavior is completely replaced by the ACL. The ACL becomes the sole authority.

2. **Management-plane vs data-plane traffic:** The ASA treats traffic *to* its own interfaces differently from traffic *through* the firewall. Hosts can ping through the ASA to reach other subnets, but pinging the ASA's own interfaces from a different zone is restricted. `management-access` command allows this but is limited to one interface at a time.

3. **Broad ICMP permits in ACLs interfere with management-plane:** Adding blanket ICMP permit rules to ACLs caused unexpected behavior with cross-zone interface pings. Removing the broad ICMP rules and keeping only specific gateway ICMP permits resolved the issue.

4. **ACL insertion order:** Use `access-list <name> line <number>` to insert rules at a specific position. Without `line`, rules append to the bottom (above implicit deny).

5. **Object groups:** ASA supports `object-group network` for grouping subnets, similar to pfSense aliases and FortiGate address objects. Reduces ACL redundancy.

**ACL Model Comparison:**

| Aspect | pfSense | FortiGate | Cisco ASA |
|--------|---------|-----------|-----------|
| Rule structure | GUI rules per interface tab | Policies with src/dst interface pairs | Named ACLs applied per interface |
| Rule processing | Top-down, first match wins | Top-down, first match wins | Top-down, first match wins |
| Implicit behavior | LAN allows all; OPT denies all | Implicit deny on all zones | Security levels (overridden by ACLs) |
| ICMP handling | Automatic stateful | Automatic stateful | Requires explicit `inspect icmp` |
| Interface ping | Allowed by default | Allowed with `allowaccess ping` | Restricted; requires `management-access` (1 interface only) |
| Config verbosity | Low (GUI clicks) | Medium (CLI blocks) | High (explicit ACE per rule) |

**Test Results — All Verified:**

| Test | From | To | Expected | Result |
|------|------|----|----------|--------|
| ping 8.8.8.8 | PC_A1 (Internal) | Internet | Pass | PASS |
| ping 10.1.2.10 | PC_A1 (Internal) | DMZ host | Pass | PASS |
| ping 10.1.1.1 | PC_A1 (Internal) | Own gateway | Pass | PASS |
| ping 8.8.8.8 | PC_A2 (Guest) | Internet | Pass | PASS |
| ping 10.1.1.10 | PC_A2 (Guest) | Internal host | Fail | FAIL (blocked) |
| ping 10.1.2.10 | PC_A2 (Guest) | DMZ host | Fail | FAIL (blocked) |
| ping 10.1.3.1 | PC_A2 (Guest) | Own gateway | Pass | PASS |
| ping 10.1.1.10 | Web_A (DMZ) | Internal host | Fail | FAIL (blocked) |

---

### 5. GNS3 Topology — ALL THREE SITES OPERATIONAL

**Current State:**
- NAT cloud (InternetAccess) → Internet Switch → ASAv GigE0/0 + FortiGate port1 + pfSense em0
- LocalNetwork cloud (eth1) available for management access (FortiGate + pfSense OPT3)
- 9 switches deployed and labeled per site (Internal_Switch_A/B/C, DMZ_Switch_A/B/C, Guest_Switch_A/B/C)
- 9 VPCS hosts deployed and labeled (PC_A1, Web_A, PC_A2, PC_B1, Web_B, PC_B2, PC_C1, Web_C, PC_C2)
- Alpine Linux Docker container deployed as Syslog Server (not yet connected or configured)
- All three firewalls connected and configured with zone interfaces
- Site labels added (SITE A, SITE B, SITE C)
- pfSense connected to Cloud (eth1) via em4/OPT3 for Windows management GUI access

**Port Mapping Plan:**

| Site | Firewall | WAN | Internal | DMZ | Guest |
|------|----------|-----|----------|-----|-------|
| A | ASAv | GigE0/0 → InternetSwitch | GigE0/1 → InternalSwitch-A | GigE0/2 → DMZSwitch-A | GigE0/3 → GuestSwitch-A |
| B | FortiGate | port1 → InternetSwitch | port2 → InternalSwitch-B | port3 → DMZSwitch-B | ~~port4~~ — eval 3-interface limit |
| C | pfSense | em0 → InternetSwitch | em1 → InternalSwitch-C | em2 → DMZSwitch-C | em3 → GuestSwitch-C |

**Addressing Scheme:**

| Site | Internal | DMZ | Guest |
|------|----------|-----|-------|
| A (ASAv) | 10.1.1.0/24 | 10.1.2.0/24 | 10.1.3.0/24 |
| B (FortiGate) | 10.2.1.0/24 | 10.2.2.0/24 | 10.2.3.0/24 |
| C (pfSense) | 10.3.1.0/24 | 10.3.2.0/24 | 10.3.3.0/24 |

**Host Assignments:**

| Host | Zone | IP | Role |
|------|------|----|------|
| PC-A1 | Site A Internal | 10.1.1.10 | Workstation |
| Web-A | Site A DMZ | 10.1.2.10 | Web server (nginx) |
| PC-A2 | Site A Guest | 10.1.3.10 | Guest client |
| PC-B1 | Site B Internal | 10.2.1.10 | Workstation |
| Web-B | Site B DMZ | 10.2.2.10 | Web server (nginx) |
| PC-B2 | Site B Guest | 10.2.3.10 | Guest client |
| PC-C1 | Site C Internal | 10.3.1.10 | Workstation |
| Web-C | Site C DMZ | 10.3.2.10 | Web server (nginx) |
| PC-C2 | Site C Guest | 10.3.3.10 | Guest client |
| Syslog | Management | TBD | rsyslog collector |

---

## Known Issues & Blockers

### Active Issues

1. **ASAv throughput limited to 100 Kbps**
   - Unlicensed ASAv throttles traffic but still forwards — functional for lab testing
   - Smart License activation requires Cisco Smart Account (not blocking progress)

2. **FortiGate 3-interface/3-policy/3-route eval limits**
   - Cannot provision port4 (Guest zone) — hard 3-interface limit
   - Combined Internal+DMZ outbound into single multi-source-interface policy to stay within 3-policy limit
   - In production write-up, note these would be separate policies with tighter DMZ restrictions
   - Guest isolation documented as "not provisioned due to eval constraint"

3. **ASAv loses WAN connectivity after GNS3 restart (UNRESOLVED)**
   - After GNS3 VM suspend/resume, ASAv WAN interface fails to pass traffic
   - DHCP won't assign address; static IP assigned but can't ping gateway
   - ARP table populates correctly, interface shows up/up, packets received
   - `show asp drop` shows l2_acl and acl-drop; removing all ACLs doesn't help
   - Tried: bounce interface, full node stop/start, delete and reimport node, delete and redraw cables, connect to separate NAT cloud (VPCS gets DHCP fine from same cloud)
   - Appears to be a GNS3/ASAv QEMU platform bug — the virtual NIC state corrupts after suspend/resume
   - **Impact:** VPN tunnel cannot be re-established for packet capture. VPN was proven working in prior session via `show crypto ipsec sa` counters (43 encaps, 20 decaps). pfSense and FortiGate both recovered cleanly from restarts — this is itself a vendor comparison data point.

4. **dmz-webserver Docker image nginx config corrupted**
   - The Dockerfile's nginx config has a syntax error (`unexpected "}" in /etc/nginx/http.d/default.conf:8`)
   - nginx won't start without manually rewriting default.conf on each container boot
   - Workaround: echo method to rewrite config (heredocs don't work in GNS3 console)
   - Docker template also needed `/bin/sh` as start command (blank field caused immediate container exit)
   - **TODO:** Rebuild image on GNS3 VM with corrected nginx config and start command

### Resolved Issues

1. **Hyper-V conflict with VMware** — Resolved with `bcdedit /set hypervisorlaunchtype off`
2. **Wrong pfSense installer** — Netgate Installer vs legacy ISO. Use legacy from atxfiles.netgate.com
3. **Wrong Fortinet image** — Downloaded FortiFirewall instead of FortiGate. Redownloaded correct FGVM image
4. **GNS3 VM network mapping confusion** — eth0 is Host-only, eth1 is NAT (VMnet8). Confirmed via `ifconfig` on GNS3 VM
5. **FortiGate DNS source-ip blocking IP change** — `config system dns → unset source-ip → end` before changing interface IP
6. **PowerShell prompt pasted into admin terminal** — User pasted full previous output including PS prompt; just type the command alone
7. **FortiGuard rate limiting (429)** — Resolved by waiting between attempts
8. **pfSense OPT interfaces implicit deny** — LAN has default allow-all; OPT1/OPT2/OPT3 have implicit deny. Must add explicit rules.
9. **pfSense OPT3 management lockout** — Applying rule changes without an allow rule on OPT3 locked out GUI. Fixed with `pfctl -d` from console, added management allow rule, then `pfctl -e`.
10. **pfSense rules not taking effect** — Changes require "Apply Changes" button click. Rule reordering without applying left old permissive rules active.
11. **FortiGate eval license activation** — Failed repeatedly due to TLS handshake issues and rate limiting. Resolved after waiting several hours; `execute vm-license` eventually succeeded.
12. **FortiGate unlicensed traffic blackhole** — Unlicensed FortiGate VMs silently drop forwarded traffic. Packets reach the flow engine but never hit the policy engine. Resolved by activating the eval license.
13. **FortiGate port4 VDOM error** — After license activation reboot, port4 lost its vdom association. Fixed with `set vdom "root"` but ultimately port4 couldn't be used due to 3-interface eval limit.
14. **FortiGate 3-route limit dropping default route** — Connected routes count toward the limit. With 4 zone interfaces, the default route was silently ignored. Confirmed by removing port3/port4 IPs and seeing traffic flow. Resolved by license activation + limiting to 3 interfaces.
15. **ASAv ICMP replies dropped** — ASA doesn't track ICMP sessions by default. Pings go out but replies are dropped. Resolved with `inspect icmp` in the global policy map.
16. **ASA ACLs override security levels** — Once `access-group` is applied to an interface, security level implicit behavior is completely replaced. Broad ICMP permit rules in ACLs interfered with management-plane traffic to the firewall's own interfaces. Resolved by removing broad ICMP permits and keeping specific gateway-only rules.
17. **ASA cross-zone interface pings** — Hosts cannot ping the ASA's interfaces on other zones by default. `management-access` command allows this but is limited to one interface at a time. Accepted as expected ASA behavior.
18. **VPN Phase 2 NO_PROPOSAL_CHOSEN** — ESP integrity mismatch (ASA sha-256 vs FortiGate sha-1 forced by eval) and PFS DH group mismatch. Resolved by aligning both sides to DES + SHA-1 with PFS disabled.
19. **VPN crypto map missing ACL** — Deleting and recreating the VPN-TRAFFIC ACL broke the crypto map's `match address` binding. ASA reported "Crypto map VPNMAP seq 10 is incomplete due to missing ACL." Resolved by re-adding `crypto map VPNMAP 10 match address VPN-TRAFFIC`.
20. **VPN proxy ID mismatch** — FortiGate eval couldn't set src-subnet/dst-subnet, defaulting to 0.0.0.0/0. ASA ACL had specific subnets. Resolved by changing ASA ACL to `any4 any4`.
21. **VPN ipsec-spoof drop on ASA** — packet-tracer showed traffic dropped with `ipsec-spoof` reason. This was a false negative — packet-tracer can't simulate VPN decapsulation. Real traffic confirmed working via `show crypto ipsec sa` counters. `sysopt connection permit-vpn` applied.
22. **VPN `ipsec-l2l` vs `ipsec-121` typo** — Font made lowercase L and number 1 indistinguishable. The command is `ipsec-l2l` (LAN-to-LAN), not `ipsec-121`.
23. **FortiGate eval silently overriding VPN proposals** — Set `des-sha256` but FortiGate saved as `des-md5 des-sha1`. DH groups forced to 20/21 regardless of configuration. Required matching ASA to whatever FortiGate actually used.
24. **GNS3 VM NAT subnet change after restart** — virbr0 changed from 192.168.42.0/24 to 192.168.122.0/24. All firewall WAN IPs changed via DHCP. Required DHCP renewal on firewalls and updating VPN peer addresses.
25. **dmz-webserver Docker container exits immediately** — GNS3 Docker template had blank start command field. Container started, ran Dockerfile CMD, then exited. Resolved by setting start command to `/bin/sh`.
26. **dmz-webserver nginx config syntax error** — Dockerfile echo commands produced malformed nginx config. `nginx -s reload` and `nginx` both fail with `unexpected "}" in /etc/nginx/http.d/default.conf:8`. Workaround: manually rewrite default.conf using echo method on each boot.

---

## Project Audit — Completed April 22, 2026

### Phase Completion Status

| Phase | Status | Notes |
|-------|--------|-------|
| Phase 1 — Environment Setup | ✅ COMPLETE | GNS3, all images, topology wired |
| Phase 2 — Security Policy | ✅ COMPLETE | All gaps resolved. Internal permissiveness documented as deliberate. |
| Phase 3 — Implementation | ✅ COMPLETE | All sub-phases done: interfaces, ACLs, NAT, VPN, syslog |
| Phase 4 — Testing & Validation | ⚠️ PARTIAL | NAT capture done. VPN proven via SA counters. VPN pcap and denied traffic pcap blocked by ASAv restart bug. |
| Phase 5 — Comparative Analysis | 🔲 IN PROGRESS | 12 comparison tables/sections documented. Full write-up pending — COWORK HANDOFF. |
| Phase 6 — Documentation & Packaging | 🔲 NOT STARTED | GitHub repo, Draw.io diagrams, portfolio page — COWORK HANDOFF. |

### Phase 2 Gaps

1. **Internal→Internet policy is overly permissive (acknowledged, not blocking)**
   - Framework specifies HTTP/S, DNS, NTP only
   - ASA INSIDE-IN ACL permits `ip any` (all traffic)
   - FortiGate Policy 1 uses `service ALL`
   - pfSense LAN has default allow-all
   - Decision: Document as a deliberate deviation for lab flexibility. Note in write-up that production would restrict to specific services.

2. ~~**Guest NAT missing on ASA**~~ — RESOLVED. GUEST-NET NAT object added.

3. ~~**Static NAT for inbound DMZ web server access not configured on any firewall**~~ — RESOLVED.
   - ASA: Static NAT objects (DMZ-WEBSERVER, DMZ-WEBSERVER-HTTPS) mapping WAN IP ports 80/443 to 10.1.2.10
   - FortiGate: VIPs (DMZ-Web-HTTP, DMZ-Web-HTTPS) on port1, mapped to 10.2.2.10. Policy 2 updated to reference VIPs as destination.
   - pfSense: Port forward rules on WAN for HTTP/443 redirecting to 10.3.2.10
   - All three verified with curl from GNS3 VM console — inbound HTTP returns correct page from each DMZ web server

4. ~~**Test results not documented for pfSense and FortiGate**~~ — RESOLVED. Full test matrices added for all three sites.

### Phase 3 Implementation Matrix

| Sub-phase | ASA (Site A) | FortiGate (Site B) | pfSense (Site C) |
|-----------|-------------|-------------------|-----------------|
| 3A. Interfaces/Zones | ✅ | ✅ | ✅ |
| 3B. Firewall Rules/ACLs | ✅ | ✅ (within eval limits) | ✅ |
| 3C. Dynamic PAT (outbound) | ✅ | ✅ | ✅ (automatic) |
| 3C. Static NAT (inbound DMZ) | ✅ | ✅ | ✅ |
| 3D. Site-to-site VPN | ✅ | ✅ | N/A |
| 3E. Syslog integration | ✅ | ✅ | ✅ |

### Site-to-Site IPsec VPN — Cross-Vendor Interop (ASAv ↔ FortiGate)

**Overview:**
Site-to-site IPsec VPN connecting Site A (ASAv) Internal network (10.1.1.0/24) to Site B (FortiGate) Internal network (10.2.1.0/24) through an encrypted tunnel over the shared WAN (192.168.122.0/24). This demonstrates cross-vendor VPN interoperability — one of the most impressive portfolio pieces because it requires understanding both vendors' IKE/IPsec implementations and aligning them precisely.

---

#### How IPsec VPNs Work (Conceptual Overview)

An IPsec VPN has two phases of negotiation:

**Phase 1 (IKE SA):** Establishes a secure management channel between the two firewalls. This is where the firewalls authenticate each other (using pre-shared keys or certificates) and agree on encryption parameters for the management tunnel. Think of it as two people agreeing on a secret language before they start talking business. Phase 1 uses the IKE (Internet Key Exchange) protocol.

**Phase 2 (IPsec SA / Child SA):** Once the management channel is secure, the firewalls negotiate the actual data encryption parameters. This defines how user traffic (the "interesting traffic") will be encrypted as it passes between the two sites. Phase 2 creates the ESP (Encapsulating Security Payload) tunnel that carries the encrypted data.

Both phases must agree on matching parameters:
- **Encryption algorithm:** What cipher to use (AES-256, DES, etc.)
- **Integrity/hash algorithm:** How to verify packets weren't tampered with (SHA-256, SHA-1, MD5)
- **DH Group:** The Diffie-Hellman group for key exchange (determines key strength)
- **Authentication method:** How peers verify identity (pre-shared key, certificates)
- **Lifetime:** How long before the tunnel renegotiates

If ANY parameter doesn't match between the two sides, the tunnel fails to establish. This is the #1 cause of VPN issues in cross-vendor deployments and is exactly what we experienced.

---

#### Negotiated Parameters (What Actually Worked)

| Parameter | Phase 1 (IKE) | Phase 2 (IPsec/ESP) |
|-----------|--------------|---------------------|
| Protocol | IKEv2 | ESP |
| Encryption | DES | DES |
| Integrity | SHA-96 (SHA-1) | SHA (SHA-1) |
| DH Group | 20 (ECP384) | None (PFS disabled) |
| Authentication | Pre-shared key | N/A |
| Lifetime | 86400 sec (24hr) | 43200 sec (12hr) |
| Mode | N/A | Tunnel |

**Why DES and not AES:** The FortiGate eval license restricts encryption to DES only (low encryption). This forced the ASA to downgrade to match. In production, you would use AES-256 minimum.

**Why PFS was disabled:** Perfect Forward Secrecy adds an additional DH key exchange during Phase 2 renegotiation, providing extra security. However, aligning PFS DH groups between the two vendors was causing NO_PROPOSAL_CHOSEN errors, so PFS was disabled to get the tunnel operational. In production, PFS with DH Group 14+ is recommended.

---

#### ASAv Configuration (Detailed Breakdown)

```
! ============================================
! PHASE 1: IKEv2 Policy
! ============================================
! Defines what encryption parameters the ASA will accept for
! the management tunnel. Multiple policies can exist — the ASA
! tries them in order (lowest number first) until one matches
! what the peer is proposing.

crypto ikev2 policy 10
 encryption des              ! Cipher for IKE management traffic
 integrity sha               ! Hash algorithm for IKE packet integrity
 group 20                    ! Diffie-Hellman group for key exchange
 prf sha                     ! Pseudo-Random Function (usually matches integrity)
 lifetime seconds 86400      ! Rekey the IKE SA every 24 hours

! ============================================
! PHASE 1: Tunnel Group (Peer Definition)
! ============================================
! Defines WHO we're connecting to and HOW we authenticate.
! "ipsec-l2l" means IPsec LAN-to-LAN (site-to-site).
! The peer IP (192.168.122.245) is the FortiGate's WAN address.

tunnel-group 192.168.122.245 type ipsec-l2l
tunnel-group 192.168.122.245 ipsec-attributes
 ikev2 local-authentication pre-shared-key LabVPN2026!    ! Our PSK
 ikev2 remote-authentication pre-shared-key LabVPN2026!   ! Peer's PSK (must match)

! ============================================
! PHASE 2: IPsec Proposal (ESP Parameters)
! ============================================
! Defines how actual user data will be encrypted inside the tunnel.
! This is separate from the IKE policy — Phase 1 protects the
! negotiation, Phase 2 protects the data.

crypto ipsec ikev2 ipsec-proposal AES256-SHA256
 protocol esp encryption des      ! Data encryption cipher
 protocol esp integrity sha-1     ! Data integrity hash

! ============================================
! CRYPTO MAP: Ties Everything Together
! ============================================
! The crypto map is the glue. It defines:
! - WHICH traffic to encrypt (match address → ACL)
! - WHO to send it to (set peer)
! - HOW to encrypt it (set ipsec-proposal)
! - WHICH interface to apply it to (crypto map interface)

crypto map VPNMAP 10 match address VPN-TRAFFIC     ! ACL defining "interesting traffic"
crypto map VPNMAP 10 set peer 192.168.122.245      ! FortiGate's WAN IP
crypto map VPNMAP 10 set ikev2 ipsec-proposal AES256-SHA256   ! Phase 2 proposal
crypto map VPNMAP interface OUTSIDE                 ! Apply to WAN interface

! ============================================
! INTERESTING TRAFFIC ACL
! ============================================
! Defines what traffic should be encrypted and sent through the tunnel.
! Traffic matching this ACL triggers VPN negotiation.
! "any4 any4" means all IPv4 traffic — broad, but necessary because
! the FortiGate eval couldn't set specific proxy IDs.

access-list VPN-TRAFFIC extended permit ip any4 any4

! ============================================
! NAT EXEMPTION (Critical!)
! ============================================
! Without this, VPN traffic gets PAT'd (source IP rewritten to
! the ASA's WAN IP), which breaks the tunnel because the remote
! site expects to see the original 10.1.1.x source.
! This twice-NAT rule says: "When traffic from SITE-A-Internal
! is going to SITE-B-Internal, DON'T translate it."
! The "no-proxy-arp" prevents ARP issues.
! The "route-lookup" ensures proper routing after NAT decision.

nat (INSIDE,OUTSIDE) source static SITE-A-Internal SITE-A-Internal destination static SITE-B-Internal SITE-B-Internal no-proxy-arp route-lookup

! Required network objects for NAT exemption:
object network SITE-A-Internal
 subnet 10.1.1.0 255.255.255.0
object network SITE-B-Internal
 subnet 10.2.1.0 255.255.255.0

! ============================================
! ENABLE IKEv2 ON OUTSIDE INTERFACE
! ============================================
crypto ikev2 enable OUTSIDE

! ============================================
! BYPASS ACL FOR VPN TRAFFIC
! ============================================
! Tells the ASA to skip the interface ACL check for traffic
! that was decrypted from a VPN tunnel. Without this, decrypted
! VPN traffic hits the OUTSIDE-IN ACL and may be denied.

sysopt connection permit-vpn

! ============================================
! ICMP INSPECTION (For ping through tunnel)
! ============================================
! Already configured earlier, but critical for VPN ping testing.
! Without this, ICMP replies from the remote site are dropped.

policy-map global_policy
 class inspection_default
  inspect icmp
```

**ASA VPN Architecture Summary:**
The ASA uses a component-based approach. Each piece (IKE policy, tunnel group, IPsec proposal, crypto map, ACL, NAT exemption) is configured independently and referenced by name. The crypto map ties them all together. This is the most verbose approach but gives maximum granular control.

---

#### FortiGate Configuration (Detailed Breakdown)

```
! ============================================
! PHASE 1: IKE SA Configuration
! ============================================
! On FortiGate, Phase 1 is configured as a "phase1-interface" —
! it creates a virtual tunnel interface that other config
! (policies, routes) references by name.

config vpn ipsec phase1-interface
edit "SiteA-VPN"
 set interface "port1"              ! WAN interface where VPN traffic enters/exits
 set peertype any                   ! Accept connections from any peer type
 set proposal des-sha1              ! Phase 1 crypto proposal (eval forced des-md5/des-sha1)
 set remote-gw 192.168.122.130      ! ASAv's WAN IP address
 set psksecret LabVPN2026!          ! Pre-shared key (must match ASA)
 set ike-version 2                  ! Use IKEv2 (must match ASA)
 set keylife 86400                  ! Phase 1 lifetime in seconds (24 hours)
next
end

! NOTE: The eval license overrode our proposal setting.
! We specified des-sha256 but it saved as des-md5 des-sha1.
! The DH group was also overridden to group 20/21.
! This is a hard eval license restriction.

! ============================================
! PHASE 2: IPsec SA Configuration
! ============================================
! Phase 2 defines the ESP encryption for actual data traffic.
! It references the Phase 1 by name (phase1name).

config vpn ipsec phase2-interface
edit "SiteA-VPN-P2"
 set phase1name "SiteA-VPN"         ! Links to the Phase 1 config above
 set proposal des-sha1              ! ESP encryption + integrity (eval forced des-sha1)
 set pfs disable                    ! PFS disabled — DH group mismatch caused failures
next
end

! NOTE: We could not set src-subnet/dst-subnet (proxy IDs) on this
! FortiOS version with the eval license. The proxy IDs defaulted to
! 0.0.0.0/0 ↔ 0.0.0.0/0, which meant the ASA's VPN-TRAFFIC ACL
! also had to use "any4 any4" to match. In production, you would
! set specific subnets to limit what traffic enters the tunnel.

! ============================================
! FIREWALL POLICIES (Required for VPN traffic)
! ============================================
! FortiGate requires explicit firewall policies to permit traffic
! into and out of the VPN tunnel interface. Without policies,
! traffic is denied even if the tunnel is up.
!
! Due to the 3-policy eval limit, we modified the existing
! outbound policy to include the VPN tunnel interface:

config firewall policy
edit 1
 set srcintf "port2" "port3" "SiteA-VPN"    ! Added VPN as source AND destination
 set dstintf "port1" "SiteA-VPN"
 set action accept
 set srcaddr "all"
 set dstaddr "all"
 set schedule "always"
 set service "ALL"
 set nat enable
next
end

! This combined policy allows:
! - Internal (port2) → Internet (port1) with NAT
! - DMZ (port3) → Internet (port1) with NAT
! - Internal (port2) → VPN tunnel (SiteA-VPN) — VPN traffic out
! - VPN tunnel (SiteA-VPN) → Internal (port2) — VPN traffic in
!
! In production with a full license, you would create dedicated
! VPN policies with specific service/address restrictions.

! ============================================
! STATIC ROUTE (Tells FortiGate where remote subnet is)
! ============================================
! The FortiGate needs to know that 10.1.1.0/24 (Site A Internal)
! is reachable through the VPN tunnel interface.

config router static
edit 2
 set dst 10.1.1.0 255.255.255.0     ! Site A's Internal subnet
 set device "SiteA-VPN"             ! Route through the VPN tunnel
next
end
```

**FortiGate VPN Architecture Summary:**
The FortiGate uses an interface-based approach. Phase 1 creates a virtual tunnel interface that behaves like any other network interface. You then create firewall policies and routes that reference this tunnel interface. This is more intuitive than the ASA's crypto map approach — if you understand FortiGate interfaces and policies, VPN configuration follows the same logic.

---

#### Key Differences: ASA vs FortiGate VPN Architecture

| Aspect | Cisco ASA | FortiGate |
|--------|-----------|-----------|
| VPN model | Crypto map (policy-based) | Tunnel interface (route-based) |
| Traffic selection | ACL defines "interesting traffic" | Route + policy determines VPN traffic |
| Tunnel representation | No dedicated interface — crypto map applied to physical interface | Virtual tunnel interface (SiteA-VPN) treated like any interface |
| Firewall policy for VPN | `sysopt connection permit-vpn` bypasses ACL, or explicit ACL entry | Explicit firewall policies required referencing tunnel interface |
| NAT handling | Explicit NAT exemption rule (twice-NAT) required | NAT handled per-policy — VPN policy typically has no NAT |
| Route requirement | No static route needed — crypto map ACL determines traffic | Static route required pointing remote subnet to tunnel interface |
| Config complexity | High — 6+ separate config components must reference each other | Medium — 3 components (phase1, phase2, policy+route) |
| Troubleshooting | `packet-tracer`, `debug crypto ikev2`, `show crypto ipsec sa` | `diagnose vpn ike log-filter`, `diagnose debug application ike`, `get vpn ike gateway` |

---

#### Troubleshooting Journey (What Went Wrong and Why)

This VPN took significant troubleshooting to bring up. Each issue is documented here because these are the exact problems you'll encounter in real cross-vendor deployments.

**Issue 1: Phase 2 NO_PROPOSAL_CHOSEN (repeated)**
- **Symptom:** Phase 1 (IKE SA) came up fine. Phase 2 failed with `NO_PROPOSAL_CHOSEN` every time.
- **Root cause (initial):** ESP integrity mismatch. ASA had `sha-256`, FortiGate eval forced `sha-1`. Even though we set `sha-256` on both sides, the FortiGate eval license silently downgraded the proposal.
- **Root cause (secondary):** PFS DH group mismatch. FortiGate Phase 2 had PFS enabled with DH group 20/21. ASA crypto map didn't have PFS configured, then when we added it, the groups still didn't align.
- **Fix:** Set both sides to `des` + `sha-1` and disabled PFS on both sides.

**Issue 2: Crypto map missing ACL reference**
- **Symptom:** ASA debug showed `Crypto map VPNMAP seq 10 is incomplete due to missing ACL` and `Expected Policies:` was empty.
- **Root cause:** When we deleted and recreated the VPN-TRAFFIC ACL, the `crypto map VPNMAP 10 match address VPN-TRAFFIC` binding was lost. The crypto map had no ACL to match against, so it couldn't determine what traffic to encrypt or what proposals to accept.
- **Fix:** Re-add `crypto map VPNMAP 10 match address VPN-TRAFFIC` and verify with `show running-config crypto map`.
- **Lesson:** On the ASA, deleting an ACL that a crypto map references can silently break the crypto map. Always verify the full crypto map config after ACL changes.

**Issue 3: Proxy ID mismatch**
- **Symptom:** Even with matching crypto proposals, Phase 2 still failed.
- **Root cause:** The FortiGate eval license prevented setting specific proxy IDs (src-subnet/dst-subnet). It proposed 0.0.0.0/0 ↔ 0.0.0.0/0 as proxy IDs. The ASA's VPN-TRAFFIC ACL specified 10.1.1.0/24 ↔ 10.2.1.0/24. These didn't match.
- **Fix:** Changed ASA's VPN-TRAFFIC ACL to `permit ip any4 any4` to match the FortiGate's 0.0.0.0/0 proposal.
- **Lesson:** Proxy IDs must match between peers. In production, both sides should use specific subnets. The eval license limitation forced a broader match.

**Issue 4: ipsec-spoof drop on ASA**
- **Symptom:** `packet-tracer` showed traffic passing all checks but dropping with `Drop-reason: (ipsec-spoof) IPSEC Spoof detected`.
- **Root cause:** The ASA's anti-spoofing check flagged VPN traffic arriving on OUTSIDE with internal source IPs (10.2.1.x) as spoofed. `packet-tracer` cannot simulate the full VPN decapsulation path.
- **Fix:** `sysopt connection permit-vpn` tells the ASA to bypass ACL and spoof checks for decrypted VPN traffic. The packet-tracer still showed the spoof error, but real traffic passed successfully.
- **Lesson:** `packet-tracer` has limitations for VPN traffic simulation. Always verify with actual traffic and `show crypto ipsec sa` counters.

**Issue 5: FortiGate eval license restrictions affecting VPN**
- Multiple restrictions compounded the difficulty:
  - Encryption limited to DES only (no AES)
  - Proposal settings silently overridden (set des-sha256, saved as des-md5 des-sha1)
  - DH groups forced to 20/21 (not configurable)
  - Cannot set proxy IDs (src-subnet/dst-subnet not available)
  - 3-policy limit required combining VPN policies with existing outbound policy

---

#### VPN Verification Commands

**ASA:**
```
show crypto ikev2 sa              ! Phase 1 status — should show READY
show crypto ikev2 sa detail       ! Detailed Phase 1 with parameters
show crypto ipsec sa              ! Phase 2 — check encaps/decaps counters
show running-config crypto map    ! Verify crypto map configuration
show running-config tunnel-group  ! Verify peer/PSK configuration
debug crypto ikev2 platform 127   ! Live Phase 1/2 negotiation debug
debug crypto ikev2 protocol 127   ! Detailed protocol-level debug
undebug all                       ! Stop all debugging
packet-tracer input OUTSIDE tcp 10.2.1.10 12345 10.1.1.10 80  ! Simulate traffic
```

**FortiGate:**
```
diagnose vpn ike log-filter dst-addr4 192.168.122.130   ! Filter debug to peer
diagnose debug application ike -1                        ! Enable IKE debug
diagnose debug enable                                    ! Start debug output
diagnose debug disable                                   ! Stop debug
diagnose debug reset                                     ! Clear debug config
diagnose vpn tunnel list                                 ! Show active tunnels
diagnose vpn tunnel flush                                ! Clear all tunnel SAs
get vpn ike gateway                                      ! Show IKE gateway status
show vpn ipsec phase1-interface                          ! Show Phase 1 config
show vpn ipsec phase2-interface                          ! Show Phase 2 config
```

---

#### Tunnel Status Confirmation

ASA `show crypto ipsec sa` showed:
- **#pkts encaps: 43** — ASA encrypted and sent 43 packets to FortiGate
- **#pkts decaps: 20** — ASA received and decrypted 20 packets from FortiGate
- **Transform: esp-des esp-sha-hmac** — Confirmed DES + SHA-1
- **No compression** — Standard for site-to-site
- Both inbound and outbound SPIs active

FortiGate IKE debug showed:
- `add IPsec SA: SPIs=55bf2362/f847e197` — Phase 2 SA successfully created
- `sending SNMP tunnel UP trap` — Tunnel confirmed up
- `static tunnel up event` — Tunnel interface operational

### Static NAT Comparison (Key Portfolio Talking Point)

| Aspect | pfSense | FortiGate | Cisco ASA |
|--------|---------|-----------|-----------|
| Inbound NAT method | Port Forward rules in GUI | Virtual IP (VIP) objects | Static NAT inside network objects |
| Firewall rule linkage | Auto-generates matching WAN rule (optional) | Policy must reference VIP as destination address | ACL and NAT are fully independent |
| Config location | Firewall → NAT → Port Forward | config firewall vip + config firewall policy | object network + nat (zone,zone) static |
| Coupling | Loose — rule and NAT separate | Tight — VIP must be referenced in policy | None — ACL and NAT don't reference each other |

### DMZ Web Server Infrastructure

Custom Docker image `dmz-webserver` built on GNS3 VM with nginx pre-installed:
- Eliminates package download delays (especially important on ASAv with 100 Kbps throttle)
- Survives container restarts with nginx pre-configured
- Built at `/home/gns3/docker/dmz-webserver/`
- Each instance only needs IP assignment and custom index.html on boot
- DNS rule (UDP 53) was added to ASA DMZ-IN ACL and pfSense OPT1 to allow package updates

### Syslog Infrastructure & Comparison

**Syslog Server:**
- Alpine Linux Docker container with rsyslog installed
- Connected to InternetSwitch (WAN subnet 192.168.122.0/24) so all three firewalls can reach it directly
- IP: 192.168.122.20
- Listens on UDP and TCP port 514
- Logs to `/var/log/all.log` (all messages) and `/var/log/remote/%HOSTNAME%/` (per-device)

**Syslog Configuration Per Vendor:**

ASAv:
```
logging enable
logging host OUTSIDE 192.168.122.20
logging trap informational
logging facility 23
```

FortiGate:
```
config log syslogd setting
  set status enable
  set server "192.168.122.20"
  set port 514
  set facility local7
end
```

pfSense:
Status → System Logs → Settings → Remote Logging Options → Enable, server 192.168.122.20:514

**Syslog Log Format Comparison (Key Portfolio Talking Point):**

| Aspect | pfSense | FortiGate | Cisco ASA |
|--------|---------|-----------|-----------|
| Format | BSD syslog (standard) | Structured key-value pairs | Cisco syslog with message IDs |
| Example | `syslogd: kernel boot file is...` | `date=2026-04-22 time=22:22:13 srcip=... dstip=... action=close` | `%ASA-6-302020: Built outbound ICMP connection for faddr 8.8.8.8/0...` |
| Detail level | Low — basic system messages | High — full session detail with src/dst IP, port, bytes, packets, duration, country | Medium — connection events with addresses and NAT translations |
| SIEM parseability | Standard but minimal | Excellent — key-value pairs easily parsed | Excellent — standardized message IDs widely supported |
| Traffic logging | Requires explicit firewall log rules per rule | Automatic for all policy matches | Automatic at configured logging level |
| NAT visibility | Limited | Shows `trandisp` field for translation type | Explicit NAT build/teardown messages with full translation detail |
| Best for | Small deployments, simple monitoring | Detailed forensics, compliance, structured analysis | Enterprise SIEM integration, Cisco-centric SOCs |

**Key Observations:**
- FortiGate is the most verbose by far — every session close generates a detailed log with byte counts, packet counts, duration, and country codes
- ASA provides the clearest NAT visibility — you can see exactly how each connection was translated (`laddr` → `gaddr` → `faddr`)
- pfSense sends minimal syslog by default — most useful logging is in the GUI's built-in log viewer rather than syslog export
- All three successfully centralize to rsyslog, confirming cross-vendor syslog interoperability

### Comparison Points Already Documented

- ✅ NAT model comparison (auto vs per-policy vs automatic) with table
- ✅ ACL/rule model comparison with table
- ✅ Config persistence comparison (write memory vs auto-save vs Apply Changes)
- ✅ Licensing behavior comparison (FortiGate blackhole vs ASA throttle vs pfSense free)
- ✅ ICMP handling differences
- ✅ Management-plane vs data-plane behavior (ASA)
- ✅ Security level vs zone-based vs explicit rules
- ✅ Interface naming conventions noted (em0/port1/GigE0/0)
- ✅ Static NAT / inbound access comparison with table
- ✅ Syslog log format and detail comparison with table
- ✅ VPN architecture comparison (crypto map vs tunnel interface) with table
- ✅ VPN troubleshooting journey documented with root causes and fixes
- ✅ Restart/recovery behavior (pfSense and FortiGate clean, ASAv loses WAN connectivity)

### Comparison Points Still Needed (Cowork Tasks)

- ❌ CLI vs GUI management experience
- ❌ Overall strengths & weaknesses summary table
- ❌ Deployment recommendations by company size

### Infrastructure Gaps

- ~~**DMZ web servers**~~ — RESOLVED.
- ~~**Syslog server**~~ — RESOLVED.
- ~~**Site-to-site VPN**~~ — RESOLVED. Cross-vendor IPsec tunnel operational between ASAv and FortiGate.
- **Topology diagram:** Interactive SVG created in chat but not saved as Draw.io file for the GitHub repo.

---

## Next Steps

### Completed
- [x] All Phase 1 milestones (environment setup)
- [x] All Phase 2 milestones (security policy)
- [x] All Phase 3 milestones (implementation — interfaces, ACLs, NAT, VPN, syslog)
- [x] Test matrices documented for all three sites
- [x] Static NAT verified with real HTTP traffic on all three sites
- [x] Cross-vendor IPsec VPN operational (ASAv ↔ FortiGate)
- [x] Centralized syslog receiving from all three firewalls
- [x] Custom Docker image built for DMZ web servers
- [x] NAT packet capture — confirmed source IP rewrite from 10.3.1.10 → 192.168.122.117 on pfSense WAN
- [x] VPN tunnel proven via IPsec SA counters (43 encaps / 20 decaps)

### Packet Capture Results

**Capture 1 — NAT Translation (CONFIRMED):**
Captured on pfSense em0 ↔ InternetSwitch link. PC_C1 (10.3.1.10) pinged 8.8.8.8. Wireshark showed:
- Source IP on WAN: 192.168.122.117 (pfSense WAN IP), NOT 10.3.1.10
- TTL: 63 (decremented from 64, confirming firewall traversal)
- Reply from 8.8.8.8 back to 192.168.122.117
- Also captured NTP traffic from pfSense, ARP broadcasts from FortiGate, and STP frames
- **This proves PAT is working** — the firewall rewrote the internal source address to its WAN IP

**Capture 2 — VPN Encapsulation (NOT CAPTURED — ASAv restart bug):**
ASAv lost WAN connectivity after GNS3 restart. Despite fresh reimport, static IP, and cable redraws, the ASAv could not reach the 192.168.122.0/24 network. ARP resolved but pings failed. A VPCS connected to the same NAT cloud got DHCP fine, confirming the issue is ASAv-specific.
- **Evidence from prior session:** `show crypto ipsec sa` confirmed 43 encrypted packets sent, 20 decrypted packets received, ESP-DES-SHA transform active, both inbound and outbound SPIs operational.

**Capture 3 — Denied Traffic (DEFERRED):**
Guest→Internal denied traffic capture deferred. Can be done from pfSense or FortiGate side if needed — not dependent on ASAv.

---

## Cowork Handoff — Task List

The following tasks are ready for Cowork. Point Cowork at the folder containing `multi-vendor-firewall-lab-implementation.md` (this file), `multi-vendor-firewall-lab-framework.md`, and `multi-vendor-firewall-lab-session-log.md`.

### Phase 5 — Comparative Analysis Write-Up
**Prompt:** "Read the implementation log and produce a standalone comparative analysis document. Pull from the 12+ comparison tables already in the doc. Add the following sections that are still needed:"
- [ ] CLI vs GUI management experience (ASA CLI-only, FortiGate CLI+GUI, pfSense GUI-first)
- [ ] Overall strengths & weaknesses summary table
- [ ] Deployment recommendations by company size (SMB → Enterprise)
- [ ] Licensing and cost model comparison
- [ ] Restart/recovery behavior comparison (pfSense and FortiGate clean, ASAv problematic)

### Phase 6 — GitHub Repo Packaging
- [ ] Create README.md for the repo (project overview, topology diagram, key findings, how to reproduce)
- [ ] Create sanitized config files (remove passwords, PSKs, replace with placeholders)
  - `configs/asav-running-config.txt`
  - `configs/fortigate-config.txt`
  - `configs/pfsense-notes.txt` (GUI-based, so document the settings rather than raw config)
- [ ] Create topology diagram (Draw.io XML or SVG — reference the addressing table in the implementation doc)
- [ ] Create `docs/comparative-analysis.md` (from Phase 5 output)
- [ ] Create `docs/vpn-deep-dive.md` (extract the VPN section from the implementation doc as a standalone reference)
- [ ] Create `docs/troubleshooting-log.md` (extract the 26 resolved issues as a standalone document)

### Phase 6 — Portfolio Page (kaseykubiak.com)
- [ ] Create case study content for the portfolio site
- [ ] Write project summary (2-3 paragraphs, emphasizing cross-vendor interop and real-world troubleshooting)
- [ ] List key technical skills demonstrated
- [ ] Include topology diagram
- [ ] Link to GitHub repo

### Docker Image Fix (Next Lab Session)
- [ ] SSH into GNS3 VM
- [ ] Rebuild `dmz-webserver` Docker image with corrected nginx default.conf
- [ ] Update GNS3 Docker template start command to `/bin/sh -c "nginx && /bin/sh"`

### ASAv Paste-Ready Config (For Reimport)
The full ASAv running config is preserved in the implementation doc's VPN section and in the conversation transcript. For rapid reimport after a fresh ASAv deployment, use the config block provided earlier in this session. Key: update the VPN peer address to match the FortiGate's current WAN IP, and update tunnel-group accordingly.

### VPCS and Container Re-IP Commands (Needed After Every Restart)
**Site A:**
```
PC_A1: ip 10.1.1.10 255.255.255.0 10.1.1.1
PC_A2: ip 10.1.3.10 255.255.255.0 10.1.3.1
```

**Site B:**
```
PC_B1: ip 10.2.1.10 255.255.255.0 10.2.1.1
PC_B2: ip 10.2.3.10 255.255.255.0 10.2.3.1
```

**Site C:**
```
PC_C1: ip 10.3.1.10 255.255.255.0 10.3.1.1
PC_C2: ip 10.3.3.10 255.255.255.0 10.3.3.1
```

**DMZ Web Servers (all three — fix nginx config then start):**
```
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
Web_A: `ip addr add 10.1.2.10/24 dev eth0 && ip route add default via 10.1.2.1`
Web_B: `ip addr add 10.2.2.10/24 dev eth0 && ip route add default via 10.2.2.1`
Web_C: `ip addr add 10.3.2.10/24 dev eth0 && ip route add default via 10.3.2.1`

**Syslog:**
```
ip addr add 192.168.122.20/24 dev eth0
ip route add default via 192.168.122.1
rsyslogd
```

---

## Useful Commands Reference

**GNS3 VM Console:**
```bash
ifconfig                    # Check VM interface IPs
```

**Cisco ASAv:**
```
enable                          # Enter privileged EXEC mode
configure terminal              # Enter global config
show running-config             # Show full running config
show interface ip brief         # Show interface status/IPs
show nat                        # Show NAT translations
show access-list                # Show ACLs
show route                      # Show routing table
write memory                    # Save running config to startup (REQUIRED for persistence)
packet-tracer input INSIDE icmp 10.1.1.10 8 0 8.8.8.8  # Trace packet path
```

**FortiGate:**
```
get system status           # Check license status, serial, version
get system interface physical  # Check interface IPs and link state
show firewall policy        # Show configured policies
execute ping <host>         # Ping test
diagnose debug application update -1  # Enable licensing debug
diagnose debug enable       # Start debug output
diagnose debug disable      # Stop debug
diagnose debug reset        # Clear debug config
config system interface     # Enter interface config
config firewall policy      # Enter policy config
```

**pfSense:**
```
Default creds: admin / pfsense
Default LAN port: em1
GUI access: http://192.168.60.200 (via OPT3/em4 management interface)
pfctl -d                    # Disable packet filter (emergency access)
pfctl -e                    # Re-enable packet filter
```

**VPCS:**
```
ip 10.3.1.10 255.255.255.0 10.3.1.1   # Set static IP
ping <host>                             # Ping test
show ip all                             # Show IP config
```

**Windows (admin PowerShell):**
```powershell
bcdedit /set hypervisorlaunchtype off   # Disable Hyper-V for VMware
bcdedit /set hypervisorlaunchtype auto  # Re-enable Hyper-V
ipconfig | findstr "192.168.60"         # Check VMnet8 adapter IP
```

---

## Files From This Project

| File | Description |
|------|-------------|
| multi-vendor-firewall-lab-framework.md | Full project framework with phases and checklists |
| multi-vendor-firewall-lab-session-log.md | Initial planning session log |
| multi-vendor-firewall-lab-implementation.md | This file — detailed implementation log with configs, comparisons, VPN deep-dive, and Cowork handoff tasks |
| nat-translation.pcapng | (Save from Wireshark) NAT capture showing pfSense PAT rewriting 10.3.1.10 → 192.168.122.117 |
