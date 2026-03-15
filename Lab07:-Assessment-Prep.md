|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Assessment Prep Summary
In this assessment prep, we rehearsed and backed up relevant configurations that may be needed for the assessment, including firewall, SSH keypairs, DHCP, and nginx.

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* [DHCP setup](https://medium.com/@sydasif78/setting-up-a-dhcp-server-on-ubuntu-a-guide-for-network-engineer-d620c5d7afb2)
* [DHCP troubleshooting](https://stackoverflow.com/questions/67928140/isc-dhcp-server-status-failed-failed-with-result-exit-code)

# Assessment Overview
For the assessment, we will be given a 3-zone network to configure consisting of:
- **traveler**: A WAN-based rw user running windows (this replaces linux rw01)
- **edge01**: A VyOS firewall with three interfaces (LAN, WAN, DMZ). DON'T FORGET TO ADD AN INTERFACE VIA PROXMOX! (replaces fw01)
- **nginx01**: DMZ-based nginx web server running Ubuntu (replaces web01 and apache)
- **dhcp01**: LAN-based DHCP server running Ubuntu

## Requirements
- All systems have an accurate hostname/named sudo user (linux)
- The two new Ubuntu systems do not have a host firewall enabled
- wks01 and mgmt01 have internet access and navigate to nginx01
- mgmt01 ssh's to nginx01
- nginx01 and dhcp01 have wazuh agents installed/connect to wazuh
- nginx01 has a custom web page (practice on jump)
- traveler navigates to nginx01's custom test page via edge01's WAN IP address
- traveler performs ssh key-based authentication with jump. traveler is a windows box, but ssh on PowerShell is nearly exactly thr same as Linux to include keygen. I need a new public key to authorized_keys
- dhcp01 server a pool of DHCP address to the LAN from .100 to .150
- wks01 uses DHCP addressing

## Hints
-You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.
- Get all communications working BEFORE creating zones and locking down the firewalls. It's terribly difficult to debug both services and network firewalls at the same time.
- Make sure to link your firewalls to the appropriate From and To zones.
- Make sure you have the correct netmask on all systems.
- Check every VM's network settings to make sure they are on the correct segment
- Don't forget to look at /var/log/messages to debug firewall issues
- Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students

# Lab Procedure
### fw01 configuration Backup
I took some time looking at my previously made configurations for fw01, as edge01 will be incredibly similar in regards to configuration requirements. I took some extra steps to update my configuration:

ON FW01: `set service ssh listen-address 172.16.150.10` (mgmt01)

SSH from mgmt01 to fw01:
- `ssh laura@172.16.150.2`
- `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/lab6_fw-config.txt`
- `exit`
- `scp laura@172.16.150.2:/config/lab6_fw-config.txt .`

Git pull/add/commit/push! It is now available in Github: [week7 fw01 conf](https://github.com/laurathomas-roy/SEC-350/blob/main/week7/lab6_fw-config.txt)

### nginx on jump01
First, I need to install the new web server, so I need the correct internet connectivity to allow the software install. I used a similar configuration as I used previously:

    set firewall ipv4 name DMZ-to-WAN rule 999 action 'accept'
    set firewall ipv4 name DMZ-to-WAN rule 999 source address '172.16.50.4'

<img width="551" height="149" alt="image" src="https://github.com/user-attachments/assets/7006ef71-cf18-4595-9527-875516a0851a" />

Next, I installed nginx!

- `sudo apt update`
- `sudo apt install nginx`
- `cd /var/www/html`
- `sudo vi index.nginx-debian.html`

<img width="423" height="250" alt="image" src="https://github.com/user-attachments/assets/eda37edf-afb8-4ba3-bb03-7260786e137e" />

After this, I set rule 999 back to drop:

`set firewall ipv4 name DMZ-to-WAN rule 999 action 'drop'`

Lastly, I need to allow port 80 on jump for connectivity. I used similar commands to what was used for web01:

    set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
    set firewall ipv4 name LAN-to-DMZ rule 30 description 'Allow 80/tcp from LAN to jump01'
    set firewall ipv4 name LAN-to-DMZ rule 30 destination address '172.16.50.4'
    set firewall ipv4 name LAN-to-DMZ rule 30 destination port '80'
    set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'

<img width="548" height="132" alt="image" src="https://github.com/user-attachments/assets/97d104e6-9198-4a25-bd19-e1f680e8a9d8" />

I can now connect to my nginx web server from mgmt01!

<img width="662" height="238" alt="image" src="https://github.com/user-attachments/assets/71925698-dd06-4388-ae22-57ae2fdd22e9" />

## Ubuntu DHCP Server
First, I took a snapshot of jump01 so I could revert back to the proper configurations later.

Next, I set rule 999 back to accept to install DHCP. Following this, I made it so the network adapter was on the LAN, as well as the netplan to be the following configuration:

`sudo vi /etc/netplan/50-cloud-init.yaml`

<img width="360" height="284" alt="image" src="https://github.com/user-attachments/assets/2d10150f-421c-4fff-89cc-68a735244b48" />

> don't forget to `sudo netplan apply`!

Next, I installed the dhcp server!

`sudo apt install isc-dhcp-server`<br>
`sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig`<br>
`sudo vi /etc/dhcp/dhcpd.conf`

<img width="480" height="239" alt="image" src="https://github.com/user-attachments/assets/1cda202a-527d-4a76-9573-bdad7f2bfeaf" />

`sudo vi /etc/default/isc-dhcp-server`:

<img width="372" height="78" alt="image" src="https://github.com/user-attachments/assets/bb1b6bc6-3a28-400e-81cd-007aeb99a316" />

Start/enable/status isc-dhcp-server:

<img width="1283" height="568" alt="image" src="https://github.com/user-attachments/assets/072e1930-3665-437e-b24a-c723a5772d22" />

With the DHCP service now running, I navigated to wks01 to set it up as a DHCP client. First, I went to Control Panel's Network and Sharing Center, and then to my Ethernet's IPv4 properties. I changed the IPv4 address to obtain an IP address automatically:

<img width="568" height="521" alt="image" src="https://github.com/user-attachments/assets/38a36895-ec0a-417e-b896-836cf2195eef" />

Lastly, I ran an `ipconfig /release` and `ipconfig /renew` in a terminal:

<img width="628" height="543" alt="image" src="https://github.com/user-attachments/assets/007d605f-1b75-4c83-ac51-492ef8dd64e3" />

Yayyyyyyyyyyyyyyy

<img width="893" height="764" alt="image" src="https://github.com/user-attachments/assets/a2e55bbb-d891-4c1c-aede-ab0d8c503f98" />

## Traveler is a Windows System
I did some research on how to create a keypair using PowerShell, adjusting jump01's authorized_keys file to use a new Windows public key.

First, I took a snapshot on mgmt02 and wazuh for practicing. I want to make a keypair between the two.

I began an SSH session from mgmt02 to wazuh and generated the key in PowerShell:

<img width="698" height="231" alt="image" src="https://github.com/user-attachments/assets/b01fd5c0-2a79-48e0-a16b-266cb22d6845" />

I added the key to wazuh:

`scp C:\Users\laura\.ssh\wazuh_access_key laura@172.16.200.10:/home/laura/.ssh/authorized_keys`

I navigated to `/etc/ssh/sshd_config` and uncommented the following lines:

<img width="792" height="98" alt="image" src="https://github.com/user-attachments/assets/f5039faa-a35c-4996-b555-245c284ee042" />

Now, SSH into wazuh from mgmt02....

<img width="876" height="548" alt="image" src="https://github.com/user-attachments/assets/4ace701c-1650-4423-b034-a4d325fc4a54" />

YAYYYYYYYYYYYYYYY!!!!!!!!!!!!!!!!!!!!!!!!!!!!

**This concludes the work for the lab!**

# Troubleshooting
* Lab done! I ran into a few problems, mostly revolving around SSH key config between Windows and Linux. I looked at a bunch of different resources online and found some that helped me out best. I kept going through the process like I did with previous passwordless SSH configurations, and these were not exactly the same. I got it to work in the end, and I am very happy!
* I did not run into any problems with exporting firewall configurations, but DHCP caused me some issues because it kept failing. I did some digging and realized one of the configuration files had a typo. I ended up just starting the DHCP process over again so I could start fresh, and I ran into no problems after that!
* Overall, not terrible. I definitely learned a lot more and feel prepared for the assessment:)