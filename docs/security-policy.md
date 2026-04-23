# Unified Security Policy

This document defines the security policy that all three firewalls in this lab implement. It serves as the requirements specification — configured before touching any CLI, and used as the baseline for testing and validation.

**Sites:** A (Cisco ASAv), B (FortiGate), C (pfSense)  
**Zones per site:** Internal (trusted), DMZ (semi-trusted), Guest (untrusted)

---

## Addressing Scheme

| Site | Firewall | Internal | DMZ | Guest |
|------|----------|----------|-----|-------|
| A | Cisco ASAv | 10.1.1.0/24 | 10.1.2.0/24 | 10.1.3.0/24 |
| B | FortiGate | 10.2.1.0/24 | 10.2.2.0/24 | 10.2.3.0/24 |
| C | pfSense | 10.3.1.0/24 | 10.3.2.0/24 | 10.3.3.0/24 |

---

## Firewall Policy Matrix

| Source Zone | Destination Zone | Permitted Traffic | Denied |
|-------------|-----------------|-------------------|--------|
| Internal | Internet | HTTP (80), HTTPS (443), DNS (53), NTP (123) | All other |
| Internal | DMZ | HTTP (80), HTTPS (443), SSH (22, admin only) | All other |
| Internal | Guest | None | All |
| DMZ | Internet | HTTP (80), HTTPS (443) outbound (updates) | All other |
| DMZ | Internal | None | All |
| Guest | Internet | HTTP (80), HTTPS (443), DNS (53) only | All other |
| Guest | Internal | None | All |
| Guest | DMZ | None | All |
| Internet | DMZ | HTTP (80), HTTPS (443) inbound to web server | All other |
| Internet | Internal | None | All |
| Internet | Guest | None | All |

**Lab deviation — Internal outbound:** In practice, the ASA INSIDE-IN ACL uses `permit ip any any` and FortiGate Policy 1 uses `service ALL` for outbound Internal traffic. pfSense retains its default LAN allow-all rule. This is documented as a deliberate lab convenience — production would restrict to the specific services in the matrix above.

---

## NAT Requirements

### Dynamic PAT (Outbound)

| Zone | Translation | Method |
|------|-------------|--------|
| Internal | Source IP → Firewall WAN IP | Dynamic PAT |
| DMZ | Source IP → Firewall WAN IP | Dynamic PAT |
| Guest | Source IP → Firewall WAN IP | Dynamic PAT |

### Static NAT (Inbound — DMZ Web Server)

Each site has a DMZ web server that must be reachable from the Internet on ports 80 and 443.

| Site | Internal IP | Translated Destination | Ports |
|------|------------|------------------------|-------|
| A (ASA) | 10.1.2.10 | Firewall WAN IP | 80, 443 |
| B (FortiGate) | 10.2.2.10 | Firewall WAN IP | 80, 443 |
| C (pfSense) | 10.3.2.10 | Firewall WAN IP | 80, 443 |

---

## VPN Requirements

### Site-to-Site IPsec (Site A ↔ Site B)

Cross-vendor IKEv2 IPsec tunnel between Cisco ASAv (Site A) and FortiGate (Site B).

| Parameter | Target | Actual (lab) |
|-----------|--------|-------------|
| Protocol | IKEv2 | IKEv2 |
| Phase 1 Encryption | AES-256 | DES (FortiGate eval limit) |
| Phase 1 Integrity | SHA-256 | SHA-1 (FortiGate eval limit) |
| DH Group | Group 14+ | Group 20 (ECP384, FortiGate forced) |
| Phase 2 Encryption | AES-256 | DES (FortiGate eval limit) |
| Phase 2 Integrity | SHA-256 | SHA-1 (FortiGate eval limit) |
| PFS | Enabled | Disabled (DH group mismatch) |
| Authentication | Pre-shared key | Pre-shared key |

> The FortiGate eval license restricts encryption to DES and silently overrides proposal settings. In production, AES-256 + SHA-256 + DH Group 14 minimum is required. The crypto parameters are documented as-configured for the lab, not as recommended for production.

**Interesting traffic:** Site A Internal (10.1.1.0/24) ↔ Site B Internal (10.2.1.0/24)

**Note on proxy IDs:** FortiGate eval prevented setting specific proxy IDs (src-subnet/dst-subnet). Both sides use `0.0.0.0/0` as proxy IDs. In production, specific subnets should be used to limit what traffic enters the tunnel.

---

## Logging Requirements

- All firewalls send syslog to centralized collector: `192.168.122.20:514` (rsyslog on Alpine Linux Docker)
- Log denied traffic from all zones
- Log all VPN tunnel state changes
- Log NAT translations

### Syslog Configuration

| Platform | Command/Setting |
|----------|----------------|
| ASAv | `logging enable` / `logging host OUTSIDE <syslog-ip>` / `logging trap informational` |
| FortiGate | `config log syslogd setting` → `set status enable` / `set server <syslog-ip>` |
| pfSense | Status → System Logs → Settings → Remote Logging → Enable |

---

## Host Assignments

| Host | Zone | IP | Role |
|------|------|----|------|
| PC-A1 | Site A Internal | 10.1.1.10 | Workstation |
| Web-A | Site A DMZ | 10.1.2.10 | nginx web server |
| PC-A2 | Site A Guest | 10.1.3.10 | Guest client |
| PC-B1 | Site B Internal | 10.2.1.10 | Workstation |
| Web-B | Site B DMZ | 10.2.2.10 | nginx web server |
| PC-B2 | Site B Guest | 10.2.3.10 | Guest client (not provisioned — FortiGate eval limit) |
| PC-C1 | Site C Internal | 10.3.1.10 | Workstation |
| Web-C | Site C DMZ | 10.3.2.10 | nginx web server |
| PC-C2 | Site C Guest | 10.3.3.10 | Guest client |
| Syslog | WAN subnet | 192.168.122.20 | rsyslog collector |
