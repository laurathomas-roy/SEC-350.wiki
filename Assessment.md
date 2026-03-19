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

First, I set my hostname to nginx-laura and created a named sudo user:

Then, I configured the networking:

Lastly, I installed and enabled nginx...

Deleted the default welcome page and created an index page with my hostname as its content...

Voila!

### traveler
**Network Segment: SEC350-WAN**

First I configured networking with MY IP address:

Then, I changed the hostname to traveler-laura:

Next, I created a named administrative user:

And I lastly ensured the default gateway and DNS point to 10.0.17.2 (this is a WAN system!):


### edge01 port forwarding
On edge01, I configured port forwarding such that port 80 to edge01's WAN interface is translated/forwarded to nginx.


### nginx wazuh agent
First, I deleted the web01 agent from wazuh manager:

Next, I installed a Wazuh Agent on nginx:

I am able to test the working agent by creating a failed login attempt via SSH:

### edge01 zones and firewalls
I created WAN, DMZ, and LAN zones that default drops and logs, and are assigned to the proper interfaces:

I then created the below firewalls and linked them the appropriate zones (making sure the default action is drop and that logging is enabled!):

Lastly, I ensured everything works with the following tests:

- ssh from traveler to jump

- http from traveler to nginx

- ping from nginx to champlain.edu

- wks01 browse to a website

- show a wazuh log event from nginx and jump

- browse from mgmt01 to nginx

- ssh from mgmt01 to nginx and jump

### DMZ to WAN drop
nginx is not allowed to surf the internet. From nginx, I attempted to curl `https://champlain.edu`:

It fails due to firewall restrictions:

nginx -> https -> champlain.edu

### dhcp
I installed a DHCP server on the LAN segment, choosing an IP address of IWNIUCHMWCIMHRIQMHRBQVIBJHCHJHWQBRIQWBIUCDNMIWD. It includes:

- an IP range of 172.16.150.100-172.16.150.150
- a router of 172.16.150.2
- a dns server of 172.16.150.2

Running ipconfig /release + /renew + /all, I am able to see my new DHCP server information:


### traveler -> jump passwordless ssh








**This concludes the work for the lab!**

# Troubleshooting
* 