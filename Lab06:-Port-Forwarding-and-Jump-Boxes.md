# Network Diagram

<img width="815" height="755" alt="image" src="https://github.com/user-attachments/assets/868f8a30-34a2-4406-b259-9c34bacbf62b" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we configured port forwarding to further restrict unneeded access from VMs, as well as implementing a jumpbox for access.

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* Jump Box: system that normally exposes SSH, RDP, or a VPN port to a less secure network. It is typically located within the DMZ and is used as an initial access point for remote administration.

# Lab Procedure
> rw01 has too much info about the internal DMZ network, specifically it knows the internal routing for the DMZ and created a static route from SEC350-WAN to the DMZ. we are going to mask the presence of the DMZ altogether with NAT destination rules!

## Remove Static Route from rw01
On rw01, I removed the static route to the DMZ network:

<img width="552" height="111" alt="image" src="https://github.com/user-attachments/assets/ed1c280e-7411-4197-a484-ee77e01bc9c8" />

## Port Forwarding
We have previously worked with NAT _source_ rules when dealing with traffic from inside the network going out to the WAN. We are now going to add a NAT _destination_ rule (or port forwarding) so any port 80 traffic coming to the firewall's WAN/eth0 interface will be forwarded to web01.

On fw01:

    set nat destination rule 10 description HTTP->WEB01
    set nat destination rule 10 inbound-interface name eth0
    set nat destination rule 10 destination port 80
    et nat destination rule 10 protocol tcp
    set nat destination rule 10 translation address 172.16.50.3
    set nat destination rule 10 translation port 80

<img width="425" height="209" alt="image" src="https://github.com/user-attachments/assets/fbf22528-b5d6-4ef9-ba26-1526ad6da6d6" />

I can now curl fw01's eth0 interface, returning my web01 page!

<img width="517" height="246" alt="image" src="https://github.com/user-attachments/assets/faa2bc9f-3d0d-4490-a81c-0bdc38609461" />

## The Jump Box
The jump box needs access to only what it needs on the internal network and nothing more to restrict the range of vulnerability if an attack were to occur. I am deploying one of these to the DMZ for my external web admin to use when administering the web server.

### Configuration
FIRST!!!!!!!!!!!! Set the network device to DMZ!

**/etc/netplan/50-cloud-init.yaml**:

<img width="628" height="296" alt="image" src="https://github.com/user-attachments/assets/f96219d7-940b-4927-a96b-1564d2f93906" />

`sudo netplan apply`

**/etc/hosts**:

<img width="470" height="161" alt="image" src="https://github.com/user-attachments/assets/1102a02e-7648-4f67-b60a-364b059fa154" />

(did a hostnamectl set-hostname as well)

`sudo adduser laura/passwd/usermod -aG sudo`

**/etc/ssh/sshd_config**

<img width="214" height="155" alt="image" src="https://github.com/user-attachments/assets/8eb8112c-dbe5-4622-9dfc-c9702d47a2e1" />

Below shows successful IP configuration and curl to web01!

<img width="804" height="417" alt="image" src="https://github.com/user-attachments/assets/196212ab-e9e4-47a0-8840-4b39960f9be0" />

## Firewalls and SSH
I adjusted the firewall rules from LAN-TO-DMZ such that mgmt01 can ssh into any server on the DMZ:

<img width="545" height="160" alt="image" src="https://github.com/user-attachments/assets/ff3f2303-b8a1-440f-84d0-14976f69f65e" />

I then made sure fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0):

`set service ssh listen-address 172.16.150.2`

## Key Generation on rw01
On rw01, I created a dedicated keypair that will only be used for ssh access to jump:

<img width="679" height="197" alt="image" src="https://github.com/user-attachments/assets/5a350c3e-4fdd-4a03-bab3-3fd9963c9f6c" />

> make sure to name keypair something other than the default and add a comment indicating the purpose! also add a pw when prompted:)

Adding to the SSH agent:

<img width="594" height="131" alt="image" src="https://github.com/user-attachments/assets/cf688ed3-a52f-4721-9681-9a5b360e0a51" />

## Passwordless User on jump
On Jump, I created a new user named `laura-jump`. I then copied over the public key of the jump keypair I created on rw01 to the laura-jump .ssh/authorized_keys file:

