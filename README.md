# RPE Enterprise Hybrid Identity, Endpoint Management & Cybersecurity Infrastructure

**Project Engineer:** Md Noor Islam Amil  
**Project Type:** Independent Enterprise Infrastructure Engineering Lab  
**Status:** In Development  
**Location:** Sydney, Australia  

---

## 1. Executive Summary

This project demonstrates the design, deployment, administration and security hardening of an enterprise-style Microsoft hybrid infrastructure environment.

The environment simulates a fictional organisation, RPE, operating an on-premises Active Directory infrastructure integrated with Microsoft Entra ID, with planned expansion into Microsoft Intune and Microsoft Configuration Manager.

The project focuses on infrastructure automation, identity lifecycle management, endpoint security, operational resilience and alignment with the Australian Signals Directorate (ASD) Essential Eight cybersecurity framework.

All implementations are supported by technical documentation, configuration examples, PowerShell scripts, troubleshooting records and validation evidence as they are completed.

## 2. Project Objectives

- Design and deploy a multi-domain-controller Active Directory environment.
- Establish a structured organisational hierarchy and identity management model.
- Automate infrastructure provisioning using Vagrant and PowerShell.
- Integrate on-premises Active Directory with Microsoft Entra ID.
- Implement hybrid device identity and centralised endpoint management.
- Evaluate Group Policy and Intune configuration management.
- Implement application control, security policies and patch management.
- Assess security controls against the ASD Essential Eight.
- Document implementation decisions, operational issues and remediation outcomes.

## 3. Infrastructure Architecture

```mermaid
flowchart TD
    HOST["Windows 11 Pro Host"] --> VB["VirtualBox and Vagrant"]

    subgraph AD["On-Premises Infrastructure"]
        DC1["DC01 - AD DS and DNS"]
        DC2["DC02 - AD DS and DNS"]
        SYNC["SYNC01 - Entra Connect Sync"]
        WS["WS01 - Windows 11 Endpoint"]

        DC1 <--> DC2
        DC1 --> SYNC
        DC1 --> WS
    end

    VB --> AD
    SYNC --> ENTRA["Microsoft Entra ID"]
    WS -->|Hybrid Joined| ENTRA
    ENTRA -. Planned Integration .-> INTUNE["Microsoft Intune"]
    INTUNE -. Planned Management .-> WS
```

Solid connections represent implemented infrastructure. Dashed connections represent planned integration.

## 4. Infrastructure Inventory

| Hostname | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller and DNS |
| DC02 | Windows Server 2022 | Additional Domain Controller and DNS |
| SYNC01 | Windows Server 2022 | Microsoft Entra Connect Sync |
| WS01 | Windows 11 | Enterprise Endpoint |

### Host Environment

| Component | Specification |
|---|---|
| Host Operating System | Windows 11 Pro |
| Memory | 64 GB RAM |
| Virtualisation | Oracle VirtualBox |
| Provisioning | HashiCorp Vagrant |
| Automation | PowerShell |
| Active Directory Domain | lab.local |
| NetBIOS Domain | LAB |

## 5. Technology Stack

### Infrastructure and Virtualisation

- Windows Server 2022
- Windows 11
- Oracle VirtualBox
- HashiCorp Vagrant
- Active Directory Domain Services
- Domain Name System

### Identity and Access Management

- Microsoft Entra ID
- Microsoft Entra Connect Sync
- Password Hash Synchronisation
- Active Directory Security Groups
- Group Policy
- Microsoft Entra Hybrid Join
- Conditional Access (planned)

### Endpoint Management and Security (Planned)

- Microsoft Intune
- Microsoft Configuration Manager (SCCM/MECM)
- Windows Defender Application Control (WDAC)
- Microsoft Defender
- BitLocker
- Windows Update Management
- Endpoint Compliance Policies

### Automation

- Microsoft PowerShell
- Ruby-based Vagrant configuration
- Automated server provisioning
- Automated Active Directory object creation
- Domain membership configuration
- Infrastructure validation

## 6. Implementation Roadmap

