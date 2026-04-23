# Multi-Vendor Firewall Lab — Project Framework

## Project Overview

**Title:** Multi-Vendor Firewall Lab: Comparative Security Architecture  
**Portfolio Tag:** Network Security / Firewall Engineering / Multi-Vendor  
**Platform:** GNS3 (local workstation)  
**GitHub Deliverable:** Full config repo + written analysis  
**Site Deliverable:** Portfolio case study on kaseykubiak.com  

---

## Why This Project Matters

This lab demonstrates vendor-agnostic security thinking — the ability to implement
the same security policy across different firewall platforms and articulate the tradeoffs.
Most candidates can configure one vendor. Very few can walk through the same use case on
Cisco ASA, FortiGate, and pfSense, explain where each shines, and back it up with working configs.

---

## Phase 1 — Environment Setup

### GNS3 Build

| Component | Image / VM | Notes |
|---|---|---|
| Cisco ASAv | ASAv 9.x image | Requires valid Cisco account for download |
| FortiGate VM | FortiGate-VM64 (eval) | Free from Fortinet support portal — 15-day trial, renewable |
| pfSense / OPNsense | FreeBSD ISO (latest stable) | Free, community edition |
| Internal hosts | Alpine Linux or TinyCore VMs | Lightweight test endpoints |
| Router (optional) | Cisco IOSv or VyOS | For inter-zone routing if not using FW as gateway |

### Network Topology

```
                        ┌──────────────┐
                        │   INTERNET   │
                        │  (simulated) │
                        └──────┬───────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
        ┌─────┴─────┐   ┌─────┴─────┐   ┌─────┴─────┐
        │  Cisco ASA │   │ FortiGate │   │  pfSense  │
        │  (Site A)  │   │  (Site B) │   │  (Site C) │
        └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
              │                │                │
     ┌────────┼────┐    ┌─────┼────┐    ┌──────┼────┐
     │        │    │    │     │    │    │      │    │
   [INT]   [DMZ] [GUEST] [INT] [DMZ] [GUEST] [INT] [DMZ] [GUEST]
```

Each firewall gets three identical security zones:
- **INTERNAL** — Trusted workstations (10.x.1.0/24 per site)
- **DMZ** — Simulated web server (10.x.2.0/24 per site)
- **GUEST** — Untrusted wireless simulation (10.x.3.0/24 per site)

### Addressing Scheme

| Site | Firewall | Internal | DMZ | Guest |
|---|---|---|---|---|
| A | ASA | 10.1.1.0/24 | 10.1.2.0/24 | 10.1.3.0/24 |
| B | FortiGate | 10.2.1.0/24 | 10.2.2.0/24 | 10.2.3.0/24 |
| C | pfSense | 10.3.1.0/24 | 10.3.2.0/24 | 10.3.3.0/24 |

### Milestone Checklist
- [ ] GNS3 installed and verified (version 2.2+)
- [ ] All three firewall images imported and booting cleanly
- [ ] Test hosts deployed in each zone
- [ ] Basic management access confirmed on all firewalls
- [ ] Topology diagram saved as SVG/PNG for documentation

---

## Phase 2 — Unified Security Policy

Before touching any CLI, define the policy in plain English. This becomes the
"requirements doc" that each firewall must implement identically.

### Security Policy Matrix

| Source Zone | Destination Zone | Permitted Traffic | Denied |
|---|---|---|---|
| Internal | Internet | HTTP/S, DNS, NTP | All other |
| Internal | DMZ | HTTP/S, SSH (admin only) | All other |
| Internal | Guest | None | All |
| DMZ | Internet | HTTP/S outbound (updates) | All other |
| DMZ | Internal | None | All |
| Guest | Internet | HTTP/S, DNS only | All other |
| Guest | Internal | None | All |
| Guest | DMZ | None | All |
| Internet | DMZ | HTTP/S inbound (web server) | All other |
| Internet | Internal | None | All |
| Internet | Guest | None | All |

### NAT Requirements
- Internal → Internet: Dynamic PAT (hide NAT)
- DMZ web server: Static NAT (1:1 mapping to public-facing IP)
- Guest → Internet: Dynamic PAT through separate public IP (or same with different pool)

