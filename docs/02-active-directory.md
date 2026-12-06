# Chapter 02 — Active Directory Architecture and Administration

**Author:** Md Noor Islam Amil  
**Project:** RPE Enterprise Hybrid Lab  
**Implementation Status:** Completed — Initial AD infrastructure

---

## 1. Executive Summary

This chapter documents the deployment, configuration and administration of Active Directory Domain Services (AD DS) for the simulated RPE enterprise environment.

The implementation establishes centralised identity management, departmental organisational units, security groups, domain authentication and directory replication across two Windows Server 2022 domain controllers.

## 2. Active Directory Architecture

| Configuration | Value |
|---|---|
| Forest Name | lab.local |
| Domain Name | lab.local |
| NetBIOS Name | LAB |
| Primary Domain Controller | DC01 |
| Additional Domain Controller | DC02 |
| DNS Service | Active Directory-integrated DNS |
| Directory Management | ADUC and PowerShell |

DC01 establishes the initial Active Directory forest.
DC02 maintains a replicated copy of the directory database, supporting directory service availability and redundancy.

## 3. Domain Controller Infrastructure

| Server | IP Address | Operating System | Role |
|---|---|---|---|
| DC01 | 192.168.56.10 | Windows Server 2022 | AD DS and DNS |
| DC02 | 192.168.56.11 | Windows Server 2022 | AD DS and DNS |

The two domain controllers operate within the same Active Directory domain.

Both are writable domain controllers capable of processing authentication and directory changes, subject to their configuration and operational availability.

## 4. Organisational Unit Design

Organisational Units (OUs) provide a logical administrative structure for directory objects.

They support delegated administration, Group Policy targeting and separation of users, workstations, servers and service accounts.

```mermaid
flowchart TD
    A["lab.local"] --> B["Domain Controllers"]
    A --> C["RPE Organization"]
    B --> D["DC01"]
    B --> E["DC02"]

    C --> F["Users"]
    C --> G["Workstations"]
    C --> H["Servers"]
    C --> I["Groups"]
    C --> J["Accounts"]

    F --> K["IT"]
    F --> L["HR"]
    F --> M["Finance"]
    F --> N["Operations"]

    G --> O["Desktops"]
    G --> P["Laptops"]
    G --> Q["Pilot Devices"]
```

The original automation created a basic Lab OU structure.

This structure was subsequently redesigned to represent the RPE organisation and its departmental requirements.

Domain controllers remain within the dedicated Domain Controllers OU.

## 5. User Identity Management

Eight fictional employee accounts were provisioned across the simulated organisation.

The departmental structure supports the following administrative functions:

| Department | Business Function |
|---|---|
| Information Technology | Infrastructure and technical operations |
| Human Resources | Employee lifecycle management |
| Finance | Financial administration |
| Operations | General business operations |

User accounts are separated from computer objects to support identity-specific administration and policy targeting.

## 6. Security Group Architecture

Global security groups were created to represent departmental membership.

| Security Group | Purpose |
|---|---|
| GG_IT | Information Technology membership |
| GG_HR | Human Resources membership |
| GG_Finance | Finance membership |
| GG_Operations | Operations membership |
| GG_All_Employees | Organisation-wide employee membership |

All eight employee accounts were assigned to the organisation-wide employee group.

The security groups provide a foundation for access control, application assignments and identity-based policy targeting.

## 7. DNS Configuration

Active Directory depends on DNS for domain controller discovery and authentication.

The lab uses dedicated internal DNS services on DC01 and DC02.

The network configuration distinguishes between:

- Host-only interfaces for internal domain communication.
- NAT interfaces for external connectivity.

The historical network preparation script prevents unwanted NAT interface addresses from being registered in Active Directory DNS.

See the original sanitised source:

[Network Preparation Script](../infrastructure/historical/scripts/prep-network.ps1.txt)

[Post-Deployment DNS Configuration](../infrastructure/historical/scripts/post-dc.ps1.txt)

## 8. PowerShell Administration and Validation

The following read-only administrative commands demonstrate how directory configuration and operational health can be verified.

### 8.1 Verify Domain Information

```powershell
Get-ADDomain
```

Displays Active Directory domain information, including the DNS root, NetBIOS name and domain configuration.

### 8.2 Verify Forest Information

```powershell
Get-ADForest
```

Displays forest configuration, domains and forest-level directory information.

### 8.3 Verify Domain Controllers

```powershell
Get-ADDomainController -Filter *
```

Lists domain controllers and their associated configuration.

### 8.4 Verify Organisational Units

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName
```

Displays the organisational hierarchy and distinguished names of OUs.

### 8.5 Verify Domain Replication

```powershell
repadmin /replsummary
```

Provides a summary of replication health between domain controllers.

### 8.6 Verify Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

Confirms whether a computer belongs to the Active Directory domain.

## 9. Directory Replication

Active Directory replication ensures directory changes made on one domain controller are propagated to other domain controllers.

The implemented environment was validated using replication diagnostics.

The recorded replication summary reported zero replication failures.

This provides evidence that the two domain controllers were successfully synchronising directory objects at the time of testing.

## 10. Troubleshooting and Remediation

| Issue | Investigation | Outcome |
|---|---|---|
| Directory discovery | DNS configuration and connectivity checks | Internal domain communication established |
| LDAP authentication error | Account and authentication details reviewed | Authentication issue resolved |
| Domain membership | Domain membership and DNS validation | SYNC01 domain membership confirmed |
| Directory replication | Replication diagnostics | Zero failures reported |
| Initial OU limitations | Review of organisational design | RPE departmental hierarchy implemented |

## 11. Security Considerations

The following security improvements are identified for subsequent implementation:

- Least-privilege administrative access.
- Separation of privileged and standard user accounts.
- Delegated administration.
- Windows LAPS.
- Active Directory Recycle Bin.
- Group Policy security baselines.
- Administrative activity auditing.
- Secure credential management.
- Active Directory backup and recovery.

The historical provisioning scripts contain initial lab-specific administrative practices that require further security review before production use.

## 12. Implementation Results

| Validation Item | Result |
|---|---|
| Active Directory forest | Established |
| Domain controllers | Two deployed |
| Departmental OUs | Created |
| Employee identities | Eight created |
| Global security groups | Five created |
| Directory replication | Verified |
| Replication failures | Zero reported |
| Hybrid identity readiness | Established |

## 13. Enterprise Relevance

This implementation demonstrates foundational capabilities relevant to enterprise infrastructure engineering, identity management and endpoint security.

The directory architecture provides the foundation for subsequent Microsoft Entra ID integration, Microsoft Intune enrollment, Group Policy configuration and Essential Eight security hardening.

## 14. Supporting Source Files

- [Primary Domain Controller Deployment](../infrastructure/historical/scripts/promote-dc01.ps1.txt)
- [Additional Domain Controller Deployment](../infrastructure/historical/scripts/promote-dc02.ps1.txt)
- [Initial Active Directory Provisioning](../infrastructure/historical/scripts/seed-ad.ps1.txt)
- [Domain Membership Configuration](../infrastructure/historical/scripts/join-domain.ps1.txt)


## 15. Technical Incident Case Study

During infrastructure validation, two DNS-related incidents were investigated and successfully remediated:

- Active Directory replication information retrieval error 8341.
- Incorrect workstation NAT DNS registration.

[View the detailed incident report](troubleshooting/01-ad-replication-and-dns-remediation.md)



---

[Previous Chapter — Infrastructure Design](01-infrastructure-design.md)
