# Homelab: Proxmox Zero-Trust Infrastructure & Automated Active Defense SIEM

A hands-on infrastructure, network security, and SecOps engineering lab built on bare-metal **Proxmox VE**, **policy-based WireGuard & Tailscale Zero Trust routing**, **DNS filtering**, and **automated SIEM active defense**. Designed to model enterprise segmentation, kernel-level performance tuning, least-privilege automation, and encrypted CGNAT-bypass access without exposing public ingress ports.

> [!NOTE]
> **Sanitization Notice:** All IP addresses, VLAN IDs, and subnets shown below (e.g., `10.10.x.0/24`) are sanitized RFC 1918 placeholder examples. Real LAN/Tailscale/WireGuard IPs, hostnames, API tokens, and credentials have been omitted.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Lab 1: Proxmox VE Virtualization, Zero Trust & Policy-Based VPN Lab](#lab-1-proxmox-ve-virtualization-zero-trust--policy-based-vpn-lab)
- [Lab 2: SIEM & Automated Active Defense Lab](#lab-2-siem--automated-active-defense-lab)
- [Planned Upgrades](#planned-upgrades)

---

## Architecture Overview

Remote administration and service access traverse encrypted overlay and Zero Trust tunnels—eliminating exposed public ports while bypassing ISP CGNAT. Workloads are isolated across dedicated Proxmox LXC containers and VMs with host-level firewall policies, network-wide DNS filtering, and policy-based WireGuard egress routing.

```mermaid
flowchart TD
    User["Remote Admin / Client"] --> Access["Encrypted Access Layer (Zero Public Ingress)"]
    Access --> TS["Tailscale Mesh VPN + Exit Node + Tailscale SSH"]
    Access --> CF["Cloudflare Zero Trust Tunnel"]
    Access --> VLESS["VLESS VPN + DNS-over-HTTPS (DoH)"]

    TS --> PVE["Proxmox VE Bare-Metal Host (Intel N100, LVM Thin Pool, zram)"]
    CF --> PVE
    VLESS --> PVE

    PVE --> DNS["Unprivileged LXC: AdGuard Home DNS Filtering (10.10.10.0/24 - Sanitized)"]
    PVE --> GW["Gateway / App LXC: WireGuard wg0 + Tailscale Exit Node + Docker Bridge (10.10.20.0/24 - Sanitized)"]
    PVE --> Z3["Security / SIEM Zone: Wazuh & Splunk (10.10.30.0/24 - Sanitized)"]
    PVE --> Z4["Isolated Honeypot Zone (10.10.99.0/24 - Sanitized)"]

    GW -->|fwmark Policy Routing via wg0| WG["Encrypted WireGuard Upstream Relay (API-Switched via vpn-geo)"]
    GW -->|Syslog & Agent Telemetry| Z3
    Z4 -->|Captured Recon & Auth Logs| Z3
```

---

## Lab 1: Proxmox VE Virtualization, Zero Trust & Policy-Based VPN Lab

**Timeline:** Jan 2026 – Present  
**Tech Stack:** Proxmox VE (Intel N100), Ubuntu / Debian Linux, WireGuard (`wg0` with `fwmark` policy routing), Tailscale (Exit Node & Tailscale SSH), Cloudflare Zero Trust Tunnels, VLESS VPN, AdGuard Home, DNS-over-HTTPS (DoH), Docker Compose, Linux Firewalls, Bash

### Key Engineering Highlights

- **Policy-Based Whole-Node VPN & Zero-Trust Exit Node:**
  - Replaced nested container VPNs with a clean **single-tunnel host WireGuard (`wg0`)** architecture using Linux policy routing (`fwmark` + dedicated routing table) to eliminate double-VPN conflicts and route the node, isolated Docker bridge workloads, and **Tailscale Exit Node** traffic cleanly.
  - Enabled **Tailscale SSH** alongside **Cloudflare Zero Trust Tunnels** and **VLESS VPN** to achieve CGNAT-bypass remote administration with zero open public ingress ports.
- **Least-Privilege VPN Relay Automation (`vpn-geo` CLI):**
  - Built a custom Bash CLI (`vpn-geo`) backed by a scoped `NOPASSWD` `sudoers` helper (`/usr/local/sbin/vpn-geo-apply`) to query upstream WireGuard relay APIs and dynamically rotate active tunnel endpoints by region in ~2 seconds—limiting root privileges strictly to the configuration apply wrapper.
- **Segmented LXC Design & Hardware Passthrough:**
  - Deployed **AdGuard Home** inside a dedicated **unprivileged LXC** (`unprivileged=1`, `nesting=1`, `protection=1`) for network-wide DNS filtering and encrypted DNS-over-HTTPS (DoH).
  - Configured isolated containerized microservices via **Docker Compose** on a dedicated application/gateway LXC with `/dev/net/tun` and Intel QuickSync (`/dev/dri`) hardware transcoding passthrough, `onboot=1` resilience, and container protection flags.
- **Hypervisor, Storage & Linux Kernel Tuning:**
  - Managed **LVM thin-provisioning** (`local-lvm`) with live filesystem expansion and `pct fstrim` thin-pool block reclamation.
  - Hardened host logging by capping `systemd-journald` retention (`256M` / `14day`), configured prioritized **zram** compressed swap ahead of disk swap, and tuned `/etc/sysctl.d/` kernel parameters (`vm.swappiness=15`, `vm.vfs_cache_pressure=50`, and `2.5 MB` UDP socket buffers for WireGuard/Tailscale throughput).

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

- [ ] Enable **Proxmox VE built-in Firewall (`pve-firewall`)** and strict `nftables` micro-segmentation rules between LXC zones (zero extra VM/RAM overhead on the Intel N100 host).
- [ ] Forward **AdGuard Home** DNS query logs and host `auditd` / firewall logs for lightweight DNS threat hunting and anomaly detection.
- [ ] Offload multi-subnet firewall, IDS, and identity governance labs to **Microsoft Azure / Entra ID** (aligned with SC-300 & Terraform Infrastructure-as-Code).
