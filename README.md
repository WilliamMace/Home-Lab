# Home-Lab

A cybersecurity home lab environment for building and managing networks, endpoints, servers, and security infrastructure. Designed for hands-on practice across the full spectrum of cybersecurity operations.

## Overview

This repository documents my home lab setup, including network infrastructure, server deployments, endpoint configurations, security tooling, and hardening procedures. The lab serves as a practical environment for building real-world IT and cybersecurity skills aligned with DoD and federal security standards.

## Lab Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         Host Machine                              │
│                                                                    │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐  │
│  │   pfSense     │  │   Windows     │  │   Ubuntu Server       │  │
│  │   Firewall    │  │   Server 2022 │  │   (DNS/DHCP/NTP)      │  │
│  │   (Gateway)   │  │   (DC/AD/GPO) │  │                       │  │
│  └───────┬───────┘  └───────┬───────┘  └───────────┬───────────┘  │
│          │                  │                       │              │
│  ┌───────┴──────────────────┴───────────────────────┴───────────┐  │
│  │                  Internal Lab Network                         │  │
│  │                  10.0.0.0/24                                  │  │
│  └───────┬──────────┬──────────┬──────────┬──────────┬──────────┘  │
│          │          │          │          │          │              │
│  ┌───────┴───┐ ┌────┴────┐ ┌──┴───────┐ ┌┴────────┐ ┌┴──────────┐│
│  │ Win 10    │ │ Win 11  │ │ Kali     │ │ SIEM    │ │ Vulnerable ││
│  │ Endpoint  │ │Endpoint │ │ Linux    │ │ Server  │ │ Targets    ││
│  │ (Client)  │ │(Client) │ │ (SecOps) │ │(Splunk) │ │(DVWA/etc) ││
│  └───────────┘ └─────────┘ └──────────┘ └─────────┘ └───────────┘│
└──────────────────────────────────────────────────────────────────┘
```

## Virtual Machines

| VM | OS | Role | Status |
|----|----|------|--------|
| pfSense | FreeBSD | Firewall / Router / Gateway / VPN | Planned |
| DC01 | Windows Server 2022 | Domain Controller / AD / DNS / GPO | Planned |
| SRV01 | Ubuntu Server 22.04 | DHCP / DNS / NTP / File Services | Planned |
| WKS01 | Windows 10 Pro | Domain-Joined Endpoint | Planned |
| WKS02 | Windows 11 Pro | Domain-Joined Endpoint | Planned |
| KALI | Kali Linux | Security Operations / Testing | Planned |
| SIEM01 | Ubuntu Server 22.04 | SIEM / Log Collection (Splunk or Security Onion) | Planned |
| VULN01 | Various | Vulnerable Targets (Metasploitable / DVWA) | Planned |

> "Planned" means the build has not been performed yet. Setup guides below are ready to execute — statuses will move to "Complete" as each VM is actually deployed and verified, with evidence captured under `evidence/`.

## Setup Guides Available

- [pfSense Firewall Setup Guide](docs/setup-guides/pfSense-Firewall-Setup-Guide.md)
- [Kali Linux SecOps Setup Guide](docs/setup-guides/Kali-Linux-SecOps-Setup-Guide.md)
- [Windows Server 2022 STIG Hardening Checklist](docs/hardening/Windows-Server-2022-STIG-Hardening-Checklist.md)

## Repository Structure

```
Home-Lab/
|-- docs/
|   |-- architecture/       # Network diagrams and topology
|   |-- setup-guides/       # Step-by-step VM and network setup guides
|   |-- hardening/          # OS and service hardening checklists
|   |-- procedures/         # SOPs for lab operations
|
|-- configs/
|   |-- network/
|   |   |-- pfsense/        # Firewall rules, NAT, VPN configs
|   |   |-- vlans/          # VLAN segmentation configs
|   |   |-- dns-dhcp/       # DNS and DHCP server configs
|   |
|   |-- servers/
|   |   |-- active-directory/  # GPO exports, OU structure, AD configs
|   |   |-- file-server/       # SMB shares, permissions
|   |   |-- siem/              # Splunk/Security Onion configs
|   |
|   |-- endpoints/
|   |   |-- windows/        # Endpoint policies, registry tweaks
|   |   |-- linux/          # Client configs and hardening
|
|-- scripts/
|   |-- provisioning/       # VM setup and deployment automation
|   |-- network/            # Network configuration scripts
|   |-- hardening/          # Automated hardening scripts
|   |-- monitoring/         # Log collection and alerting scripts
|
|-- evidence/
|   |-- screenshots/        # Lab setup documentation
|   |-- reports/            # Assessment and scan reports
|
|-- LICENSE
|-- README.md
```

## Lab Focus Areas

### Networking
- Firewall configuration and rule management (pfSense)
- VLAN segmentation and network isolation
- VPN setup and remote access
- DNS, DHCP, and NTP services
- Network traffic analysis and monitoring

### Server Administration
- Windows Server 2022 deployment and management
- Active Directory domain services (AD DS)
- Group Policy Object (GPO) creation and enforcement
- Linux server administration (Ubuntu)
- File sharing and permission management

### Endpoint Management
- Domain-joined Windows workstation configuration
- Endpoint hardening and baseline configuration
- Software deployment and patch management
- User account management and access control

### Security Operations
- SIEM deployment and log correlation (Splunk / Security Onion)
- Incident response procedures and playbooks
- Threat hunting exercises
- Alert triage and investigation
- Security event monitoring and analysis

### GRC and Compliance
- Implement NIST 800-53 controls in a live environment
- Apply DISA STIGs to servers and workstations
- Practice RMF authorization documentation
- Generate compliance reports using Security-Scripts tools
- CIS Benchmark implementation

### Vulnerability Management
- Automated vulnerability scanning
- Patch management workflows
- Risk scoring and prioritization
- Remediation tracking and verification

### Penetration Testing
- Network reconnaissance and enumeration
- Active Directory attacks and defense
- Web application testing with DVWA
- Privilege escalation techniques

## Frameworks and Standards Applied

- NIST SP 800-53 Rev 5
- NIST Risk Management Framework (RMF)
- DISA STIGs
- MITRE ATT&CK
- CIS Benchmarks
- OWASP Top 10

## Related Repositories

- [Security-Scripts](https://github.com/WilliamMace/Security-Scripts) - PowerShell and Python automation tools for security tasks
- [GRC-Portfolio](https://github.com/WilliamMace/GRC-Portfolio) - Governance, Risk, and Compliance documentation

## Requirements

- Hypervisor: VirtualBox, VMware Workstation, or Proxmox
- Minimum 32GB RAM recommended
- 500GB+ storage for VM images
- Host OS: Windows 10/11 or Linux

## Getting Started

1. Clone this repository
2. Follow the setup guides in `docs/setup-guides/`
3. Build the network infrastructure (pfSense, VLANs)
4. Deploy servers (Domain Controller, Ubuntu services)
5. Join endpoints to the domain
6. Deploy security tooling (SIEM, monitoring)
7. Apply hardening configurations and STIGs

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details.

## Author

**William Mace** - Cybersecurity Professional | GRC Specialist
