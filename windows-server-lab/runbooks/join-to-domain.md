# Join a Windows 11 Client to the Domain

**Purpose:** Add a Windows 11 workstation to the `lab.local` domain so users can sign in with domain accounts and receive Group Policy.

**Environment:** DC01 (Windows Server 2022, `192.168.10.10`), CLIENT01 (Windows 11 Enterprise), VirtualBox Host-Only network

## Prerequisites

- CLIENT01 runs Windows 11 Pro or Enterprise. Home edition cannot join a domain.
- CLIENT01 has a DHCP lease in the range `192.168.10.100-200`, and its DNS server is `192.168.10.10`.
- You have domain credentials that are allowed to join computers (in this case, `LAB\Administrator`).
- PowerShell on CLIENT01 is opened with **Run as administrator**.

## Procedure

1. On CLIENT01, confirm the network settings by running:
   `ipconfig /all`
   Check for an address in `192.168.10.100-200`, `DHCP Server: 192.168.10.10`, and `DNS Servers: 192.168.10.10`.

   ![ipconfig /all on CLIENT01 showing the DHCP lease and DNS server](../images/join-01-ipconfig-client.png)

2. Join the domain and enter the administrator's password when prompted. The computer restarts because of `-Restart`:
   `Add-Computer -DomainName lab.local -Credential LAB\Administrator -Restart`

   ![Add-Computer command in an elevated PowerShell window](../images/join-02-add-computer.png)

3. At the sign-in screen, choose **Other user** and sign in as `LAB\testuser`.

   ![Sign-in screen showing the LAB domain](../images/join-03-signin-lab-domain.png)
   
4. On DC01, open **Active Directory Users and Computers**. Find `CLIENT01` in the **Computers** container and drag it into the `Computers` OU so GPOs linked there apply.

## Verification

- On CLIENT01, `whoami` returns `lab\testuser`.
- On CLIENT01, `(Get-CimInstance -ClassName Win32_ComputerSystem).Domain` returns `lab.local`.

   ![whoami and domain check output on CLIENT01](../images/join-04-whoami-domain.png)