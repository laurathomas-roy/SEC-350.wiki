# Network Diagram

<img width="1083" height="856" alt="image" src="https://github.com/user-attachments/assets/36536709-9561-4fc0-aed4-78c193bfeb29" />

|      | EDGE01       | nginx   | LOG01          | JUMP           | traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | DHCP (172.16.150.50) | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we configured an RDP connection between traveler and mgmt02 via ssh!

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* https://www.tommycoolman.com/2021/08/10/securing-remote-desktop-with-ssh-tunneling/

# Lab Procedure
> SSH will allow me to create a remote port forwarding tunnel such that connections to a local port (on traveler) will traverse an ssh tunnel from traveler to jump, and then be forwarded to a system of my choice (mgmt02)!

## Enable RDP on mgmt02
I navigated to the Server Manager->Local Server page and clicked on "Disabled" next to Remote Desktop. This prompted me to allow remote connections to this computer!

<img width="676" height="476" alt="image" src="https://github.com/user-attachments/assets/90ff6e89-fbd9-41ab-a9ae-43fb553e8620" />

<img width="319" height="116" alt="image" src="https://github.com/user-attachments/assets/b08805d6-39cb-43c5-976e-65e681a7edb9" />

## Create DMZ->LAN rules for RDP
### WAN-to-DMZ: ssh to jump

    set firewall ipv4 name DMZ-to-WAN rule 30 description 'SSH to jump'
    set firewall ipv4 name DMZ-to-WAN rule 30 action accept
    set firewall ipv4 name DMZ-to-WAN rule 30 destination address 172.16.50.4
    set firewall ipv4 name DMZ-to-WAN rule 30 destination port 22
    set firewall ipv4 name DMZ-to-WAN rule 30 protocol tcp

### Allow RDP DMZ-to-LAN
    
    set firewall ipv4 name DMZ-to-LAN rule 20 description 'RDP -> MGMT02'
    set firewall ipv4 name DMZ-to-LAN rule 20 action accept
    set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.200.11
    set firewall ipv4 name DMZ-to-LAN rule 20 destination port 3389
    set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp

### Allow RDP LAN-to-MGMT (on fw-mgmt)

    set firewall ipv4 name LAN-to-MGMT rule 30 description "RDP -> MGMT"
    set firewall ipv4 name LAN-to-MGMT rule 30 action accept
    set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
    set firewall ipv4 name LAN-to-MGMT rule 30 destination port 3389
    set firewall ipv4 name LAN-to-MGMT rule 30 protocol 'tcp'

## Invoke an SSH connection from Traveler to Jump
Doing some research, I found the following command to open an SSH RDP session from traveler -> jump -> mgmt02:

<img width="1031" height="517" alt="image" src="https://github.com/user-attachments/assets/804801db-87ca-4dd9-a91e-26c0594d5f7e" />

After verifying my credentials, I get this certificate popup, which I trust:

<img width="545" height="550" alt="image" src="https://github.com/user-attachments/assets/cd421d5f-105b-4856-8cc2-047f9df9b2fc" />

This allows me to connect to mgmt02 via RDP!

<img width="750" height="312" alt="image" src="https://github.com/user-attachments/assets/ec204f68-bdc4-4672-85b0-dcf0ff066c65" />

**This concludes the work for the lab!**

# Troubleshooting
* The only problem I ran into was figuring out which firewall rules I actually needed to include. I looked it over with some classmates and the professor and was able to figure out which connections I really needed!