### VPN Requirements
- Site-to-site IPsec tunnel between Site A (ASA) and Site B (FortiGate)
- Demonstrate cross-vendor VPN interoperability
- IKEv2, AES-256, SHA-256, DH Group 14 minimum

### Logging & Monitoring
- All firewalls send syslog to a central collector (rsyslog on Alpine VM)
- Log denied traffic from all zones
- Log all VPN tunnel state changes

### Milestone Checklist
- [ ] Security policy matrix finalized (the table above, reviewed and adjusted)
- [ ] NAT requirements documented
- [ ] VPN parameters agreed (crypto map / IKE settings)
- [ ] Logging destination configured and receiving test messages

---

## Phase 3 — Implementation (Per Vendor)

Work through each firewall sequentially. Complete one fully before moving to the next.

### For EACH Firewall, Implement:

**3A. Interface & Zone Configuration**
- Assign interfaces to zones
- Set security levels (ASA) / zone policies (FortiGate) / interface groups (pfSense)
- Verify basic connectivity between directly connected hosts

**3B. Access Control / Firewall Rules**
- Implement the full security policy matrix from Phase 2
- Use named object groups / address objects for clean, readable rules
- Document any vendor-specific quirks (e.g., ASA implicit deny vs. FortiGate default policy)

**3C. NAT Implementation**
- Configure dynamic PAT for Internal and Guest
- Configure static NAT for DMZ web server
- Verify with traffic tests from each zone

**3D. VPN Configuration (ASA ↔ FortiGate)**
- Configure site-to-site IPsec between ASA and FortiGate
- Verify tunnel establishment and traffic flow
- Document the IKE/IPsec parameters on both sides

**3E. Syslog Integration**
- Point all firewalls to the central syslog VM
- Generate test traffic (permitted and denied) and confirm log capture
- Screenshot or export sample log entries

### Milestone Checklist (repeat per vendor)
- [ ] Zones configured, interfaces up
- [ ] All policy matrix rules implemented
- [ ] NAT working (PAT + static verified)
- [ ] VPN tunnel up (ASA/FortiGate only)
- [ ] Syslog receiving from this firewall
- [ ] Running config exported and saved to repo

---

## Phase 4 — Testing & Validation

### Test Matrix

Run every test from every zone on every firewall. This is the proof your policy works.

| Test | From | To | Expected Result |
|---|---|---|---|
| curl http://dmz-web | Internal | DMZ | 200 OK |
| curl http://external-site | Internal | Internet | 200 OK |
| ping internal-host | Guest | Internal | Blocked / timeout |
| curl http://external-site | Guest | Internet | 200 OK |
| ssh internal-host | Guest | Internal | Blocked |
| curl http://dmz-web | Internet | DMZ (via static NAT) | 200 OK |
| ssh dmz-web | Internet | DMZ | Blocked |
| ping internal-host | DMZ | Internal | Blocked |
| VPN tunnel traffic | Site A Internal | Site B Internal | Success |

### Packet Captures
- Capture at least 2-3 interesting flows with tcpdump or Wireshark
- Focus on: NAT translation in action, VPN encapsulation, denied traffic
- Save .pcap files to the repo, write brief analysis for each

### Milestone Checklist
- [ ] Full test matrix executed on all three firewalls
- [ ] Results documented (pass/fail per test per vendor)
- [ ] Packet captures saved with analysis notes
- [ ] Any failed tests investigated and resolved

---

## Phase 5 — Comparative Analysis (The Money Section)

This is what separates this project from "I labbed some firewalls."

### Write-Up Structure

**1. Configuration Approach Comparison**
- How each vendor structures zones / security levels
- ACL syntax and rule ordering differences
- Object/group management

**2. NAT Implementation Comparison**
- ASA's twice-NAT vs auto-NAT
- FortiGate's VIP / IP pool model
- pfSense's NAT rule approach
- Which is most intuitive? Which is most flexible?

**3. VPN Interoperability Notes**
- What worked out of the box
- What required troubleshooting (crypto mismatches, etc.)
- Gotchas for cross-vendor IPsec

**4. Management & Visibility**
- CLI vs GUI experience per platform
- Logging quality and detail differences
- Which platform gives the best operational visibility?

**5. Strengths & Weaknesses Summary Table**

