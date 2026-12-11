# Windows Server Active Directory Lab

A virtualized Windows domain environment built in VirtualBox to practice core system administration tasks: Active Directory, DNS, DHCP, and Group Policy. The lab is documented as runbooks.

## What I built

- A Windows Server 2022 domain controller (`DC01`) running Active Directory Domain Services, DNS, and DHCP
- A Windows 11 Enterprise client (`CLIENT01`) joined to the domain
- An OU structure (`Departments > Sales, IT, HR`)
- A DHCP scope that hands out addresses, DNS server, and domain name
- A Group Policy Object that restricts Control Panel access for domain users

## Lab environment

| Item | Value |

| Hypervisor | Oracle VirtualBox |

| Domain controller | DC01, Windows Server 2022, `192.168.10.10` (static) |

| Client | CLIENT01, Windows 11 Enterprise (90-day free-trial) |

| Domain | `lab.local` |

| Network | VirtualBox Host-Only, `192.168.10.0/24` |

| DHCP scope | `192.168.10.100-200` |

## Runbooks

| Runbook | What it covers |

| [Join a client to the domain](runbooks/join-to-domain.md) | Joining Windows 11 to `lab.local` and verifying it |

| [Create and link a GPO](runbooks/create-and-link-gpo.md) | Blocking Control Panel for an OU with Group Policy |

| [Create a DHCP scope](runbooks/create-dhcp-scope.md) | Configuring and activating a scope with DNS options |

## Skills demonstrated

Active Directory, Group Policy, DHCP, DNS, Windows Server administration, PowerShell, virtualization, technical documentation

## Lessons learned

**CLIENT01 couldn't get an IP address.** CLIENT01 kept showing a `169.254.x.x` address with mask `255.255.0.0` instead of one in my `192.168.10.x` range. I learned this is APIPA (Automatic Private IP Addressing), where Windows assigns itself an address when it can't reach a DHCP server. I discovered that this issue arose because I was using Windows 11 Home instead of Windows 11 Enterprise. After I fixed that and set CLIENT01 back to automatic addressing, I ran:

`ipconfig /release`
`ipconfig /renew`

CLIENT01 then received a lease in the `192.168.10.100-200` scope.

**Takeaway:** when an error message doesn't match the evidence, check the logs and work from the network up.

## Notes

This is a lab built for learning, using evaluation software. All passwords and accounts are test values.
