# Chapter 03 — Microsoft Entra Connect Sync and Hybrid Identity Integration

**Author:** Md Noor Islam Amil  
**Project:** RPE Enterprise Hybrid Lab  
**Implementation Status:** Completed — Identity synchronisation

---

## 1. Executive Summary

This chapter documents the integration of on-premises Active Directory Domain Services with Microsoft Entra ID using Microsoft Entra Connect Sync.

The implementation establishes a centralised hybrid identity environment where on-premises employee identities and security groups are synchronised with Microsoft's cloud identity platform.

## 2. Project Objectives

- Establish a dedicated identity synchronisation server.
- Integrate on-premises Active Directory with Microsoft Entra ID.
- Configure Password Hash Synchronisation.
- Implement organisational unit filtering.
- Validate synchronisation of users and security groups.
- Investigate and resolve authentication and installation failures.
- Establish the foundation for hybrid device identity and endpoint management.

## 3. Hybrid Identity Architecture

```mermaid
flowchart TD
    DC1["DC01 - Active Directory"]
    DC2["DC02 - Active Directory"]
    SYNC["SYNC01 - Entra Connect Sync"]
    CLOUD["Microsoft Entra ID"]
    APPS["Cloud Applications"]
    INTUNE["Microsoft Intune"]

    DC1 <--> DC2
    DC1 --> SYNC
    DC2 --> SYNC
    SYNC -->|Identity Synchronisation| CLOUD
    CLOUD --> APPS
    CLOUD -. Planned Integration .-> INTUNE
```

Active Directory remains the authoritative directory for synchronised on-premises identities.

Microsoft Entra Connect Sync synchronises supported directory objects and authentication-related information into Microsoft Entra ID.

## 4. Synchronisation Server Infrastructure

| Configuration | Value |
|---|---|
| Hostname | SYNC01 |
| Operating System | Windows Server 2022 |
| IP Address | 192.168.56.12 |
| Memory | 8 GB |
| Virtual CPUs | 4 |
| Domain | lab.local |
| Server Role | Microsoft Entra Connect Sync |
| Domain Membership | Verified |

### Design Justification

A dedicated member server was selected to separate identity synchronisation services from the domain controllers.

This provides clearer operational boundaries, independent troubleshooting capabilities and a foundation for controlled service administration.

## 5. SYNC01 Provisioning

The synchronisation server was provisioned through Vagrant and VirtualBox.

The process included:

1. Creating the Windows Server virtual machine.
2. Assigning a dedicated hostname and lab IP address.
3. Configuring domain DNS servers.
4. Establishing Active Directory domain membership.
5. Preparing the server for Microsoft Entra Connect installation.

The original provisioning configuration is available in:

[Historical Vagrant Configuration](../infrastructure/historical/Vagrantfile.txt)

[Network Preparation Script](../infrastructure/historical/scripts/prep-network.ps1.txt)

[Domain Membership Script](../infrastructure/historical/scripts/join-domain.ps1.txt)

## 6. Microsoft Entra ID Tenant

A Microsoft Entra ID tenant was established to provide cloud identity management for the fictional RPE organisation.

The implementation uses the tenant's default Microsoft-provided domain suffix.

The on-premises Active Directory namespace remains lab.local.

Sensitive tenant identifiers, administrator usernames and authentication information are excluded from this documentation.

## 7. Microsoft Entra Connect Configuration

The custom installation method was selected to provide greater control over the synchronisation configuration.

| Configuration Option | Selected Configuration |
|---|---|
| Installation Method | Custom |
| Authentication Method | Password Hash Synchronisation |
| User Sign-In Attribute | userPrincipalName |
| Source Anchor | Automatically selected |
| Domain Filtering | Configured |
| OU Filtering | Configured |
| Password Writeback | Not configured |
| Staging Mode | Disabled |
| Synchronisation Scheduler | Enabled |

## 8. Password Hash Synchronisation

Password Hash Synchronisation (PHS) supports authentication to Microsoft Entra ID using the credentials associated with synchronised on-premises Active Directory accounts.

Microsoft Entra Connect derives and synchronises additional hash information from on-premises password hashes.

Plaintext passwords are not transferred to Microsoft Entra ID.

```mermaid
flowchart LR
    AD["On-Premises AD"]
    CONNECT["Entra Connect Sync"]
    ENTRA["Microsoft Entra ID"]

    AD -->|Password Hash Data| CONNECT
    CONNECT -->|Derived Hash| ENTRA
```

### Design Justification

Password Hash Synchronisation was selected to:

- Reduce authentication infrastructure complexity.
- Support cloud authentication.
- Avoid dependence on a dedicated federation infrastructure.
- Establish a suitable foundation for the hybrid identity lab.

## 9. Organisational Unit Filtering

Organisational unit filtering was configured to control the scope of directory objects synchronised into Microsoft Entra ID.

Selected organisational areas included:

