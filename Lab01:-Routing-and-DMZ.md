# Network Diagram

<img width="589" height="406" alt="image" src="https://github.com/user-attachments/assets/1268ed05-bad6-4b25-b989-ba1a3b11713a" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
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
* vyOS: fully functional but console based network appliance, router/firewall functionality

# Lab Procedure
## Configuring rw01
Firstly, I want to ensure that rw01 is on the correct network (WAN) in the hardware devices. Then, I can launch the VM and configure the following: sudo user, hostname, and static IP.

`passwd` : change champuser pw <br>
`sudo adduser laura` <br>
`sudo usermod -aG sudo laura` <br>
`su laura` <br>
`sudo hostnamectl set-hostname rw01-laura`

To change the static IP, I navigated to Edit Connections... in the top right corner and configured the IPv4 settings based upon my network and IP address assignment. For me, my WAN IP is 10.0.17.33/24 with a gateway/DNS of 10.0.17.2.

> I could also use nmtui for this step!

Below shows connectivity to the internet via rw01!

<img width="699" height="361" alt="image" src="https://github.com/user-attachments/assets/3d9ba3b3-ee11-44cb-a9f6-5c09d2633d9d" />

## Configuring fw01

Next, we are going to join fw01’s three network interfaces to the appropriate networks, providing routing and NAT service to clients on the networks.

On fw01, I first adjusted the net adapter settings to this **(eth0 WAN, eth1 DMZ, eth2 LAN!)**:

<img width="486" height="47" alt="image" src="https://github.com/user-attachments/assets/53a3b3b5-abae-4da6-a173-f3660173b7bf" />

Turning on the VM, I start by setting the hostname (ignore the current hostname, accidentally set it wrong the first time lol):

<img width="1129" height="391" alt="image" src="https://github.com/user-attachments/assets/ca1ab0f1-e166-4708-b12c-374bc4cfa419" />

Exiting allows me to see my newly configured hostname! Logging back in, I can begin configuring:

### Interface Assignment

> check if any interfaces are configured w/ DHCP! if there are, I need to run the delete cmd to delete the DHCP config! None of mine are, so I can skip this.

(If needed):
`configure`
`delete interfaces ethernet eth0 address dhcp`
`commit`
`save`

I now set descriptions for each interface using the following commands for each:

<img width="1634" height="331" alt="image" src="https://github.com/user-attachments/assets/1b7b30e8-10a6-45ca-8194-3df36489b755" />

> eth0 = WAN, eth1 = DMZ, eth2 = LAN

<img width="1918" height="457" alt="image" src="https://github.com/user-attachments/assets/f853be15-3b6e-4a2e-b763-704c1e66840e" />

Lastly, I configure the DMZ, WAN, and LAN interfaces to the IP addresses from the spreadsheet using this command:

`set interfaces ethernet ethX address IPADDRESS/MASK`

<img width="1915" height="581" alt="image" src="https://github.com/user-attachments/assets/db8e1ae2-9bb1-4d11-b19f-f928c47707a7" />

### Gateway and DNS
The last step on fw01 for now is to set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2 because the WAN interface needs to be informed on how to get out to the internet.

<img width="1737" height="543" alt="image" src="https://github.com/user-attachments/assets/d58a017e-575c-453d-b731-db01b4425800" />

Now, I can ping google!

<img width="1919" height="377" alt="image" src="https://github.com/user-attachments/assets/387fea09-8d94-438e-806d-e17ebc31cb31" />

## Configuring web01
web01 is a Rocky Web Server that will be placed on the DMZ address with **an IP of 172.16.50.3/29**. I want to make sure the network adapter is set to the DMZ network.

Now to set the hostname and IP address with **nmtui**:

<img width="620" height="330" alt="image" src="https://github.com/user-attachments/assets/bbaa2fca-66f3-40a4-bfad-2ad9ac8d3849" />

<img width="437" height="351" alt="image" src="https://github.com/user-attachments/assets/d232dd1a-d9de-4b39-81af-9fe573e82faf" />

For new sudo user:

`useradd laura`
`passwd laura`
`usermod -aG wheel laura`

At the moment, I can ping fw01, but I cannot ping google.com or 8.8.8.8. This is because fw01 is not configured to translate IP addresses from the DMZ yet, nor is it configured to forward DNS from the DMZ Subnet. 

## Configuring fw01 for NAT and DNS forwarding
> these took me forever to get right while typing in, i kept mistyping!

`set nat source rule 10 description "NAT FROM DMZ to WAN"`<br>
`set nat source rule 10 outbound-interface name eth0`<br>
`set nat source rule 10 source address 172.16.50.0/29`<br>
`set nat source rule 10 translation address masquerade`<br>

<img width="963" height="504" alt="image" src="https://github.com/user-attachments/assets/3c8b1dcc-b651-40fd-a357-c6c47a40a75f" />

