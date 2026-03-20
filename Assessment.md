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
## edge01- network configuration
I added three network interfaces: one for WAN, LAN, and DMZ. On the WAN interface, the upstream gateway and DNS were assigned to the class gateway: 10.0.17.2. I configured gateway, dns, and all three IP addresses:

<img width="1635" height="379" alt="image" src="https://github.com/user-attachments/assets/9b6a2847-2be6-4759-9fcd-982d6551b173" />

## edge01 routing requirements
I set my hostname to edge01-laura: `set system host-name edge01-laura`

After this, I set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface (don't forget to include the MGMT source network!):

<img width="1030" height="463" alt="image" src="https://github.com/user-attachments/assets/c3c06826-e9c3-40ed-9174-d44102622dc6" />

<img width="1038" height="473" alt="image" src="https://github.com/user-attachments/assets/2e751a63-083d-4294-8d4a-5088d8235185" />

<img width="1036" height="464" alt="image" src="https://github.com/user-attachments/assets/acacd706-5165-4c96-9d4a-2027ed9ee25d" />

Forward DNS requests from DMZ and LAN interfaces and their networks. (don't forget to also accept MGMT traffic!):

<img width="1829" height="389" alt="image" src="https://github.com/user-attachments/assets/1c7a94a5-922c-42bb-8eaa-bf6947dcb525" />

On edge01 add RIP, advertising the DMZ Network (you may need to restart fw-mgmt for this relationship to work)

<img width="1487" height="126" alt="image" src="https://github.com/user-attachments/assets/d0b0b3aa-1bc3-4f24-9888-cab440109122" />

## nginx
**Network Segment: SEC350-DMZ**

First, I set my hostname to nginx-laura and created a named sudo user:

`sudo hostnamectl hostname nginx-laura`<br>
`sudo adduser laura`<br>
`sudo usermod -aG sudo laura`<br>
`sudo passwd champuser`

Then, I configured the networking:

<img width="351" height="290" alt="image" src="https://github.com/user-attachments/assets/d3973c85-3a8f-44a9-acfa-bb843da033f5" />

Lastly, I installed and enabled nginx...

`sudo apt-get install nginx`

<img width="1137" height="349" alt="image" src="https://github.com/user-attachments/assets/5c7af960-5a9f-4cea-ac9b-12bed0577e44" />

Deleted the default welcome page and created an index page with my hostname as its content...

`sudo vi index.html`

<img width="552" height="134" alt="image" src="https://github.com/user-attachments/assets/32fbf012-caa4-4a4a-b3f4-e4e69039e8fb" />

`sudo rm index.nginx-debian.html`

Voila!

<img width="767" height="222" alt="image" src="https://github.com/user-attachments/assets/47b555da-941b-4590-95ad-89ed2192a79b" />

## traveler
**Network Segment: SEC350-WAN**

First I configured networking with MY IP address:

<img width="556" height="520" alt="image" src="https://github.com/user-attachments/assets/3adc2bf5-18e2-4aca-9319-6385a27ddea4" />

Then, I changed the hostname to traveler-laura:

<img width="614" height="418" alt="image" src="https://github.com/user-attachments/assets/b6ef500c-f7f7-4a27-9e79-c24caf92fc35" />

Next, I created a named administrative user:

<img width="541" height="429" alt="image" src="https://github.com/user-attachments/assets/eca3d0ed-8cc2-4701-a650-b41ccb2d2db1" />

<img width="645" height="353" alt="image" src="https://github.com/user-attachments/assets/a8955bbe-973c-4f40-899b-6c8b32714b45" />

## edge01 port forwarding
On edge01, I configured port forwarding such that port 80 to edge01's WAN interface is translated/forwarded to nginx.

<img width="1916" height="470" alt="image" src="https://github.com/user-attachments/assets/39aeef01-742a-477a-908a-2dd07d5046c0" />

<img width="1073" height="733" alt="image" src="https://github.com/user-attachments/assets/723d9469-ac19-4f74-bca9-f2592a25df17" />

## nginx wazuh agent
First, I deleted the web01 agent from wazuh manager:

<img width="698" height="414" alt="image" src="https://github.com/user-attachments/assets/732ab787-db10-45e6-959f-2babc2714040" />

Next, I installed a Wazuh Agent on nginx:

<img width="564" height="245" alt="image" src="https://github.com/user-attachments/assets/14a1473f-e699-4779-be80-eda2788c0bba" />

I am able to test the working agent by creating a failed login attempt via SSH:

<img width="1627" height="873" alt="image" src="https://github.com/user-attachments/assets/a882ad63-7466-4009-95eb-62628c6a1f95" />

## edge01 zones and firewalls
I created WAN, DMZ, and LAN zones that default drops and logs, and are assigned to the proper interfaces:

...I'm not writing it here. Sorry. Check my code, I have my config saved there!

I then created the below firewalls and linked them the appropriate zones (making sure the default action is drop and that logging is enabled!):

See above:)

Lastly, I ensured everything works with the following tests:

- ssh from traveler to jump

<img width="762" height="678" alt="image" src="https://github.com/user-attachments/assets/51eba905-7c5b-48cd-858b-616d6f13946a" />

- http from traveler to nginx

<img width="448" height="170" alt="image" src="https://github.com/user-attachments/assets/ddd8ee68-f05c-4661-bf72-b8fe7cbdc172" />

- ping from nginx to champlain.edu

<img width="478" height="133" alt="image" src="https://github.com/user-attachments/assets/cc438e63-f9e7-4809-96f0-bb6bac3c66dd" />

> does not work after the firewall goes up, as expected!

- wks01 browse to a website

<img width="520" height="254" alt="image" src="https://github.com/user-attachments/assets/2e06c38e-07be-4249-afe0-b3c064ec314a" />

- show a wazuh log event from nginx and jump

<img width="765" height="445" alt="image" src="https://github.com/user-attachments/assets/e6136848-1a9e-4bd4-b7c8-f0b46dfb79ed" />

<img width="605" height="413" alt="image" src="https://github.com/user-attachments/assets/c50094e5-aa8a-4cb6-8ac3-0635e6354cca" />

- browse from mgmt01 to nginx

<img width="617" height="255" alt="image" src="https://github.com/user-attachments/assets/7fe8ef91-4809-430a-88c2-7ee9b80861e9" />

- ssh from mgmt01 to nginx and jump

<img width="725" height="313" alt="image" src="https://github.com/user-attachments/assets/9ff38db2-204a-464a-9389-e07a5736cc42" />

<img width="719" height="275" alt="image" src="https://github.com/user-attachments/assets/1b3e6251-6b5f-4c11-8231-5dea49252690" />

## DMZ to WAN drop
nginx is not allowed to surf the internet. From nginx, I attempted to curl `https://champlain.edu`:

<img width="745" height="333" alt="image" src="https://github.com/user-attachments/assets/98dc9759-75a4-4c87-bdef-8e365eb27523" />

It fails due to firewall restrictions:

`nginx -> https -> champlain.edu`

## dhcp

> i changed champuser password, added named sudo user, configured networking prior to implementing dhcp server!

<img width="635" height="295" alt="image" src="https://github.com/user-attachments/assets/57d50f0c-fe44-451b-a92c-4607732661bd" />

I installed a DHCP server on the LAN segment, choosing an IP address of 172.16.150.50 for dhcp-laura. It includes:

- an IP range of 172.16.150.100-172.16.150.150
- a router of 172.16.150.2
- a dns server of 172.16.150.2

    sudo apt install isc-dhcp-server
    sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig
    sudo vi /etc/dchp/dhcpd.conf


<img width="353" height="184" alt="image" src="https://github.com/user-attachments/assets/48f5f4fd-8242-448a-82e2-d3e8369f737c" />

    sudo vi /etc/default/isc-dhcp-server

<img width="169" height="48" alt="image" src="https://github.com/user-attachments/assets/daae029d-ed7f-4f6c-b572-3ede5216c81f" />

    sudo systemctl start/enable/status isc-dchp-server

<img width="817" height="191" alt="image" src="https://github.com/user-attachments/assets/41ed8ace-b8e0-4322-8bb5-5355c3b4c7a1" />

**ON WKS01:**

<img width="382" height="364" alt="image" src="https://github.com/user-attachments/assets/287ac345-76e9-4bb9-a0d2-4258d3d01064" />

Running ipconfig /release + /renew + /all on wks01, I am able to see my new DHCP server information:

<img width="632" height="422" alt="image" src="https://github.com/user-attachments/assets/2d071136-7cf1-4a8c-b58c-56e0fdb2b6c6" />

### Wazuh Agent
I quickly added a Wazuh Agent for dhcp-laura:

<img width="1159" height="554" alt="image" src="https://github.com/user-attachments/assets/438b7e4a-65bd-475a-94e9-e5508cf97500" />

I then tested by doing an invalid ssh user!

<img width="790" height="531" alt="image" src="https://github.com/user-attachments/assets/2d7814c0-a8a3-483f-acc4-541b91e01e85" />

## traveler -> jump passwordless ssh

<img width="610" height="200" alt="image" src="https://github.com/user-attachments/assets/8ca5a2fd-08cd-48db-abe0-be37a3d08a63" />

<img width="840" height="90" alt="image" src="https://github.com/user-attachments/assets/90558d7b-b0cd-4fe7-b9f8-3abda063b055" />

<img width="545" height="520" alt="image" src="https://github.com/user-attachments/assets/f5349563-7bda-41ab-9cb0-081097a11720" />

**This concludes the work for the lab!**

# Troubleshooting
* 