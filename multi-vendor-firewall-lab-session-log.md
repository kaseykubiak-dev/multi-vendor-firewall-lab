# Multi-Vendor Firewall Lab — Session Log
**Date:** April 22, 2026  
**Status:** Planning complete, ready to build

---

## What We Decided

### Project Concept
Build a multi-vendor firewall lab in GNS3 with three firewall platforms (Cisco ASAv, FortiGate VM, pfSense CE), each implementing an identical security policy across three zones (Internal, DMZ, Guest). The differentiator is the comparative analysis — not just "I labbed firewalls" but "here's when and why I'd deploy each platform."

### Platform Choice: GNS3 (not Packet Tracer)
- Packet Tracer can't run real vendor images — only supports Cisco, limited firewall support
- GNS3 runs actual ASAv, FortiGate VM, and pfSense VMs with real CLI and real behavior
- EVE-NG is an alternative but GNS3 runs locally without a dedicated server
- Hardware: 16GB RAM minimum, 32GB preferred for running multiple firewall VMs simultaneously

### Topology Overview
- **Site A** — Cisco ASAv (blue)
- **Site B** — FortiGate VM (green)
- **Site C** — pfSense CE (purple)
- Each site has three zones:
  - **Internal** (teal) — trusted workstations
  - **DMZ** (amber) — simulated web server
  - **Guest** (coral) — untrusted wireless simulation
- **IPsec VPN tunnel** between Site A (ASA) and Site B (FortiGate) for cross-vendor interop demo
- **Central syslog server** (Alpine Linux + rsyslog) collecting from all three firewalls
- **Simulated internet** connecting all three sites

### Addressing Scheme

| Site | Firewall  | Internal     | DMZ          | Guest        |
|------|-----------|--------------|--------------|--------------|
| A    | ASAv      | 10.1.1.0/24  | 10.1.2.0/24  | 10.1.3.0/24  |
| B    | FortiGate | 10.2.1.0/24  | 10.2.2.0/24  | 10.2.3.0/24  |
| C    | pfSense   | 10.3.1.0/24  | 10.3.2.0/24  | 10.3.3.0/24  |

---

## Build Phases (from framework doc)

1. **Environment Setup** (4–6 hrs) — GNS3 install, import all firewall images, deploy test hosts, verify management access
2. **Unified Security Policy** (1–2 hrs) — Write the policy matrix in plain English before touching any CLI
3. **Implementation** (11–16 hrs) — Configure each firewall sequentially: zones, ACLs, NAT, VPN (ASA↔FortiGate), syslog
4. **Testing & Validation** (3–4 hrs) — Run full test matrix from every zone on every firewall, packet captures
5. **Comparative Analysis** (4–6 hrs) — The money section. Config approach, NAT, VPN interop, management/visibility, recommendations
6. **Documentation & Packaging** (3–4 hrs) — GitHub repo, portfolio page on kaseykubiak.com

**Total estimate: ~26–38 hours**

---

## Image Sources & Gotchas

| Platform    | Source                              | Notes                                         |
|-------------|-------------------------------------|-----------------------------------------------|
| Cisco ASAv  | Cisco Software Downloads            | Requires CCO account + valid contract. CML Personal ($199/yr) is backup option |
| FortiGate VM| support.fortinet.com                | Free eval download, 15-day trial (renewable). Feeds NSE 4 cert prep |
| pfSense CE  | pfsense.org/download                | Free, community edition                       |
| OPNsense    | opnsense.org/download               | Alternative to pfSense if preferred            |
| GNS3        | gns3.com/software/download          | Version 2.2+                                  |

**Key gotcha:** ASAv image access is locked behind Cisco contract entitlements. Check CCO account first. If no access, CML Personal or swap for another Cisco platform.

---

## Deliverables

### GitHub Repo Structure
```
multi-vendor-firewall-lab/
├── README.md
├── docs/
│   ├── security-policy.md
│   ├── comparative-analysis.md
│   ├── test-results.md
│   └── diagrams/
│       ├── topology.svg
│       └── zone-map.svg
├── configs/
│   ├── asa/running-config.txt
│   ├── fortigate/running-config.txt
│   └── pfsense/config-export.xml
├── captures/
│   ├── nat-translation.pcap
│   ├── vpn-encapsulation.pcap
│   └── denied-traffic.pcap
└── screenshots/
```

### Portfolio Page (kaseykubiak.com)
- Case study under /portfolio
- Topology SVG diagram
- Key tech list + GitHub link
- Highlight sections from comparative analysis
- Screenshots of each firewall's rule set

---

## Topology Diagram
- Interactive SVG topology was created during this session
- For GitHub: recreate in Draw.io (diagrams.net) → export as SVG → save to `docs/diagrams/topology.svg`
- For site: option to build interactive React version matching V6A aesthetic

---

## How This Ties Into the Bigger Picture

- **Cert path:** FortiGate hands-on feeds NSE 4 prep; design/troubleshooting mindset aligns with CCNP ENCOR
- **Interview leverage:** Demonstrates vendor-agnostic thinking — exactly what Tier III roles expect
- **Portfolio depth:** Fills the "Networking Work (Expanding)" card on kaseykubiak.com with real, documented work
- **GitHub presence:** Clean repo with configs, docs, and diagrams shows engineering discipline

---

## Other Portfolio Project Ideas (Discussed, Not Started)

These were brainstormed as additional portfolio projects:

1. ~~Multi-Vendor Firewall Lab~~ ← this one, in progress
2. **Network Automation Portfolio** — Python + Ansible scripts (Netmiko/NAPALM, Jinja2 templates, compliance checks). Aligns with CCNP ENCOR direction.
3. **MPLS/VPN Service Lab** — PE/CE routers in EVE-NG, L3VPN + L2VPN, MP-BGP/LDP documentation. Strong differentiator — few candidates at this level can demo SP concepts.
4. **Network Monitoring Dashboard** — Grafana + Prometheus + SNMP exporters against lab devices. Shows operational maturity.
5. **Zero Trust / Segmentation Design Document** — Written design proposal for a fictional company. Shows design-level thinking.
6. **Packet Capture Analysis Write-Ups** — Wireshark walkthroughs of troubleshooting scenarios (STP, DHCP relay, MTU, TLS). Blog-style entries.

---

## Next Steps (Pick Up Here)

- [ ] Start Phase 1 — install GNS3, source firewall images
- [ ] Verify ASAv access through CCO account
- [ ] Download FortiGate VM eval from support.fortinet.com
- [ ] Download pfSense CE
- [ ] Recreate topology in Draw.io for the repo
- [ ] Work through Phase 2 security policy details (can do this with Claude)
- [ ] Begin Phase 3 implementation (ASA first)

---

## Files From This Session

- `multi-vendor-firewall-lab-framework.md` — Full project framework with phases, checklists, and time estimates
- `multi-vendor-firewall-lab-session-log.md` — This file