Now, I can ping by IP address on web01! However, I am still unable to complete a DNS lookup for google.com.

<img width="643" height="269" alt="image" src="https://github.com/user-attachments/assets/f1be3278-fe2a-44b8-9174-618005236e3f" />

### Configure fw01 for DNS forwarding
To resolve DNS, I need to tell fw01 to forward the DNS requests from the DMZ interface:

`set service dns forwarding listen-address 172.16.50.2`<br>
`set service dns forwarding allow-from 172.16.50.0/29`<br>
`set service dns forwarding system`

With this, I am now able to resolve DNS!

<img width="853" height="132" alt="image" src="https://github.com/user-attachments/assets/4f4356e4-cf03-4f39-8f22-9beae50db97a" />

## Configuring log01
> for now, the log server is going to reside on the DMZ network. this will later be placed into a segmented area of our network.

First, make sure log01 is on the DMZ network. Next, configure the IP and hostname, as well as sudo user, similarly as was done with web01.

<img width="620" height="321" alt="image" src="https://github.com/user-attachments/assets/dee179c7-b590-4cfe-a528-2ff1d9580e4a" />

> made new user (wheel), passwd, set hostname

<img width="1091" height="476" alt="image" src="https://github.com/user-attachments/assets/4bf9d8b0-185d-4dcf-8233-c26b82ef5885" />

### Configuring httpd on web01
`sudo dnf install httpd`<br>
`sudo systemctl start/enable/status httpd`

### Configuring firewall on web01

<img width="678" height="195" alt="image" src="https://github.com/user-attachments/assets/3ccd6296-fd32-4988-89c1-da7eccdcb28b" />

## Testing httpd on web01 from rw01
We need to create a static route on rw01, as we need to tell rw01's default gateway (10.0.17.2) that any address in my DMZ it needs to route via my firewall's WAN interface (10.0.17.133).

<img width="857" height="699" alt="image" src="https://github.com/user-attachments/assets/89182202-fd29-4fd9-a2e0-23c6345ce78e" />

After this, I can navigate to http://172.16.50.3 (the IP address of my web server). I am able to see the default apache page!

<img width="1319" height="629" alt="image" src="https://github.com/user-attachments/assets/a26350e8-cad3-4400-a5c0-0654a4641417" />

## Configuring rsyslog services on log01
I need to figure out how to permanently allow UDP and TCP 514 for syslog traffic permanently, as log01 will receive syslog traffic from fw01 and web01.

> rsyslog was already installed and running on log01. i checked using systemctl status rsyslog.

<img width="779" height="91" alt="image" src="https://github.com/user-attachments/assets/3a794002-0ead-4044-ac8a-18d1695ce6a6" />

<img width="561" height="372" alt="image" src="https://github.com/user-attachments/assets/9c18e1ef-f479-4fd0-a504-65d2d9e0708e" />

To actually retrieve syslog messages over 514/tcp+udp, the /etc/rsyslog.conf file needs to be modified.

> i uncommented these lines and restarted rsyslog!

<img width="559" height="180" alt="image" src="https://github.com/user-attachments/assets/006ff212-f0f2-40fc-9870-a60fa75d411a" />
 
I used the `ss` command to check that it was properly listening to these ports:

<img width="1073" height="112" alt="image" src="https://github.com/user-attachments/assets/d8767366-c817-4ba2-ac3d-66a2577ad6db" />

## Configuring rsyslog client on web01
On web01, I created a file (**/etc/rsyslog.d/sec350.conf**) with the following info:

`user.notice @172.16.50.5`

> this signifies the syslog facility(user), the syslog priority(notice), UDP(@), and the remote syslog server(IP)!

Lastly, restart rsyslog.

## Test rsyslog from web01 to log01
On log01, tail -f the /var/log/messages file. Then, on web01, use the local logger util to send a syslog message.

web01: `logger -t test TESTFROMWEB01TOLOG01`<br>
log01: output!

<img width="1722" height="313" alt="image" src="https://github.com/user-attachments/assets/1a95ce46-af3d-4873-a77a-b62a22f4f4ad" />

## rw01->SSH->web01->SSH->log01
Below is a layered SSH session with rw01, web01, and log01!

<img width="704" height="335" alt="image" src="https://github.com/user-attachments/assets/6ffef5c2-7bf1-4020-b5f0-485b5aafc016" />

This concludes the work for the lab!

# Important Notes
- I did not restart my rw01 after re-configuring the IP address and it kept the old one, making my fw01 unable to ping google.com. After changing this, I was able to ping! (I actually just think this was due to the fact I wasn't waiting long enough for the configuration to actually take place, had same problem when DNS forwarding)
- I had a pretty hard time keeping track of where IP addresses were assigned, as well as their network. To combat this, I made a chart at the top of my lab (will paste in each lab) to have an easier time tracking my IP addresses!
