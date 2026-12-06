# Chapter 01 — Infrastructure design and provisioning

**Author:** Md Noor Islam Amil  
**Project:** RPE Enterprise Hybrid Lab  
**Scope:** Independent lab, not production infrastructure.

## Objective and design

The lab models a fictional organisation with centralised identity, replicated directory services and a dedicated cloud synchronisation member server. The design separates domain controller, synchronisation and endpoint responsibilities so each can be investigated independently. VirtualBox provides isolation and Vagrant describes the VM configuration declaratively.

| Machine | Role | Lab IP | Memory | vCPU |
|---|---|---|---:|---:|
| DC01 | AD DS and DNS | 192.168.56.10 | 4 GB | 2 |
| DC02 | Additional AD DS and DNS | 192.168.56.11 | 4 GB | 2 |
| SYNC01 | Entra Connect Sync | 192.168.56.12 | 8 GB | 4 |
| WS01 | Windows 11 endpoint | 192.168.56.20 | 6 GB | 2 |

The servers use Windows Server 2022. The original Vagrant configuration allocates 22 GB of guest RAM in total. Actual resource availability depends on the host, operating system overhead and other workloads.

## Network architecture

```mermaid
flowchart TD
  H[VirtualBox host] --> L[Host-only lab network]
  L --> D1[DC01]
  L --> D2[DC02]
  L --> S[SYNC01]
  L --> W[WS01]
  D1 <--> D2
  S --> C[Microsoft Entra ID]
```

Each virtual machine has a NAT interface for outbound connectivity and a host-only interface for lab communication. NAT interfaces can have identical guest-side addresses in separate NAT environments; those addresses must not be published as domain controller DNS records. The host-only IPs are therefore used for directory communication and DNS registration. The lab uses the fictional local namespace `lab.local`; the cloud side uses the tenant's default cloud suffix.

## Provisioning design and source record

The [historical Vagrant configuration](../infrastructure/historical/Vagrantfile.txt) defines guest boxes, hostnames, network addresses, resources, WinRM communication and the ordered PowerShell provisioning steps. `vagrant-reload` was used to handle required reboots. Linked clones reduce local disk consumption but depend on their parent image. The source came from the actual lab archive; it is not a verified clean rebuild package.

| Script (historical text) | Responsibility | Key design consideration |
|---|---|---|
| [prep-network](../infrastructure/historical/scripts/prep-network.ps1.txt) | Identify the host-only interface and configure DNS registration | Avoid NAT addresses appearing in AD DNS |
| [promote-dc01](../infrastructure/historical/scripts/promote-dc01.ps1.txt) | Install directory services and establish the forest | First domain controller must be available before dependent hosts |
| [post-dc](../infrastructure/historical/scripts/post-dc.ps1.txt) | Validate AD availability and adjust DNS interface and forwarder settings | DNS correctness is essential for directory discovery and replication |
| [seed-ad](../infrastructure/historical/scripts/seed-ad.ps1.txt) | Build the original sample OU and group structure | This predates the later RPE departmental redesign |
| [promote-dc02](../infrastructure/historical/scripts/promote-dc02.ps1.txt) | Establish an additional DC in the existing domain | Directory discovery and authenticated access are prerequisites |
| [join-domain](../infrastructure/historical/scripts/join-domain.ps1.txt) | Establish domain membership on member machines | Domain DNS must resolve before joining |

The scripts use error handling and readiness loops to account for delayed service startup. Role checks and object existence checks reduce repeated provisioning failures. These measures are not a substitute for full idempotence testing.

## Implementation sequence and validation

The original implementation established DC01, then DC02, followed by member machines. Domain replication was verified through the replication summary; the recorded checkpoint reported zero failures. SYNC01 domain membership was checked before configuring Entra Connect. The later RPE AD structure was created separately from the original seed script.

The following diagnostic checks are suitable for an authorised Windows lab administrator:

| Check | Purpose |
|---|---|
| `Get-ADDomain` | Confirm domain metadata |
| `Get-ADDomainController -Filter *` | Inventory directory controllers |
| `repadmin /replsummary` | Check replication health |
| `Get-CimInstance Win32_ComputerSystem` | Inspect machine domain membership |
| `Get-DnsClientServerAddress` | Inspect configured DNS servers |

## Troubleshooting

The archived Vagrantfile contains an apparent misplaced block terminator around the WS01/SYNC01 definitions. A Vagrant syntax error was encountered during the lab and corrected during implementation, but the supplied archive is not evidence that the final correction was persisted. Do not present the archived file as an executable baseline. Automated domain join also failed during SYNC01 setup; subsequent authorised domain membership was verified.

## Security review and limitations

- The original source included hardcoded lab credentials, shared initial passwords and permanent privileged group membership. Credentials have been omitted from the published record; the original values should be rotated if still in use.
- Original automation must not be treated as production-ready: use separate secrets and least-privilege administration, avoid password arguments visible in process logs, and review third-party guest images before use.
- DNS interface changes, firewall changes and redirection commands in the historical scripts are lab-specific. Production changes require change control and testing.
- The supplied `.vagrant` state and original installation guide are excluded from the release.
- No VM rebuild or execution of the archived scripts was performed during documentation preparation.

## Next phase

Document the completed RPE directory structure, hybrid identity synchronisation and validation evidence separately; then track device registration, Intune and Essential Eight controls as they are verified.
