# Technical Incident Report — Active Directory Replication and DNS Remediation

**Author:** Md Noor Islam Amil  
**Project:** RPE Enterprise Hybrid Lab  
**Incident Date:** 6 December 2026  
**Incident Status:** Resolved and validated  
**Affected Systems:** DC01, DC02 and WS01

---

## 1. Executive Summary

During routine Active Directory infrastructure validation, an operational error was identified while retrieving replication information from the secondary domain controller.

Although individual replication checks reported successful results, further investigation identified incorrect DNS registration associated with the VirtualBox NAT network.

A separate but related DNS configuration issue was also identified on the Windows 11 workstation.

Both issues were investigated, remediated and validated through PowerShell commands, DNS Manager and Active Directory diagnostic utilities.

## 2. Incident Classification

| Incident | Description | Status |
|---|---|---|
| INC-001 | Active Directory replication information retrieval error 8341 | Resolved |
| INC-002 | Incorrect workstation NAT DNS registration | Resolved |

## 3. Affected Infrastructure

| System | Role | LAB Address |
|---|---|---|
| DC01 | Primary Domain Controller | 192.168.56.10 |
| DC02 | Additional Domain Controller | 192.168.56.11 |
| WS01 | Windows 11 Domain Workstation | 192.168.56.20 |

Each virtual machine uses separate network adapters for internal lab communication and external connectivity.

---

## 4. INC-001 — Active Directory Replication Error 8341

### 4.1 Initial Incident

The issue was identified on DC01 while executing:

```powershell
repadmin /replsummary
```

The command returned:

```text
8341 - DC02.lab.local
```

Although the available replication statistics showed zero failures, replication information could not be retrieved from DC02.

Therefore, the initial output was not considered sufficient evidence of complete directory health.

### 4.2 Business Impact Assessment

Incorrect domain controller DNS resolution can potentially affect:

- Active Directory authentication.
- Domain controller discovery.
- Directory replication.
- Group Policy processing.
- Administrative tools and remote management.
- Hybrid identity infrastructure.

No confirmed data loss or widespread authentication outage occurred within the lab.

### 4.3 Initial Replication Investigation

The following command was executed locally on DC02:

```powershell
repadmin /showrepl
```

All five directory partitions reported successful inbound replication.

A subsequent replication summary executed from DC02 returned zero failures for both domain controllers.

This established that the issue was associated with the retrieval of replication information from DC01 rather than a confirmed directory replication failure.

### 4.4 Domain Controller Diagnostics

The following diagnostic command was executed:

```powershell
dcdiag /test:Connectivity /test:Replications /test:Advertising /v
```

Both domain controllers passed the requested diagnostic tests.

| Diagnostic | Result |
|---|---|
| LDAP connectivity | Passed |
| RPC connectivity | Passed |
| Domain controller advertising | Passed |
| Global Catalog advertising | Passed |
| Replication | Passed |

These results reduced the likelihood of a general Active Directory service failure.

### 4.5 Administrative Context Investigation

The replication summary was repeated using an administrative account.

Error 8341 remained present.

This demonstrated that switching administrative accounts alone did not resolve the issue.

## 5. DNS Root Cause Investigation

### 5.1 DNS Resolution

The following command was executed from DC01:

```powershell
Resolve-DnsName DC02.lab.local
```

The DNS response contained the following IPv4 addresses:

| Address | Assessment |
|---|---|
| 192.168.56.11 | Correct LAB address |
| 10.0.2.15 | Unwanted NAT address |

An additional IPv6 record was also returned.

The unwanted NAT address was inconsistent with the intended Active Directory network architecture.

### 5.2 Network Adapter Investigation

On DC02:

```powershell
Get-NetAdapter
```

DNS client registration was inspected using:

```powershell
Get-DnsClient |
    Select-Object InterfaceAlias, RegisterThisConnectionsAddress
```

| Interface | DNS Registration |
|---|---|
| LAB | True |
| NAT | False |

The NAT adapter was already configured not to register its address through the DNS client.

Further investigation was therefore required.

### 5.3 DNS Server Resource Records

The DNS zone was inspected using:

```powershell
Get-DnsServerResourceRecord `
    -ZoneName "lab.local" `
    -Name "DC02" `
    -RRType A |
    Select-Object HostName, Timestamp,
        @{Name="IPAddress";Expression={$_.RecordData.IPv4Address}}
