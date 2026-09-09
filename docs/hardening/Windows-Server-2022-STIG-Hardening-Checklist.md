# Hardening Checklist: Windows Server 2022 (DC01)

**Status:** Documented checklist — ready to apply once DC01 is deployed. Update the status table in the main [README](../../README.md) once verified against a live system.

Aligned to DISA Windows Server 2022 STIG and NIST SP 800-53 Rev 5 control families. Use alongside the STIG Compliance Checker in [Security-Scripts](https://github.com/WilliamMace/Security-Scripts/tree/main/powershell/stig-compliance).

## Account and Access Control (AC)
- [ ] Disable the built-in Administrator and Guest accounts; use named, role-based accounts instead.
- [ ] Enforce a minimum password length of 14 characters and account lockout after 3 failed attempts.
- [ ] Restrict Remote Desktop access to an explicit security group; disable RDP for standard user accounts.
- [ ] Enable and enforce MFA for all domain administrator accounts (ties to POAM-style tracking in [GRC-Portfolio](https://github.com/WilliamMace/GRC-Portfolio)).

## Audit and Accountability (AU)
- [ ] Enable Advanced Audit Policy logging for account logon, account management, and object access events.
- [ ] Configure Windows Event Forwarding (or the SIEM agent) to ship Security event logs to SIEM01.
- [ ] Set Security log maximum size to at least 1GB with overwrite-as-needed disabled until forwarded.

## Configuration Management (CM)
- [ ] Disable unused server roles and features (only install what DC01 requires: AD DS, DNS, GPO management).
- [ ] Apply the latest cumulative Windows Update baseline before joining any client to the domain.
- [ ] Document the baseline configuration and any deviations from the STIG in this repo's `configs/servers/active-directory/` folder.

## Identification and Authentication (IA)
- [ ] Enforce Kerberos-only authentication; disable NTLMv1 and LM hash storage.
- [ ] Configure smart card or certificate-based authentication for administrative accounts if hardware is available.

## System and Communications Protection (SC)
- [ ] Enable Windows Firewall with domain-profile rules restricting inbound traffic to required AD/DNS ports only.
- [ ] Disable SMBv1; enforce SMB signing.
- [ ] Enable LDAP signing and channel binding on the domain controller.

## System and Information Integrity (SI)
- [ ] Deploy endpoint protection (Windows Defender or equivalent) with real-time protection enabled.
- [ ] Schedule regular vulnerability scans against DC01 and route results through the NIST 800-53 Report Generator in Security-Scripts.

## Verification

- Run the STIG Compliance Checker PowerShell script from Security-Scripts against DC01 and attach the output report under `evidence/reports/`.
- Take screenshots of key GPO settings (password policy, audit policy, firewall profile) for `evidence/screenshots/`.
