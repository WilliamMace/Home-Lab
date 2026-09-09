# Setup Guide: Kali Linux (SecOps/Testing VM)

**Status:** Documented procedure — ready to execute. VM build not yet performed; update the status table in the main [README](../../README.md) to "Complete" once deployed and verified.

## Objective

Deploy a Kali Linux VM on the SecOps VLAN to serve as the platform for penetration testing practice, vulnerability scanning, and running the scripts in [Security-Scripts](https://github.com/WilliamMace/Security-Scripts) against lab targets.

## Prerequisites

- Kali Linux VM image or ISO (kali.org)
- 2 vCPU / 4GB RAM / 40GB disk minimum
- Network access limited to the SecOps VLAN and the vulnerable-targets VLAN (per the pfSense firewall rules)

## Steps

1. **Deploy the VM** using the official Kali virtual machine image (faster than an ISO install) and attach its NIC to the SecOps VLAN.
2. **Update the system**: `sudo apt update && sudo apt full-upgrade -y`, then reboot.
3. **Verify core tooling** is present: `nmap`, `metasploit-framework`, `burpsuite`, `hydra`, `gobuster`, `bloodhound` (for AD attack path practice against DC01 once deployed).
4. **Configure static IP** on the SecOps VLAN, e.g. `10.0.30.10/24`, so firewall rules and logging can reference a fixed address.
5. **Clone this repository** onto the Kali VM (or a shared folder) so `Security-Scripts` and `Pentest-Portfolio` tooling/cheat sheets are available locally during practice sessions.
6. **Confirm firewall visibility**: run a basic `nmap -sV` scan against the vulnerable-targets VLAN and confirm it is both permitted by the pfSense rules and logged.
7. **Snapshot the VM** once configured as a clean baseline to revert to after destructive testing (e.g., Metasploit exploitation against VULN01).

## Suggested First Exercises

- Run the CVE Lookup Tool and NIST 800-53 Report Generator from Security-Scripts against a documented finding.
- Attempt initial enumeration against DVWA/Metasploitable once VULN01 is deployed, and write the results up using the template in [Pentest-Portfolio/lab-writeups](https://github.com/WilliamMace/Pentest-Portfolio/tree/main/lab-writeups).

## Verification

- Confirm Kali can reach VULN01 but not the Servers or Endpoints VLANs directly (per firewall segmentation).
- Take a screenshot of a successful `nmap` scan for `evidence/screenshots/`.

## References

- [Kali Linux Documentation](https://www.kali.org/docs/)
