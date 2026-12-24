#  Infrastructure Security — LUXA Network

**Maintainer:** Simohamed Mohtaram ([@simohamedmohtaram-star](https://github.com))  
 Validator node hardening, server infrastructure security, and operational resilience for **LUXA Network (`luxa-1`)**.

---

## 📖 Overview

This repository documents the security architecture, system hardening baselines, network configurations, and operational procedures used to secure and maintain high-availability validator infrastructure on the **LUXA Network (`luxa-1`)**.

## 🎯 Core Security Pillars

- **Validator Node Hardening:** Minimizing attack surfaces at the OS and application layers, strict privilege separation, and secure key management.
- **Network & Perimeter Defense:** Firewall rule enforcement, sentry node topology, DDoS mitigation, and restricted RPC/P2P port exposure.
- **Operational Resilience:** Automated monitoring, real-time alerting, high-availability failover strategies, and disaster recovery playbooks.
- **Compliance & Auditing:** Continuous vulnerability scanning, configuration drift detection, and immutable audit logging.

---

## 🏗️ Infrastructure Architecture

```text
[ Public P2P Network ]
         │
         ▼
┌─────────────────────┐
│    Sentry Nodes     │  <-- Public-facing, DDoS-protected, Firewall-filtered
└──────────┬──────────┘
           │ (Private VPN / WireGuard Tunnel)
           ▼
┌─────────────────────┐
│   Validator Node    │  <-- Isolated, No public IP exposure, Hardened OS
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Remote Signer /    │  <-- Air-gapped / KMS / HSM-backed signing
│   Key Management    │
└─────────────────────┘
```

---

## 🔒 Security Baseline & Hardening Checklist

### 1. Operating System & Access Control
- [x] Minimal base OS installation with unnecessary packages and services disabled.
- [x] SSH hardening: key-based authentication only, root login disabled, custom port, and `fail2ban` active.
- [x] Principle of Least Privilege (PoLP) enforced with dedicated non-root service accounts.
- [x] Automated unattended security upgrades enabled.

### 2. Network & Firewall
- [x] Default-deny inbound firewall policy (`UFW` / `nftables`).
- [x] Validator node isolated from direct public internet traffic via private tunneling (`WireGuard`).
- [x] RPC, gRPC, and Prometheus metrics endpoints bound strictly to localhost or internal monitoring networks.

### 3. Key Management & Signing
- [x] Consensus keys decoupled from the validator host via remote signing (e.g., Horcrux / TMKMS).
- [x] Encrypted backups stored offline across geographically distributed locations.

### 4. Monitoring & Incident Response
- [x] Real-time telemetry with **Prometheus** and **Grafana** (missed blocks, peer count, CPU/RAM/Disk I/O).
- [x] Instant alerting via **PagerDuty / Telegram / Discord** for node downtime or double-sign prevention triggers.
- [x] Documented runbooks for rapid node migration and emergency recovery.

---

## 📂 Repository Structure

```text
├── configs/             # Sanitized firewall, SSH, and systemd service templates
├── scripts/             # Hardening automation and health-check scripts
├── monitoring/          # Prometheus alert rules and Grafana dashboard JSONs
└── runbooks/            # Incident response, failover, and disaster recovery guides
```

---


## 🤝 Contact & Contributions

Maintained by **Simohamed Mohtaram** ([@simohamedmohtaram-star](https://github.com)).  
For security inquiries, peer coordination on `luxa-1`, or infrastructure collaboration, feel free to open an issue or reach out via GitHub.