| Organisational Area | Synchronisation Scope |
|---|---|
| Employee Users | Included |
| Workstations | Included |
| Security Groups | Included |
| Other directory objects | Subject to configured filtering |

This approach limits unnecessary directory object synchronisation and supports controlled expansion of the hybrid environment.

Including workstation OUs in the synchronisation scope does not independently establish Microsoft Entra Hybrid Join.

## 10. Authentication Failure and Troubleshooting

### Incident: Microsoft Entra Connect Installation Failure

**Observed error:** AADSTS700016

During the initial installation, Microsoft Entra Connect encountered an authentication error involving application identification and tenant context.

### Investigation

The installation failure was investigated by reviewing:

- Microsoft Entra Connect installation messages.
- Authentication logs.
- Directory and tenant context.
- Administrator account configuration.
- Application registration information.

The observed logs indicated that authentication requests were targeting a different directory from the intended application registration.

### Remediation

The installation was subsequently retried using a native cloud administrator account associated with the intended tenant.

Microsoft Entra Connect successfully completed its configuration following this change.

The available evidence supports a tenant-context authentication issue, although the precise underlying cause was not independently established.

### Validation

Following successful installation:

- Directory synchronisation was enabled.
- Employee accounts appeared in Microsoft Entra ID.
- Security groups appeared in Microsoft Entra ID.
- The synchronisation scheduler was verified.

## 11. PowerShell Administration and Validation

The following commands support operational verification of the hybrid identity environment.

### 11.1 Verify Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

This command verifies that SYNC01 belongs to the expected Active Directory domain.

### 11.2 Verify Synchronisation Service

```powershell
Get-Service ADSync
```

This command displays the status of the Microsoft Entra Connect synchronisation service.

### 11.3 Verify Synchronisation Scheduler

```powershell
Import-Module ADSync

Get-ADSyncScheduler
```

The scheduler output provides information about the configured synchronisation interval, scheduler state and staging mode.

### 11.4 Inspect Relevant Scheduler Properties

```powershell
Get-ADSyncScheduler |
    Select-Object SyncCycleEnabled,
                  StagingModeEnabled,
                  CurrentlyEffectiveSyncCycleInterval,
                  NextSyncCycleStartTimeInUTC
```

These properties provide operational visibility into synchronisation scheduling.

## 12. Synchronisation Scheduler

The recorded lab configuration was validated with the following results:

| Configuration | Verified Result |
|---|---|
| Synchronisation Enabled | Yes |
| Synchronisation Interval | 30 minutes |
| Staging Mode | Disabled |
| Active Synchronisation Server | SYNC01 |

Only one active synchronisation server was deployed in this environment.

A secondary staging server was not implemented.

## 13. Synchronised Directory Objects

### Employee Identities

Eight fictional employee identities were successfully synchronised from Active Directory into Microsoft Entra ID.

The Microsoft Entra administration portal displayed the identities as synchronised from on-premises Active Directory.

### Security Groups

The following five security groups were synchronised:

| Security Group |
|---|
| GG_IT |
| GG_HR |
| GG_Finance |
| GG_Operations |
| GG_All_Employees |

## 14. Implementation Validation

| Validation Item | Result |
|---|---|
| SYNC01 domain membership | Verified |
| Microsoft Entra Connect installation | Successful |
| Password Hash Synchronisation configuration | Enabled |
| Directory synchronisation | Successful |
| Employee identities synchronised | 8 |
| Security groups synchronised | 5 |
| Synchronisation scheduler | Enabled |
| Synchronisation interval | 30 minutes |
| Hybrid device join | Tracked separately |
| Intune enrollment | Tracked separately |

## 15. Security Considerations

The identity synchronisation server represents a sensitive component of the hybrid identity infrastructure.

Recommended security improvements include:

- Dedicated administrative identities.
- Least-privilege access.
- Restricted interactive access to SYNC01.
- Multi-factor authentication for applicable cloud administrators.
- Secure credential management.
- Synchronisation service monitoring.
- Microsoft Entra audit and sign-in log monitoring.
- Operating system security hardening.
- Backup and recovery planning.
- Recovery procedures for identity synchronisation failures.

## 16. Enterprise Relevance

This implementation demonstrates practical experience in:

- Hybrid identity infrastructure.
- Active Directory and Microsoft Entra ID integration.
- Identity synchronisation architecture.
- Authentication troubleshooting.
- Directory object filtering.
- PowerShell-based operational validation.
- Windows Server administration.

The environment provides the foundation for subsequent device identity management, Microsoft Intune enrollment, Conditional Access and endpoint security implementation.

## 17. Supporting Evidence

Sanitised implementation screenshots will document:

- SYNC01 provisioning and domain membership.
- Microsoft Entra Connect configuration.
- Authentication failure and troubleshooting.
- Successful installation.
- Synchronisation scheduler.
- Synchronised employee identities.
- Synchronised security groups.

Credentials, tenant identifiers and personal authentication information will be redacted before publication.

---

[Previous Chapter — Active Directory Architecture](02-active-directory.md)
