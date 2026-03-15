# Network Diagram

<img width="815" height="755" alt="image" src="https://github.com/user-attachments/assets/868f8a30-34a2-4406-b259-9c34bacbf62b" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this assessment prep, we rehearsed and backed up relevant configurations that may be needed for the assessment.

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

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



**This concludes the work for the lab!**

# Troubleshooting
* 