# Chapter 04 — Microsoft Entra Hybrid Join

## 1. Project Overview

This chapter documents the implementation of Microsoft Entra Hybrid Join within the RPE Enterprise Hybrid Lab, integrating on-premises Active Directory Domain Services with Microsoft Entra ID.

The objective was to establish a trusted hybrid device identity while maintaining traditional Active Directory domain membership and preparing Windows endpoints for Microsoft Intune management.

## 2. Environment

| Component | Configuration |
|---|---|
| Active Directory domain | lab.local |
| Primary domain controller | DC01 |
| Secondary domain controller | DC02 |
| Synchronization server | SYNC01 |
| Pilot workstation | WS01 |
| Synchronization platform | Microsoft Entra Connect Sync |
| Workstation OS | Windows 11 |
| Server OS | Windows Server 2022 (SYNC01) |
| Authentication method | Password Hash Synchronization |
| Virtualization platform | Oracle VirtualBox |

## 3. Architecture

```mermaid
flowchart TD
    A[Active Directory Domain Services] --> B[Microsoft Entra Connect - SYNC01]
    B --> C[Microsoft Entra ID]
    A --> D[WS01 - Windows 11]
    D -->|Device Registration| C
    C --> E[Future Intune Management]
```

## 4. Prerequisite Validation

Before configuring Hybrid Join, the following prerequisites were validated:

- Operational Active Directory infrastructure.
- Domain-joined synchronization server.
- Healthy Microsoft Entra Connect Sync service.
- Successful user and security group synchronization.
- Windows 11 domain-joined workstation.
- Organizational Unit synchronization scope.
- Connectivity to Microsoft Entra services.

The initial workstation registration state was captured using:

```powershell
dsregcmd /status
```

Initial results:

| Attribute | Status |
|---|---|
| AzureAdJoined | NO |
| DomainJoined | YES |
| EnterpriseJoined | NO |

This confirmed that WS01 was initially joined only to on-premises Active Directory.

## 5. Service Connection Point Configuration

Microsoft Entra Connect was used to configure the Service Connection Point (SCP) within the Active Directory forest.

Configuration steps:

1. Launch Microsoft Entra Connect on SYNC01.
2. Select Configure device options.
3. Authenticate to Microsoft Entra ID.
4. Select Configure Hybrid Microsoft Entra ID Join.
5. Select Windows 10 or later domain-joined devices.
6. Select the lab.local forest.
7. Select Microsoft Entra ID as the authentication service.
8. Provide authorized Enterprise Administrator credentials.
9. Complete the configuration.

The SCP enables domain-joined Windows devices to discover the Microsoft Entra tenant associated with the Active Directory forest.

Device writeback was not enabled because it was not required for this implementation.

## 6. Troubleshooting and Incident Resolution

### Incident 01 — Device Registration Discovery Failure

The initial device registration attempt failed during the discovery phase.

| Diagnostic | Result |
|---|---|
| AD Connectivity Test | PASS |
| AD Configuration Test | FAIL |
| Client Error Code | 0x801c001d |
| AD Configuration Error | 0x80070002 |
| Error Phase | Discovery |

### Resolution

Configured the Service Connection Point through Microsoft Entra Connect.

Subsequent diagnostic testing confirmed that Active Directory configuration, device registration service discovery and connectivity were successful.

### Incident 02 — Missing Device Object

Following successful SCP configuration, WS01 encountered another registration failure.

| Diagnostic | Result |
|---|---|
| AD Connectivity | PASS |
| AD Configuration | PASS |
| DRS Discovery | PASS |
| DRS Connectivity | PASS |
| Client Error | 0x801c03f3 |
| Server Error | error_missing_device |
| HTTP Status | 400 |
| Registration Type | fallback_sync |

The workstation had discovered Microsoft Entra ID successfully, but its corresponding device object was not yet available in the cloud directory.

### Resolution

Verified the device synchronization scope and initiated a manual delta synchronization cycle from SYNC01.

```powershell
Import-Module ADSync
Start-ADSyncSyncCycle -PolicyType Delta
```

Result:

```text
Success
```

The WS01 device object subsequently appeared in Microsoft Entra ID.

## 7. Device Registration

After confirming synchronization, the automatic device registration task was manually triggered on WS01.

```powershell
Start-ScheduledTask `
    -TaskPath "\Microsoft\Windows\Workplace Join\" `
    -TaskName "Automatic-Device-Join"
```

The registration status was then verified:

```powershell
dsregcmd /status
```

## 8. Hybrid Join Validation

The following command was used to isolate the relevant device registration attributes:

```powershell
dsregcmd /status | Select-String "AzureAdJoined|DomainJoined|DeviceAuthStatus|TpmProtected"
```

Final results:

| Validation | Result |
|---|---|
| AzureAdJoined | YES |
| DomainJoined | YES |
| EnterpriseJoined | NO |
| DeviceAuthStatus | SUCCESS |
| TpmProtected | YES |
| Device certificate | Present |
| Key Provider | Microsoft Platform Crypto Provider |
| Device Name | WS01.lab.local |

![Successful Hybrid Join](../evidence/04-hybrid-join/14-ws01-hybrid-join-success.webp)

![Device Authentication Success](../evidence/04-hybrid-join/15-ws01-device-authentication-success.webp)

WS01 successfully maintained its on-premises domain membership while establishing a trusted device identity in Microsoft Entra ID.

## 9. Microsoft Entra Portal Verification

The device registration was independently verified through the Microsoft Entra admin center.

| Property | Result |
|---|---|
| Device Name | WS01 |
| Enabled | Yes |
| Operating System | Windows |
| Join Type | Microsoft Entra hybrid joined |

![Microsoft Entra Hybrid Join Verification](../evidence/04-hybrid-join/16-ws01-entra-hybrid-join-verified.webp)

## 10. Security Considerations

- TPM-backed device key protection.
- Certificate-based device authentication.
- Controlled Active Directory OU synchronization.
- Separate cloud and on-premises administrative identities.
- Minimum required configuration for hybrid device registration.
- Redaction of tenant identifiers and sensitive account information from portfolio evidence.

Hybrid Join establishes device identity but does not independently enforce endpoint compliance, Conditional Access policies or Intune management.

## 11. Technical Skills Demonstrated

- Microsoft Entra ID administration.
- Hybrid identity engineering.
- Active Directory Domain Services.
- Microsoft Entra Connect Sync.
- Service Connection Point configuration.
- Organizational Unit filtering.
- Windows device registration.
- PowerShell administration.
- Identity synchronization troubleshooting.
- TPM-backed device identity verification.
- Certificate-based authentication.
- Technical evidence collection and documentation.

## 12. Supporting Evidence

The complete implementation and troubleshooting evidence is available in the following directory:

[Chapter 04 — Evidence](../evidence/04-hybrid-join/)

## 13. Project Outcome

Microsoft Entra Hybrid Join was successfully implemented and validated on the WS01 Windows 11 pilot workstation.

The environment is now prepared for Microsoft Intune enrollment, centralized endpoint management, device compliance and subsequent security hardening.

**Status: Completed**

## 14. Next Phase

Chapter 05 — Microsoft Intune Enrollment and Endpoint Management.
