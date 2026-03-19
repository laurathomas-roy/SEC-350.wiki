<img width="781" height="628" alt="image" src="https://github.com/user-attachments/assets/05b6f959-4ab1-4f20-a6d9-c403e211109c" />


|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Assessment 
In this assessment, we 

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* Make sure to link firewalls to the appropriate From and To zones
* Check every VMs network settings to ensure they are on the appropriate network segments: LAN, WAN, DMZ, etc.
* Use logs and TCPDump on FW devices to debug network/fw issues

# My Systems
For this assessment, we said goodbye to rw01, fw01, and web01. We introduced nginx, traveler, edge01, and dhcp!

- Traveler will take RW's WAN IP address
- Edge01 will take FW01's WAN IP address and have same configured interfaces as in fw01
- Nginx will take WEB01's IP address
- New server! DHCP to assign addresses within the LAN (choose my own IP within the segment!)
- WKS01 obtains a leased IP from DHCP

# assessment time!
## network assignments
### edge01- network configuration
I added three network interfaces: one for WAN, LAN, and DMZ. On the WAN interface, the upstream gateway and DNS were assigned to the class gateway: 10.0.17.2.

### edge01 routing requirements
I set my hostname to edge01-laura:

Next, I configured gateway, dns, and all three IP addresses:

After this, I set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface (don't forget to include the MGMT source network!):

Forward DNS requests from DMZ and LAN interfaces and their networks. (don't forget to also accept MGMT traffic!):

On edge01 add RIP, advertising the DMZ Network (you may need to restart fw-mgmt for this relationship to work)

### nginx
**Network Segment: SEC350-DMZ**

First, I set my hostname to nginx-laura:





**This concludes the work for the lab!**

# Troubleshooting
* 