| Phase | Implementation | Status |
|---|---|---|
| 01 | Virtual infrastructure provisioning | Completed |
| 02 | Active Directory and DNS deployment | Completed |
| 03 | Domain controller replication | Completed |
| 04 | Organisational units, users and groups | Completed |
| 05 | Microsoft Entra Connect Sync | Completed |
| 06 | Microsoft Entra Hybrid Join | Completed |
| 07 | Microsoft Intune enrollment | Planned |
| 08 | Group Policy and Intune management | Planned |
| 09 | SCCM/MECM integration | Planned |
| 10 | Essential Eight security hardening | Planned |
| 11 | Security assessment and validation | Planned |

## 7. Verified Technical Achievements

- Deployed two Active Directory domain controllers within a virtualised environment.
- Established and validated Active Directory replication with zero reported replication failures.
- Designed departmental organisational units for IT, HR, Finance and Operations.
- Provisioned eight simulated employees and five global security groups.
- Deployed a dedicated, domain-joined Microsoft Entra Connect Sync server.
- Configured Password Hash Synchronisation and organisational unit filtering.
- Verified successful synchronisation of on-premises users and security groups into Microsoft Entra ID.
- Validated the automatic synchronisation scheduler.
- Successfully implemented Microsoft Entra Hybrid Join on WS01.
- Diagnosed and resolved device discovery and directory synchronization failures.
- Validated TPM-backed device identity and successful device authentication.
- Independently verified hybrid device registration through the Microsoft Entra admin center.

## 8. Automation and Infrastructure as Code

Infrastructure provisioning and configuration utilise Vagrant and PowerShell scripts.

| File | Purpose |
|---|---|
| Vagrantfile | Virtual machine infrastructure definition |
| prep-network.ps1 | Network configuration |
| post-dc.ps1 | Post-deployment domain controller configuration |
| promote-dc01.ps1 | Primary domain controller deployment |
| promote-dc02.ps1 | Additional domain controller deployment |
| seed-ad.ps1 | Organisational units, users and groups |
| join-domain.ps1 | Domain membership configuration |

Sanitised versions of these scripts will be published with implementation instructions, parameter explanations and security considerations.

## 9. Troubleshooting and Engineering Challenges

The project documents technical issues encountered during implementation, including:

- Vagrant configuration syntax errors.
- Automated domain join failures.
- Microsoft Entra Connect authentication and tenant configuration errors.
- Infrastructure connectivity and replication validation.

Each documented issue includes observed symptoms, diagnostic findings, remediation actions and verification results.

## 10. Essential Eight Security Alignment

The security hardening phase will evaluate the following mitigation strategies:

| Mitigation Strategy | Status |
|---|---|
| Application Control | Planned |
| Patch Applications | Planned |
| Configure Microsoft Office Macro Settings | Planned |
| User Application Hardening | Planned |
| Restrict Administrative Privileges | Planned |
| Patch Operating Systems | Planned |
| Multi-Factor Authentication | Planned |
| Regular Backups | Planned |

The project will assess individual controls and document evidence rather than claim an unverified maturity level.

## 11. Technical Documentation

The repository will progressively include:

- Architecture and infrastructure design
- Active Directory implementation
- Hybrid identity configuration
- Endpoint management implementation
- PowerShell automation scripts
- Troubleshooting and root cause analysis
- Security hardening and control mapping
- Testing and validation evidence
- Sanitised implementation screenshots

## Technical Documentation and Case Studies

| Document | Description |
|---|---|
| [Chapter 01 — Infrastructure Design](docs/01-infrastructure-design.md) | Virtual infrastructure and automated provisioning |
| [Chapter 02 — Active Directory](docs/02-active-directory.md) | Directory architecture, users, groups and replication |
| [Chapter 03 — Hybrid Identity](docs/03-entra-connect-hybrid-identity.md) | Microsoft Entra Connect Sync |
| [Chapter 04 — Microsoft Entra Hybrid Join](docs/04-hybrid-join.md) | SCP configuration, hybrid device registration, troubleshooting and authentication validation |
| [Incident Case Study — DNS and Replication](docs/troubleshooting/01-ad-replication-and-dns-remediation.md) | Root cause investigation, remediation and verified recovery |
| [Implementation Evidence](evidence/) | Screenshots and operational validation |




## 12. Security and Disclaimer

This project is an independent technical lab representing a fictional organisation. It does not contain production infrastructure, customer information or employer-owned data.

Credentials, authentication tokens and sensitive tenant information are excluded from published repository content.

---

**Author:** Md Noor Islam Amil
