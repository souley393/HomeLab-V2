# HomeLab-V2 — Building My Cybersecurity Lab

I'm rebuilding my home lab to get more comfortable working with Windows networks, security logs, and the kind of investigations a SOC analyst handles. Studying for Security+ gave me a foundation, but I wanted to test things myself instead of just reading about them.

I built a Windows domain in VMware and connected a Windows endpoint to Wazuh. My first monitoring test followed one HTTPS connection from a Sysmon event to a Wazuh alert. I’m documenting the checks and troubleshooting behind each result.

## Current progress

**Phase 1 — VMware networking and Windows Server preparation:** I configured DC01 on the VMnet1 host-only network, gave it a static address, checked its network settings in PowerShell, and saved a snapshot before installing Active Directory. I captured five screenshots of the setup and validation steps. They're linked in the Phase 1 notes.

Read my [Phase 1 notes](docs/01-networking-and-dc01.md).

**Phase 2 — Active Directory:** I created the `lab.local` domain and verified core services. SYSVOL and NETLOGON tests passed, though `dcdiag /q` still reports a DFSREvent warning within its historical event window. I also created and verified six top-level Organizational Units for IT, employees, workstations, member servers, security groups, and service accounts. I then tested delegated password resets and investigated the resulting Security Event ID 4724.

[Domain Controller notes](docs/02-active-directory-domain-controller.md) · [OU structure and verification](docs/03-active-directory-ou-structure.md) · [RBAC and Event 4724 case study](case-studies/ad-rbac-delegated-password-reset.md) · [DFSR warning case study](case-studies/dfsr-initialization-warning.md)

### Phase 3 — Windows client and Group Policy

I joined WinClient-LAB to the domain and verified domain sign-in. When the client failed a ping test, I checked its network profile and scoped a Windows Firewall rule to the domain controller. The ping succeeded after the change. I also configured password, account lockout and audit policies.

### Phase 4.1A — From a network connection to a Wazuh alert

I installed Wazuh on Ubuntu Server, enrolled one Windows endpoint and confirmed that its logs reached the dashboard.

1. I made a test HTTPS connection from the Windows client to the dashboard.
2. I located Sysmon Event ID 3 and checked the source, destination and TCP port 443.
3. I verified that my custom Wazuh rule matched the connection and generated a validation alert.

This test verified the path from endpoint logging to alert generation. Detecting suspicious activity will require separate tests.

## Lab layout

| Virtual machine | Role |
| --- | --- |
| DC01, Windows Server 2022 | Active Directory Domain Services, DNS and Group Policy |
| WinClient-LAB | Domain-joined Windows endpoint running Sysmon and the Wazuh agent |
| Ubuntu Server | Wazuh manager, indexer and dashboard |
| Kali Linux | Controlled security exercises |

The VMs communicate over a host-only VMware network. I use NAT for downloads and updates.

## What's next

- Recheck the historical DFSR warning and record the result.
- Add domain controller logs to Wazuh and validate collection.
- Test failed logons, account lockouts and service installations. Document expected events, observed alerts and detection gaps.

## Portfolio

[My cybersecurity portfolio](https://souley393.github.io) · [Phase 1 build notes](docs/01-networking-and-dc01.md)

> **Lab safety:** All testing stays on systems I own and control. No real credentials, hashes, private keys, or enrollment secrets will be committed to this repository.
