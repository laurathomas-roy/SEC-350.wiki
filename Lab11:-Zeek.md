# Network Diagram

<img width="989" height="796" alt="image" src="https://github.com/user-attachments/assets/ab36567b-8029-46cf-a4fd-79ac380f7b08" />

|      | EDGE01       | nginx   | LOG01          | JUMP           | traveler     | WKS01            | FW-MGMT         | ZEEK    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | - | - | - | **10.0.17.33/24** | - | - | - | - | - | - |
| DMZ  | 172.16.50.2/29 | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | - | - | - | 172.16.50.6/29 | - | - | - |
| LAN  | 172.16.150.2/24 | - | - | - | - | DHCP (172.16.150.50) | 172.16.150.3/24 | - | -                | - | - |
| MGMT | - | - | - | - | - | - | 172.16.200.2/28 | 172.16.200.13/28 | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we 

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure
## Pre-Installation
Before downloading and installing Zeek, I first made sure that my mgmt01 VM has two network adapters: one for DMZ, one for MGMT. After this, I turned it on and began to reconfigure the networking and hostname:

<img width="531" height="221" alt="image" src="https://github.com/user-attachments/assets/b8762875-d534-409e-b56c-39aa9baa0a5f" />

<img width="539" height="220" alt="image" src="https://github.com/user-attachments/assets/a9000365-29d1-4992-8bd3-eb6a4592c3ef" />

<img width="393" height="128" alt="image" src="https://github.com/user-attachments/assets/8fe11e07-ebf9-4b4a-907e-a98ac58059a7" />

<img width="712" height="336" alt="image" src="https://github.com/user-attachments/assets/33a4b35a-d7b1-4493-bce7-4c7c0d8006ff" />

### Reaching the Internet
I need to ensure there is a DMZ-to-WAN rule allowing the zeek system to access the internet temporarily:

    set firewall ipv4 name DMZ-to-WAN rule 999 description "temp rule for internet"
    set firewall ipv4 name DMZ-to-WAN rule 999 action accept


***
### DNS and Firewall
I created a new lookup zone for 172.16.200.x:

<img width="492" height="389" alt="image" src="https://github.com/user-attachments/assets/306b1d45-df5e-41b2-be1f-dece80590c16" />
 
I then added forward and reverse lookups for both for mgmt02 and zeek (DNS on MGMT02):

<img width="400" height="258" alt="image" src="https://github.com/user-attachments/assets/29bc00bc-5902-4f72-b0cb-2cf4d98b3112" />

<img width="682" height="256" alt="image" src="https://github.com/user-attachments/assets/96f04553-151a-428a-99ea-c80afb4e1ffb" />

I lastly created a DMZ-to-WAN firewall rule allowing 123 UDP for all DMZ hosts(NTP):

    set firewall ipv4 name DMZ-to-WAN rule 40 description "Allow UDP 123: NTP"
    set firewall ipv4 name DMZ-to-WAN rule 40 action accept
    set firewall ipv4 name DMZ-to-WAN rule 40 destination port 123
    set firewall ipv4 name DMZ-to-WAN rule 40 protocol tcp

***
### NTP
I installed the NTP apt package, enabled it, and started it. I verified it was working correctly:

    sudo apt update
    sudo apt install ntp -y
    sudo systemctl enable ntp && sudo systemctl start ntp && sudo systemctl status ntp

<img width="738" height="362" alt="image" src="https://github.com/user-attachments/assets/634ebe80-b705-4ff8-8a86-a989659480d2" />

***
## Installing Zeek
I installed Zeek with the following commands on 22.04 Ubuntu:


    echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
    curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
    sudo apt update
    sudo apt install zeek

* Select the LocalOnly config if prompted
* Restart services if prompted 
* Zeek is located in /opt/zeek

***
### node.cfg
I renamed the original `/opt/zeek/etc/node.cfg` file to `/opt/zeek/etc/node.orig`. I then created a new `/opt/zeek/etc/node.cfg` that looks like so, ensuring the network interfaces are accurate:

<img width="250" height="337" alt="image" src="https://github.com/user-attachments/assets/2c2237d3-f881-481b-a685-f5b61bbf2ada" />

***
### /opt/zeek/etc/networks.cfg
I modified networks.cfg to look like the following:

<img width="564" height="247" alt="image" src="https://github.com/user-attachments/assets/657fbafa-4472-4a4c-be59-5c008ce323b1" />

***
### /opt/zeek/share/zeek/site/local.zeek

<img width="608" height="233" alt="image" src="https://github.com/user-attachments/assets/d34e459b-047f-424e-805d-84de5f4a8fd5" />

***
### /opt/zeek/etc/zeekctl.cfg

