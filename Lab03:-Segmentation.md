# Network Diagram

<img width="707" height="679" alt="image" src="https://github.com/user-attachments/assets/26dadfa7-403a-461f-8333-7e1d5cb62fde" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we segmented our network by adding a new firewall and new network (MGMT).

## Configurations

### WKS01
- placed on LAN
- configure IP/hostname (172.16.150.50/24, gateway 172.16.150.2)
- change default PW, named admin
- NAT source rule for NAT FROM MGMT to WAN
- add DNS forwarding entries

### FW-MGMT
- placed on MGMT
- configure IP/hostname
- change default PW, named admin
- LAN (eth0): 172.16.150.3/24
- MGMT (eth1): 172.16.200.2/28

### MGMT02
- placed on MGMT
- configure IP/hostname
- change default PW, named admin

### WAZUH
- placed on MGMT
- configure IP/hostname
- change default PW, named admin

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure

### Configure wks01
The first part of this lab is to configure wks01, which will sit on the internal LAN. I added a new user to the admin group, changed champuser password, configured the network settings, and changed the hostname.

<img width="402" height="460" alt="image" src="https://github.com/user-attachments/assets/f5a0ed27-e3e6-4f49-9a84-343a6a88a7db" />

> IP config

<img width="334" height="203" alt="image" src="https://github.com/user-attachments/assets/1b1484aa-4b5a-4d56-b90e-bc301d477692" />

> Hostname

<img width="378" height="159" alt="image" src="https://github.com/user-attachments/assets/fbb55363-0004-496b-a5ef-f576821e46bb" />

>User/Admin group

<img width="215" height="109" alt="image" src="https://github.com/user-attachments/assets/58412c7c-f859-43b7-90fc-6535a1e9e186" />

> champuser PW change

### Update fw01 - LAN config
Now, I need to create a source rule (30) for **NAT FROM MGMT to WAN**. I followed the syntax from my [vyOS documentation](https://github.com/laurathomas-roy/SEC-350/wiki/vyOS):

<img width="676" height="147" alt="image" src="https://github.com/user-attachments/assets/aade1869-f2f9-4422-982d-30b7b6b1f105" />

I am now able to validate my LAN access by pinging champlain.edu:

<img width="470" height="326" alt="image" src="https://github.com/user-attachments/assets/344bf02f-bfc0-4c85-8455-08fdc2e6feb2" />

I can also access my DMZ-based web server from wks01 by navigating to its IP:

<img width="830" height="496" alt="image" src="https://github.com/user-attachments/assets/26722942-7df8-4be6-82b0-2a9eab0bd534" />

### Configure fw-mgmt

With wks01 configured, I moved onto the management firewall, fw-mgmt. This is going to separate the main LAN prod network from the systems used by admins to manage this network (MGMT). I began by configuring two network interfaces on fw-mgmt:

<img width="534" height="50" alt="image" src="https://github.com/user-attachments/assets/8fd3899e-e387-49a7-aac9-c2dd0d4e6843" />

> net0 is LAN, net1 is MGMT

I then configured the hostname, changed default PW, made user, interfaces, and interface descriptions:

`set system host-name fw-mgmt-laura`<br>
`set system login user vyos authentication plaintext-password <pw>`<br>
`set system login user laura full-name "Laura"`<br>
`set system login user laura authentication plaintext-password <pw>`<br>

<img width="663" height="52" alt="image" src="https://github.com/user-attachments/assets/e86ad71b-1809-481c-a052-0a58d49eea1f" />

<img width="659" height="50" alt="image" src="https://github.com/user-attachments/assets/276226ef-7d12-481c-80a9-c4dc16913dda" />

Now my interfaces are configured!

<img width="718" height="191" alt="image" src="https://github.com/user-attachments/assets/98beea46-3a8f-43e1-890c-6b400ac5f966" />

I need to also set gateway next-hop and name server to my fw01's LAN interface address:

`set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`<br>
`set system name-server 172.16.150.2`

Lastly, set up DNS forwarding so requests are allowed from my management subnet and interface:

`set service dns forwarding listen-address 172.16.200.2`<br>
`set service dns forwarding allow-from 172.16.200.0/28`<br>
`set service dns forwarding system`

### Configure mgmt02
Time to configure mgmt02, which is located on the MGMT segment. I added a new user to the admin group, changed champuser password, configured the network settings, and changed the hostname.

<img width="367" height="241" alt="image" src="https://github.com/user-attachments/assets/51e67efa-962e-4ef0-a80c-6e2e75872d84" />

> IP config

### RIP on fw01 and fw-mgmt
Instead of double-NAT from MGMT to LAN and LAN to WAN, we implemented RIP, simplifying our routing! Starting on fw01, I enabled rip on eth2 (LAN) and advertised the DMZ network:

<img width="534" height="51" alt="image" src="https://github.com/user-attachments/assets/11a49ea3-af8d-4db6-9187-f4285cb6f6a2" />

> shares routes to the DMZ!

Going to fw-mgmt, I enabled RIP on eth0 (LAN) and advertised the MGMT network:

<img width="576" height="52" alt="image" src="https://github.com/user-attachments/assets/df916771-a1ff-48ed-90ba-0fea11f1bbaa" />

> shares routes to the MGMT network!

On fw01, NAT traffic is already allowed from the MGMT network:) Checking on mgmt02, I now have internet connectivity!

