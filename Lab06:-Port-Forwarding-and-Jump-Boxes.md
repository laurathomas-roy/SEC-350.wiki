# Network Diagram

HIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we 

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

## Passwordless User on Jump


## Port Forward TCP/22 -> Jump


## Create an account for the internal admin


## Wazuh Agent on Jump


**This concludes the work for the lab!**

# Important Notes
* 