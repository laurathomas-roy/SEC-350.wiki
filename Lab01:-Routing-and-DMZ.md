# Network Diagram

![arch](https://github.com/user-attachments/assets/5bbf30fa-bb07-4558-a6ba-5385dceeeebf)

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.110/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.11/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we were tasked with establishing a host on the WAN (rw01), configuring a firewall, and adding two hosts to our DMZ network.

## Configurations

### RW01
- road warrior linux laptop, sits outside org's network
- add sudo user
- config IP (IP, mask, gateway, etc.)
- config IP route to direct certain traffic to org's DMZ

### FW01
- vyos router/firewall, connects SEC-350 (ISP), DMZ, and LAN network
- add/set adapters in proxmox
- config hostname
- config IP address config per 3 interfaces
- set default routing rules
- set DNS forwarding/rules
- set NAT rules

### WEB01
- org's Rocky web server in DMZ
- add user, set pw, add to wheel
- set hostname
- set IPconfig (static), gateway, DNS
- set firewall rules
- config as web server
- config as rsyslog client

### LOG01
- org's Rocky log server (in DMZ for now)
- add user, set pw, add to wheel
- set hostname
- set IPconfig (static), gateway, DNS
- set firewall rules
- config as rsyslog server

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* WAN IP addresses are different for each student
* italicized IP addresses are the same for all students

# Important Commands

# Lab Procedure
## Configuring rw01
Firstly, I want to ensure that rw01 is on the correct network (WAN) in the hardware devices. Then, I can launch the VM and configure the following: sudo user, hostname, and static IP.

`passwd` : change champuser pw <br>
`sudo adduser laura` <br>
`sudo usermod -aG sudo laura` <br>
`su laura` <br>
`sudo hostnamectl set-hostname rw01-laura`


This concludes the work for the lab!

# Important Notes
- 
