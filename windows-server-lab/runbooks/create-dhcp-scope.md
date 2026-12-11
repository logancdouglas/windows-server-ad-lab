# Create and Activate a DHCP Scope

**Purpose:** Configure a DHCP scope on DC01 so clients on the lab network automatically receive an IP address, DNS server, and domain name.

**Environment:** DC01 (Windows Server 2022, static IP 192.168.10.10), VirtualBox Host-Only Network 192.168.10.0/24

## Prerequites

- The DHCP Server role is installed on DC01.
- The post-install step is finished.
- The DHCP server is authorized in Active Directory
- VirtualBox's own DHCP server is disabled on the Host-Only Network, or it can answer clients before DC01 does.
- DC01 has a static IP outside the scope range.

## Procedure

1. On DC01, open **Server Manager > Tools > DHCP.**
2. Expand the server, right-click IPv4, and choose **New Scope.**
3. Name the scope LabScope and click Next.
4. Set the address range:
`Start IP: 192.168.10.100`
`End IP: 192.168.10.200`
`Length: 24 (mask 255.255.255.0)`

![New Scope wizard showing the IP address range](../images/dhcp-01-scope-ip-range.png)

5. Skip exclusions (the range already avoids 192.168.10.10) and keep the default lease duration.
6. Choose Yes, I want to configure these options now.
7. Router (default gateway): leave blank. The isolated lab network has no router.
8. Set the domain and DNS options:
`Parent domain: lab.local`
DNS server: `192.168.10.10` (click Add)
9. Skip WINS.
10. Choose Yes, I want to activate this scope now and finish the wizard.

## Verification

1. In the DHCP console, the scope shows no red arrow (it's active), and Scope Options lists 006 DNS Servers `192.168.10.10` and 015 DNS Domain Name lab.local.
2. On a client, run:
`ipconfig /release`
`ipconfig /renew`
`ipconfig /all`
Confirm an address in `192.168.10.100-200,` `DHCP Server: 192.168.10.10,` and `DNS 192.168.10.10.` 

![ipconfig /all on CLIENT01 showing the DHCP lease](../images/dhcp-02-ipconfig-client.png)

3. In the DHCP console, the client appears under Address Leases.