<img width="405" height="329" alt="image" src="https://github.com/user-attachments/assets/0cb55082-1540-47d3-8023-0d83ba7391eb" />

### Shutdown log01
It's time to retire our syslog server...:( All I did was turn it off, it will be gone in a few days! Goodbye!

### Configure server Wazuh
Instead of our syslog server, we are going to use Wazuh, a SIEM server! It is located on the MGMT network. I added a new user to the admin group, changed champuser password, configured the network settings, and changed the hostname.

For network configuration, I navigated to **/etc/netplan/50-cloud-init.yaml** and set the config as such:\

<img width="629" height="297" alt="image" src="https://github.com/user-attachments/assets/87b14e17-1a99-47aa-91b8-6366d6542ddf" />

After, I made sure the save the config:

`sudo netplan apply`

Going into /etc/hosts, I changed the 127.0.1.1 hostname to `wazuh-laura`. [source](https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux)

<img width="467" height="149" alt="image" src="https://github.com/user-attachments/assets/92e62932-1794-432b-858e-eeae30e61b11" />

With the config set, I can now ping google (internet connectivity) and curl my web server!

<img width="689" height="363" alt="image" src="https://github.com/user-attachments/assets/133d58d1-4440-4fd6-92c6-8bac4ca799e9" />

### Update client logging configurations
With log01 gone, I want to remove the log forwarding messages from the vyOS syslog/web01 client config. In the future, we will have Wazuh agents to do our bidding!

First, I removed my rsyslog dropin configuration from /etc/rsyslog.d on web01.

<img width="203" height="34" alt="image" src="https://github.com/user-attachments/assets/67bf7464-3077-47c1-9845-0029d71da0a8" />

Next, I deleted the syslog host from the 172.16.50.5 setting from config on fw01:

<img width="521" height="152" alt="image" src="https://github.com/user-attachments/assets/1c6a42cb-6407-4f3b-acaa-dc24a5c6410e" />

### Export Firewall Configurations
**On fw01:**

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" >> /config/fw01-conf.txt`

(config) `set service ssh` (commit, save)

**On fw-mgmt:**

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" >> /config/fw-mgmt-conf.txt`

(config) `set service ssh` (commit, save)

**On mgmt01:**

`sudo scp laura@172.16.150.2:/config/fw01-conf.txt .`<br>
`sudo scp laura@172.16.200.2:/config/fw-mgmt-conf.txt .`<br>

I made a new `week3` directory and added these two files to it for easy transfer.

> turn off ssh on both fw01 and fw-mgmt with `delete service ssh`!

### Configuring Github connection
I first went to my repo `Code` tab and took note of my SSH access text:

<img width="388" height="223" alt="image" src="https://github.com/user-attachments/assets/a7f52c43-e7e8-4521-8849-6fc43735b484" />

Then, I created ssh keys in super user:

`ssh-keygen -t ed25519 -C "laura.thomas-roy@mymail.champlain.edu"<br>
`eval "$(ssh-agent -s)"`<br>
`ssh-add /root/.ssh/id_ed25519`<br>
`cat /root/.ssh/id_ed25519.pub`

Copy the key and navigate to Github via browser. Navigating to Deploy Keys, I added a new key by pasting the key in and allowing write access. Test connectivity with the following command:

`ssh -T git@github.com`

Lastly, I installed git on mgmt01:

`apt-get install git`

Now I can clone the repo (`git clone <repo's SSH link>`)

I moved the week3 folder into the new SEC-350 folder add *, commit, and push!

**This concludes the work for the lab!**

# Important Notes
* I kept getting really confused with IP and networking config between this class and 265. To make it a lot easier for myself, I kept my IP assignment table and network diagram up on the screen next to me.
* I accidentally messed up Github config with sudo permissions, I ended having to change file permissions a bit to get it to work!
