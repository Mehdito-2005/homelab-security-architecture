# Homelab: Proxmox Zero-Trust Infrastructure & Automated Active Defense SIEM

A hands-on infrastructure, network security, and SecOps engineering lab built on **Proxmox VE**, **Zero Trust remote access**, and **automated SIEM active defense**. Designed to model enterprise network segmentation, encrypted CGNAT-bypass remote access, and automated threat containment without exposing public ingress ports.

> [!NOTE]
> **Sanitization Notice:** All IP addresses, VLAN IDs, and subnets shown below (e.g., `10.10.x.0/24`) are sanitized RFC 1918 placeholder examples. Real hostnames, Tailscale node IDs, tunnel tokens, and credentials have been omitted.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Lab 1: Home Virtualization & Zero Trust Network Lab](#lab-1-home-virtualization--zero-trust-network-lab)
- [Lab 2: SIEM & Automated Active Defense Lab](#lab-2-siem--automated-active-defense-lab)
- [Planned Upgrades](#planned-upgrades)

---

## Architecture Overview

Remote administration and service access are routed exclusively through encrypted overlay and Zero Trust tunnels—eliminating exposed public ports while traversing ISP CGNAT. Internal workloads are separated into isolated virtualization zones with host-level and network-level firewall enforcement.

```mermaid
flowchart TD
    User["Remote Admin / Client"] --> Access["Encrypted Access Layer (Zero Public Ingress)"]
    Access --> CF["Cloudflare Zero Trust Tunnel"]
    Access --> TS["Tailscale Mesh VPN + Exit Node"]
    Access --> VLESS["VLESS VPN + DNS-over-HTTPS (DoH)"]

    CF --> PVE["Proxmox VE Hypervisor (Linux Bridge & VLANs)"]
    TS --> PVE
    VLESS --> PVE

    PVE --> Z1["Management Zone (10.10.10.0/24 - Sanitized)"]
    PVE --> Z2["Isolated App / LXC Workloads (10.10.20.0/24 - Sanitized)"]
    PVE --> Z3["Security / SIEM Zone: Wazuh & Splunk (10.10.30.0/24 - Sanitized)"]
    PVE --> Z4["Isolated Honeypot Zone (10.10.99.0/24 - Sanitized)"]

    Z2 -->|Syslog & Agent Telemetry| Z3
    Z4 -->|Captured Recon & Auth Logs| Z3
```

---

## Lab 1: Home Virtualization & Zero Trust Network Lab

**Timeline:** Jan 2026 – Present  
**Tech Stack:** Proxmox VE, Debian / Ubuntu Linux, Cloudflare Zero Trust Tunnels, Tailscale (Mesh VPN & Exit-Node Routing), VLESS VPN, DNS-over-HTTPS (DoH), VLAN Segmentation, Linux Firewalls

### Key Engineering Highlights

- **Zero Trust & CGNAT-Bypass Remote Access:** Engineered an encrypted **VLESS VPN** tunnel paired with **Cloudflare Zero Trust Tunnels** and **Tailscale** exit-node routing to bypass ISP CGNAT and provide low-latency remote access without opening public inbound firewall ports.
- **Encrypted DNS Privacy:** Configured **DNS-over-HTTPS (DoH)** resolution to protect outbound DNS queries from local interception and tampering.
- **Virtualization & Network Segmentation:** Architected isolated virtual machines and LXC containers on **Proxmox VE**, enforcing inter-zone network segmentation and Linux firewall policies across management, application, and security workloads.
- **Hardened Service Administration:** Provisioned and hardened self-hosted Linux workloads with dedicated storage pools, least-privilege service isolation, and controlled compute allocation for reliable concurrent access.

---

## Lab 2: SIEM & Automated Active Defense Lab

**Timeline:** Dec 2025 – Present  
**Tech Stack:** Wazuh, Splunk, Linux Firewalls (`iptables` / `nftables`), Isolated Network Honeypots

### Key Engineering Highlights

- **SIEM Telemetry & Alert Tuning:** Administered **Wazuh** and **Splunk** to ingest, parse, and correlate host and network telemetry, tuning custom detection rules and alert thresholds to filter baseline noise and surface high-severity threats.
- **Automated Active Defense:** Implemented automated active-response workflows to detect inbound SSH brute-force attempts and Nmap reconnaissance scans and dynamically block offending source IPs via host firewall rules.
- **Network Honeypots & Triage:** Deployed isolated network honeypots to safely capture unauthorized lateral movement and early-stage reconnaissance, using trapped activity for real-time alert triage and rule validation.

### Automated Active-Response Flow

```mermaid
sequenceDiagram
    participant Attacker as "Unauthorized Scanner / Attacker"
    participant Host as "Linux Host / Isolated Honeypot"
    participant Agent as "Wazuh Agent"
    participant Manager as "Wazuh Manager (SIEM)"
    participant FW as "Host Firewall"

    Attacker->>Host: Nmap recon scan / SSH brute-force attempts
    Host->>Agent: Auth & network logs recorded
    Agent->>Manager: Forward structured telemetry
    Manager->>Manager: Match custom correlation rule & threshold
    Manager->>Agent: Trigger Active Response command
    Agent->>FW: Dynamically block source IP
```

---

## Planned Upgrades

- [ ] Deploy virtualized **OPNsense / pfSense** gateway inside Proxmox VE for centralized VLAN routing and firewall policy management.
- [ ] Integrate **Suricata / Zeek** IDS/NSM telemetry into Wazuh and Splunk for deep East–West and North–South traffic visibility.
- [ ] Replicate network segmentation patterns in **Microsoft Azure / Entra ID** (aligned with SC-300 & Terraform Infrastructure-as-Code).