Copying to jump (ON RW01):

`cd ~/.ssh`<br>
`sudo cp ~/keys/jump-access-key.pub ~/.ssh/authorized_keys`<br>
`sudo chown laura:laura ~/.ssh/authorized_keys`<br>
`sudo chmod 600 ~/.ssh/authorized_keys`

(ON JUMP):

`mkdir ~/.ssh`<br>
`sudo vi ~/.ssh/authorized_keys` -> paste in public key<br> 

> ctrl+shift+c to copy, ctrl+shift+v to paste!

`sudo chown laura-jump:laura-jump ~/.ssh/authorized_keys`<br>
`sudo chmod 600 /home/laura-jump/.ssh/authorized_keys`

## Port Forward TCP/22 -> Jump
I created a port forward for tcp/22 on the firewall and had it redirected to jump:

    set nat destination rule 20 description "SSH->JUMP NAT"
    set nat destination rule 20 destination port 22
    set nat destination rule 2 inbound-interface name eth0
    set nat destination rule 20 protocol tcp
    set nat destination rule 20 translation address 172.16.50.4
    set nat destination rule 20 translation port 22

<img width="414" height="207" alt="image" src="https://github.com/user-attachments/assets/4d59bc03-06bc-4b92-88fd-d74d70618536" />

I adjusted WAN-TO-DMZ to allow SSH from WAN into jump:

    set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to JUMP"
    set firewall ipv4 name WAN-to-DMZ rule 20 action accept
    set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
    set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
    set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp

<img width="543" height="129" alt="image" src="https://github.com/user-attachments/assets/0dc703d4-0d53-4f19-a6a4-9bfae55495ff" />

Making sure traffic is allowed back:

<img width="479" height="127" alt="image" src="https://github.com/user-attachments/assets/62712d07-f6a0-41b2-ab0a-53319894ffb5" />

I attempted to use my SSH from rw01 to my fw01's eth0 address...

<img width="567" height="327" alt="image" src="https://github.com/user-attachments/assets/596013bc-db41-490c-80a1-b14b2678cf2c" />

YAY!

## Create an account for the internal admin
Now that I have an external user that gets into jump using an ssh key, I want to still manage jump via SSH from mgmt01. I made a new admin user:

`sudo adduser laura-adm`<br>
`sudo usermod -aG sudo laura-adm`

<img width="585" height="129" alt="image" src="https://github.com/user-attachments/assets/0381f04d-7cda-41f0-abfe-eb3c90181222" />

> I had to remove laura-jump from the users group. I used `sudo gpasswd --delete laura-jump users`!

## Wazuh Agent on Jump
Now, it's time to install a Wazuh agent on jump! I did this by first pulling the deb package down to mgmt01:

`wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb`<br>

And then I used SCP to send it to jump:

`scp wazuh-agent_4.7.5-1_amd64.deb laura-adm@172.16.50.4:/home/laura-adm`

And now to install on jump:

`sudo dpkg -i wazuh-agent_4.7.5-1_amd64.deb`<br>
`sudo apt-get install -f`<br>
`sudo nano /var/ossec/etc/ossec.conf`

<img width="279" height="98" alt="image" src="https://github.com/user-attachments/assets/6f10c0a5-a418-4d76-ab66-f462ff552903" />

`sudo systemctl start/enable/status wazuh-agent`

<img width="652" height="346" alt="image" src="https://github.com/user-attachments/assets/6ca2928b-ae8f-4c28-8f2c-8d93a2a985ca" />

Finally, I am able to see my agent properly installed via the wazuh dashboard!

<img width="1142" height="590" alt="image" src="https://github.com/user-attachments/assets/7cd4a116-8b3d-45fc-8b8d-814f4523e7d7" />

**This concludes the work for the lab!**

# Troubleshooting
* I ran into a problem RIGHT at the end, where my Wazuh dashboard just said, "wazuh dashboard server is not ready yet." I did some research and found that the indexer was likely to be the cause of this message. I checked the status of the indexer service, and found that it failed to start! After a restart, it worked like a charm:)

<img width="1263" height="334" alt="image" src="https://github.com/user-attachments/assets/771d3ffe-3d76-49e6-9305-fe5359f47941" />