<img width="546" height="110" alt="image" src="https://github.com/user-attachments/assets/60fb9078-c8ec-4421-af9d-159841440df5" />

***
## Adjusting Root's PATH
I added `/opt/zeek/bin` to root's path to allow for all Zeek work to be done as root user, as nearly all actions are highly privileged.

    sudo su
    echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
    source /root/.profile
    echo $PATH

<img width="610" height="106" alt="image" src="https://github.com/user-attachments/assets/50ed8a55-43f5-4153-859a-d7e10cea53a8" />

***
## Deploying Zeek
Lastly, I deployed zeek using:

    zeekctl
    deploy
    status

<img width="498" height="497" alt="image" src="https://github.com/user-attachments/assets/662ce08d-150e-4584-ad8a-9c7037f9a20a" />

***
## Zeek Local Logs
> In a traditional virtualized environment, Zeek can capture live network traffic by enabling promiscuous mode on a port group, allowing the sensor to see all traffic on a segment, not just its own. In our Proxmox environment, promiscuous mode must be enabled at the Linux bridge level on the Proxmox host itself, which we are going to reduce risk by avoiding making changes in mid-semester. Because of this, we will use an alternative approach. We are going to capture traffic on edge01 using tcpdump, save it as a pcap file, and process it with Zeek offline. 

First, I began a capture on edge01:

    timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53
    timeout 60 tcpdump -i eth0 -w /tmp/dns_capture.pcap port 80

On wks01, I navigated to a website (champlain.edu) and did an nslookup of another site (uvm.edu):

<img width="714" height="479" alt="image" src="https://github.com/user-attachments/assets/2391ad8d-82d0-44a1-a3e6-c1d72e6d4c78" />

On traveler, I navigated to a few websites via http, like my nginx site.

> allow the packet capture to time out naturally!! it will corrupt the file otherwise

***
I then sent the packets to zeek-laura:

    scp /tmp/dns_capture.pcap laura@172.16.50.6:/home/laura/dns_capture.pcap
    scp /tmp/http_capture.pcap laura@172.16.50.6:/home/laura/http_capture.pcap

<img width="721" height="222" alt="image" src="https://github.com/user-attachments/assets/e6641b23-0192-4228-84a6-2e1df250ac87" />

***
I lastly processed the pcap on zeek-laura:

  /opt/zeek/bin/zeek -C -r /home/laura/dns_capture.pcap policy/tuning/json-logs.zeek
  /opt/zeek/bin/zeek -C -r /home/laura/http_capture.pcap policy/tuning/json-logs.zeek

I now see dns.log in my home directory! Looking through the logs:

<img width="841" height="392" alt="image" src="https://github.com/user-attachments/assets/befdedae-e610-4e1b-8d88-ebe893cf49a3" />

I can also see my http.log:

<img width="726" height="273" alt="image" src="https://github.com/user-attachments/assets/bf73b6ea-bbfc-472a-90b2-0417d84fd616" />

***
### Traveler
I began another capture on edge01:

    timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap

I navigated to nginx-laura via browser and began an ssh session to jump-laura from traveler. I then sent the logs to zeek and processed the pcap:

    scp /tmp/traveler_capture.pcap laura@172.16.50.6:/home/laura/traveler_capture.pcap
    /opt/zeek/bin/zeek -C -r /home/laura/traveler_capture.pcap policy/tuning/json-logs.zeek

<img width="725" height="288" alt="image" src="https://github.com/user-attachments/assets/0fe4fefc-beac-4e9d-a6a8-c4aea561e1f5" />

<img width="731" height="118" alt="image" src="https://github.com/user-attachments/assets/c53b4ee0-dcb0-4616-994b-2b15fa3cc408" />

Lastly, I captured an rdp session:

    timeout 60 tcpdump -i eth1 -w /tmp/rdp_capture.pcap

<img width="773" height="376" alt="image" src="https://github.com/user-attachments/assets/e07dfc1a-9c88-472a-b4da-c05203af1fc0" />

    scp /tmp/rdp_capture.pcap laura@172.16.50.6:/home/laura/rdp_capture.pcap
    /opt/zeek/bin/zeek -C -r /home/laura/rdp_capture.pcap policy/tuning/json-logs.zeek

<img width="731" height="134" alt="image" src="https://github.com/user-attachments/assets/84521228-7a5f-4549-9b5f-c6c4831ff171" />

***
**This concludes the work for the lab!**


# Troubleshooting
* This lab was hard. Figuring out which firewall rules and network interfaces to modify was difficult. I also found it incredibly difficult acquire the logs I needed on the correct interfaces with the correct hosts. I had to make a few modifications to make it work for me.