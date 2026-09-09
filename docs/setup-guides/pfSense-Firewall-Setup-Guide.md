# Setup Guide: pfSense Firewall (Gateway)

**Status:** Documented procedure — ready to execute. VM build not yet performed; update the status table in the main [README](../../README.md) to "Complete" once deployed and verified.

## Objective

Deploy pfSense as the lab's gateway/firewall, sitting between the host's WAN connection and the internal 10.0.0.0/24 lab network, providing routing, NAT, and segmentation for all other lab VMs.

## Prerequisites

- Hypervisor with at least 2 virtual NICs available for the pfSense VM (WAN + LAN)
- pfSense CE installer ISO (latest stable release from netgate.com)
- 1 vCPU / 1GB RAM / 8GB disk minimum for the VM

## Steps

1. **Create the VM.** Allocate 2 virtual NICs: NIC1 bridged to the host's WAN/internet-facing network, NIC2 attached to an internal-only virtual switch (this becomes the LAN side).
2. **Install pfSense** from the ISO, accepting default partitioning. During setup, assign NIC1 as WAN and NIC2 as LAN.
3. **Configure LAN interface** with a static IP in the lab range, e.g. `10.0.0.1/24`, and enable the DHCP server scope `10.0.0.100–10.0.0.200` for lab clients (or disable it if SRV01 will handle DHCP instead — see the Ubuntu Server setup guide).
4. **Access the web GUI** from a LAN-connected client at `https://10.0.0.1`, complete the setup wizard (hostname, DNS, time zone, admin password).
5. **Create VLANs** for network segmentation, e.g. VLAN 10 (Servers), VLAN 20 (Endpoints), VLAN 30 (SecOps/Kali), VLAN 40 (Vulnerable targets — isolated, no route to the internet by default).
6. **Write firewall rules** enforcing least privilege between VLANs: allow endpoints to reach servers on required ports only; block the vulnerable-targets VLAN from initiating outbound connections to anything but the SecOps VLAN.
7. **Enable logging** on the firewall rules that matter for detection practice (e.g., blocked inbound attempts, VLAN 40 traffic) and forward logs to the SIEM VM once it's deployed.
8. **Export the configuration** (Diagnostics > Backup & Restore) and store the sanitized XML under `configs/network/pfsense/` in this repo for version history.

## Verification

- Confirm each VLAN can reach only its permitted destinations by testing from a client in each segment.
- Confirm firewall logs are populated and visible in the pfSense dashboard.
- Take a screenshot of the interface assignments and firewall rule set for `evidence/screenshots/`.

## References

- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