| Criteria | ASA | FortiGate | pfSense |
|---|---|---|---|
| ACL flexibility | | | |
| NAT clarity | | | |
| VPN interop ease | | | |
| GUI quality | | | |
| Logging depth | | | |
| Learning curve | | | |
| Best suited for | | | |

**6. Recommendations**
- When would you deploy each platform?
- What would you recommend for a 50-person office? A 500-person enterprise? A branch site?

### Milestone Checklist
- [ ] All five comparison sections drafted
- [ ] Summary table completed with honest assessments
- [ ] Recommendations written with real-world sizing context
- [ ] Peer-reviewed or self-edited for clarity

---

## Phase 6 — Documentation & Portfolio Packaging

### GitHub Repository Structure

```
multi-vendor-firewall-lab/
├── README.md                    # Project overview + topology diagram
├── docs/
│   ├── security-policy.md       # The unified policy matrix
│   ├── comparative-analysis.md  # Phase 5 write-up
│   ├── test-results.md          # Full test matrix with results
│   └── diagrams/
│       ├── topology.svg         # Network topology
│       └── zone-map.svg         # Zone trust model
├── configs/
│   ├── asa/
│   │   └── running-config.txt
│   ├── fortigate/
│   │   └── running-config.txt
│   └── pfsense/
│       └── config-export.xml
├── captures/
│   ├── nat-translation.pcap
│   ├── vpn-encapsulation.pcap
│   └── denied-traffic.pcap
└── screenshots/
    ├── asa-dashboard.png
    ├── fortigate-policy-view.png
    └── pfsense-rules.png
```

### Portfolio Page Content (kaseykubiak.com)

Create a case study page under /portfolio that includes:
- Project summary (2-3 sentences)
- Topology diagram (the SVG)
- Key technologies list
- Link to the GitHub repo
- 3-4 highlight sections from the comparative analysis
- Screenshots of each firewall's rule set

### Milestone Checklist
- [ ] GitHub repo created, organized per structure above
- [ ] README written with clear project description
- [ ] All configs committed (sanitized — no real IPs or passwords)
- [ ] Diagrams exported as SVG
- [ ] Portfolio page designed and deployed on kaseykubiak.com

---

## Suggested Build Order & Time Estimates

| Phase | Estimated Time | Priority |
|---|---|---|
| Phase 1 — Environment Setup | 4–6 hours | Start here |
| Phase 2 — Security Policy | 1–2 hours | Do before any config work |
| Phase 3A-3E — ASA Implementation | 4–6 hours | First vendor |
| Phase 3A-3E — FortiGate Implementation | 4–6 hours | Second vendor |
| Phase 3A-3E — pfSense Implementation | 3–4 hours | Third vendor |
| Phase 4 — Testing & Validation | 3–4 hours | Don't skip this |
| Phase 5 — Comparative Analysis | 4–6 hours | The differentiator |
| Phase 6 — Documentation & Packaging | 3–4 hours | Ship it |
| **Total** | **~26–38 hours** | |

---

## Quick-Reference: Image Sources

| Platform | Where to Get It |
|---|---|
| Cisco ASAv | Cisco Software Downloads (requires CCO account + valid contract) |
| FortiGate VM | [support.fortinet.com](https://support.fortinet.com) — free eval download |
| pfSense CE | [pfsense.org/download](https://www.pfsense.org/download/) |
| OPNsense (alt) | [opnsense.org/download](https://opnsense.org/download/) |
| GNS3 | [gns3.com/software/download](https://www.gns3.com/software/download) |

---

## Notes

- **ASAv image access:** If you don't have Cisco contract access, check if your CCNA
  account grants any eval access, or use the ASA in CML Personal if you have a subscription.
  Alternatively, swap ASA for a Cisco Meraki vMX if that's easier to source.
- **FortiGate eval:** The free trial image is fully functional — just re-register periodically.
  This also reinforces your NSE cert path since you're hands-on with FortiOS.
- **Sanitize configs:** Before pushing to GitHub, strip any sensitive data. Use placeholder
  IPs (192.0.2.x / documentation range) if you want to be extra careful.
- **Draw.io for diagrams:** Free, exports SVG, and produces clean network diagrams.
  Use it for the topology and zone maps.
