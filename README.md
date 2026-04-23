# Multi-Vendor Firewall Lab: Comparative Security Architecture

A hands-on GNS3 lab comparing Cisco ASAv, FortiGate, and pfSense implementing an identical security policy across three zones — Internal, DMZ, and Guest. The goal is vendor-agnostic security thinking: not just configuring firewalls, but understanding when and why you'd choose each platform.

---

## Why This Project

Most engineers can configure one firewall vendor. This lab configures all three — with real VM images, real traffic, and real troubleshooting — then documents the differences in NAT model, ACL structure, VPN interoperability, logging, and operational behavior. The comparative analysis is the deliverable that matters, not just the configs.

---

## Lab Environment

| Component | Details |
|-----------|---------|
| Platform | GNS3 2.2.58.1 + GNS3 VM (VMware Workstation Pro) |
| Site A | Cisco ASAv 9.14(1)30 |
| Site B | FortiGate-VM64-KVM v7.6.6 (eval license) |
| Site C | pfSense CE 2.7.2 |
| Test hosts | VPCS (workstations/guests) + Alpine Linux Docker (DMZ web servers) |
| Syslog | Alpine Linux Docker + rsyslog |

---

## Network Topology

```
                       ┌──────────────┐
                       │   INTERNET   │
                       │  (simulated) │
                       └──────┬───────┘
                              │
             ┌────────────────┼────────────────┐
             │                │                │
       ┌─────┴─────┐   ┌─────┴─────┐   ┌─────┴─────┐
       │ Cisco ASA │   │ FortiGate │   │  pfSense  │
       │  (Site A) │   │  (Site B) │   │  (Site C) │
       └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
             │                │                │
    ┌────────┼────┐    ┌──────┼────┐    ┌──────┼────┐
  [INT]   [DMZ][GUEST] [INT][DMZ] [INT][DMZ][GUEST]

  ════════ IPsec VPN tunnel (Site A ↔ Site B) ════════
```

See `docs/diagrams/` for the full SVG topology and zone trust map.

### Addressing Scheme

| Site | Firewall | Internal | DMZ | Guest |
|------|----------|----------|-----|-------|
| A | Cisco ASAv | 10.1.1.0/24 | 10.1.2.0/24 | 10.1.3.0/24 |
| B | FortiGate | 10.2.1.0/24 | 10.2.2.0/24 | — (eval limit) |
| C | pfSense | 10.3.1.0/24 | 10.3.2.0/24 | 10.3.3.0/24 |

---

## Security Policy

All three firewalls implement the same policy:

| Source | Destination | Permitted |
|--------|-------------|-----------|
| Internal | Internet | HTTP/S, DNS, NTP |
| Internal | DMZ | HTTP/S, SSH (admin) |
| DMZ | Internet | HTTP/S (updates) |
| Guest | Internet | HTTP/S, DNS only |
| Internet | DMZ | HTTP/S inbound (web server via static NAT) |
| Any → Internal | — | Denied |
| Guest → Internal/DMZ | — | Denied |

Full policy matrix with NAT and VPN requirements: [`docs/security-policy.md`](docs/security-policy.md)

---

## Key Findings

**NAT model:** pfSense automatic outbound NAT requires zero config. FortiGate integrates NAT per-policy with `set nat enable`. ASA uses explicit network objects — most verbose, most granular, supports twice-NAT.

**Licensing behavior:** FortiGate's unlicensed VM silently drops all forwarded traffic before the policy engine. ASA throttles to 100 Kbps but still forwards. pfSense has no restriction. This is operationally significant — a misconfigured-looking FortiGate may just be unlicensed.

**Cross-vendor VPN:** IKEv2 IPsec tunnel between ASAv and FortiGate required resolving five distinct issues — proposal mismatches, proxy ID conflicts, a crypto map ACL binding loss, and an ipsec-spoof false positive. Every issue is documented with root cause and fix in [`docs/vpn-deep-dive.md`](docs/vpn-deep-dive.md).

**Logging:** FortiGate produces the most detailed syslog (structured key-value pairs with full session telemetry). ASA provides the clearest NAT visibility. pfSense exports minimal syslog by default.

**Restart behavior:** pfSense and FortiGate recovered cleanly from GNS3 restarts. ASAv suffered a QEMU virtual NIC corruption bug after VM suspend/resume — WAN interface became non-functional despite showing up/up with correct ARP.

Full analysis: [`docs/comparative-analysis.md`](docs/comparative-analysis.md)

---

## Repository Structure

```
multi-vendor-firewall-lab/
├── README.md
├── docs/
│   ├── security-policy.md        # Unified policy matrix and requirements
│   ├── comparative-analysis.md   # Full vendor comparison — the main deliverable
│   ├── test-results.md           # Pass/fail test matrix for all three sites
│   ├── vpn-deep-dive.md          # Cross-vendor IPsec: config, theory, troubleshooting
│   ├── troubleshooting-log.md    # 26 issues encountered and resolved
│   └── diagrams/
│       ├── topology.svg          # Network topology
│       └── zone-map.svg          # Zone trust model
├── configs/
│   ├── asa/
│   │   └── running-config.txt    # Sanitized ASA running config
│   ├── fortigate/
│   │   └── running-config.txt    # Sanitized FortiGate config
│   └── pfsense/
│       └── pfsense-notes.txt     # GUI-based settings documented
├── captures/
│   └── nat-translation.pcapng    # PAT rewrite: 10.3.1.10 → pfSense WAN IP
└── screenshots/
    └── ...                       # Firewall dashboard and rule screenshots
```

---

## How to Reproduce

### Prerequisites
- GNS3 2.2.x with GNS3 VM (VMware Workstation Pro or VirtualBox)
- Hyper-V disabled if using VMware (`bcdedit /set hypervisorlaunchtype off` + reboot)
- 16GB RAM minimum; 32GB recommended for running all three firewalls simultaneously

### Image Sources

| Platform | Source | Notes |
|----------|--------|-------|
| Cisco ASAv | Cisco Software Downloads (CCO account + contract) | `asav9-14-1-30.qcow2` |
| FortiGate VM | [support.fortinet.com](https://support.fortinet.com) → VM Images → KVM | Free eval, register for license |
| pfSense CE | [atxfiles.netgate.com/mirror/downloads/](https://atxfiles.netgate.com/mirror/downloads/) | Use legacy ISO, not the Netgate online installer |
| GNS3 | [gns3.com](https://www.gns3.com/software/download) | All-in-one Windows installer |

### Setup Order
1. Import all three firewall images into GNS3
2. Deploy VPCS hosts and Alpine Docker containers per the topology
3. Apply configs from the `configs/` directory to each firewall
4. For pfSense, replicate the GUI settings documented in `configs/pfsense/pfsense-notes.txt`
5. Verify basic connectivity before adding VPN — see `docs/vpn-deep-dive.md` for VPN bring-up order

### Known Gotchas
- pfSense: use the **legacy ISO** from atxfiles.netgate.com, not the Netgate online installer — the online installer doesn't work in GNS3
- FortiGate: activate eval license before testing traffic forwarding — unlicensed VMs silently drop all forwarded traffic
- ASAv: first boot takes 10–20 minutes with a double-reboot cycle — this is normal
- ASAv: run `write memory` after every config change or changes are lost on reload
- FortiGate DHCP: unset `source-ip` before changing interface IPs (`config system dns → unset source-ip → end`)

---

## Related

- **Portfolio writeup:** [kaseykubiak.com](https://kaseykubiak.com)
- **Cert path:** NSE 4 (FortiGate), CCNP ENCOR