```

The results confirmed that both IPv4 addresses existed directly within the DNS zone.

This ruled out a stale client cache as the sole explanation.

### 5.4 DNS Server Listening Interfaces

DNS Manager was opened using:

```powershell
dnsmgmt.msc
```

Inspection of the DC02 DNS Server properties revealed that the server was configured to listen on all available IP addresses.

This included the VirtualBox NAT interface.

### 5.5 Root Cause Assessment

The investigation identified a multi-homed domain controller with an unwanted NAT address published in Active Directory DNS.

The evidence indicates that incorrect DNS resolution contributed to the replication information retrieval error.

Successful validation following DNS remediation supports this assessment.

The exact process responsible for initially publishing the unwanted record was not independently established.

## 6. INC-001 Remediation

The DC02 DNS Server listening configuration was changed from all available interfaces to the dedicated LAB IPv4 address.

| Interface Address | Before | After |
|---|---|---|
| 192.168.56.11 | Enabled | Enabled |
| 10.0.2.15 | Enabled | Excluded |
| Additional IPv6 addresses | Enabled | Excluded from DNS listening |

This configuration is specific to the IPv4-based lab environment. IPv6 was not disabled at the operating system level.

The DNS zone's name server configuration was subsequently inspected.

Both DC01 and DC02 retained their correct internal LAB addresses.

Following the DNS configuration change, the unwanted DC02 DNS record was no longer visible in the zone.

## 7. INC-001 Post-Remediation Validation

### 7.1 Clear DNS Client Cache

On DC01:

```powershell
Clear-DnsClientCache
```

### 7.2 Validate Correct DNS Resolution

```powershell
Resolve-DnsName DC02.lab.local
```

The DNS response returned only:

```text
192.168.56.11
```

![Correct DC02 DNS resolution](../../evidence/02-active-directory/troubleshooting/07-dns-resolution-after-remediation.png)

**Figure 1:** Successful DC02 DNS resolution following remediation.

### 7.3 Validate Replication Summary

```powershell
repadmin /replsummary
```

![Successful replication summary](../../evidence/02-active-directory/troubleshooting/08-replication-validation-after.png)

**Figure 2:** Both domain controllers reporting zero replication failures without error 8341.

### 7.4 Validate Directory Partitions

```powershell
repadmin /showrepl
```

| Directory Partition | Result |
|---|---|
| Domain | Successful |
| Configuration | Successful |
| Schema | Successful |
| DomainDnsZones | Successful |
| ForestDnsZones | Successful |

![Final replication validation](../../evidence/02-active-directory/troubleshooting/09-final-replication-validation.webp)

**Figure 3:** Successful inbound replication from DC02 to DC01 across all five directory partitions.

---

## 8. INC-002 — Incorrect Workstation DNS Registration

### 8.1 Incident Identification

During inspection of the Active Directory DNS zone, WS01 was discovered with two IPv4 DNS records:

| Address | Purpose |
|---|---|
| 192.168.56.20 | LAB network |
| 10.0.2.15 | VirtualBox NAT network |

The workstation's NAT address should not be published in the internal Active Directory DNS zone.

### 8.2 Investigation

On WS01:

```powershell
Get-DnsClient |
    Select-Object InterfaceAlias, RegisterThisConnectionsAddress
```

The results established that both the LAB and NAT network adapters were configured for DNS registration.

Unlike DC02, the incorrect workstation configuration was directly identified at the DNS client level.

### 8.3 Remediation

DNS registration was disabled for the NAT adapter:

```powershell
Set-DnsClient `
    -InterfaceAlias "NAT" `
    -RegisterThisConnectionsAddress $false
```

The LAB adapter remained enabled for DNS registration.

![WS01 DNS registration remediation](../../evidence/02-active-directory/troubleshooting/10-ws01-dns-registration-before-and-after.webp)

**Figure 4:** Workstation network adapter registration before and after remediation.

### 8.4 DNS Re-registration

On WS01:

```powershell
ipconfig /registerdns
```

This initiated DNS resource record registration.

### 8.5 DNS Resolution Validation

On DC01:

```powershell
Clear-DnsClientCache

Resolve-DnsName WS01.lab.local
```

The DNS response returned the correct LAB address:

```text
192.168.56.20
```

### 8.6 Domain Trust Validation

On WS01:

```powershell
Test-ComputerSecureChannel -Verbose
```

Expected and verified result:

```text
True
```

![Workstation secure channel validation](../../evidence/02-active-directory/troubleshooting/12-ws01-secure-channel-validation.webp)

**Figure 5:** Successful validation of the workstation's secure channel with the Active Directory domain.

---

## 9. Final Incident Results

| Validation | Final Result |
|---|---|
| Replication error 8341 | No longer reported |
| DC01 replication failures | 0/5 |
| DC02 replication failures | 0/5 |
| Directory partitions replicated | 5/5 |
| DC02 DNS resolution | Correct |
| WS01 DNS resolution | Correct |
| WS01 secure channel | Healthy |
| Incident status | Resolved |

## 10. Preventive Recommendations

- Review DNS registration settings during virtual machine provisioning.
- Validate DNS Server listening interfaces on multi-homed domain controllers.
- Include DNS and replication validation in infrastructure deployment checks.
- Review provisioning scripts to prevent recurrence.
- Monitor directory health and DNS registration after infrastructure changes.
- Maintain separate administrative and standard user accounts.
- Record configuration changes and verify their operational impact.

## 11. Lessons Learned

Successful replication statistics do not necessarily establish that all directory administration and information retrieval operations are functioning correctly.

The investigation demonstrated the importance of distinguishing between replication failures and replication reporting failures.

It also highlighted the different DNS registration mechanisms applicable to domain controllers and Windows workstations.

A structured troubleshooting methodology allowed the issue to be investigated without unnecessarily rebuilding domain controllers or modifying unrelated Active Directory services.

## 12. References

- [Microsoft — Avoid registering unwanted NICs in DNS](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/unwanted-nic-registered-dns-mulithomed-dc)
- [Microsoft — Diagnose Active Directory replication failures](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/diagnose-replication-failures)

## 13. Supporting Documentation

- [Active Directory Architecture](../02-active-directory.md)
- [Infrastructure Design](../01-infrastructure-design.md)
- [Troubleshooting Evidence](../../evidence/02-active-directory/troubleshooting/)

---

**Incident owner:** Md Noor Islam Amil  
**Resolution:** Completed and technically validated.
