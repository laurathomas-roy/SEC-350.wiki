# Network Diagram

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

|      | EDGE01       | nginx   | LOG01          | JUMP           | traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we 

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure
> SSH will allow me to create a remote port forwarding tunnel such that connections to a local port (on traveler) will traverse an ssh tunnel from traveler to jump, and then be forwarded to a system of my choice (mgmt02)!

## Enable RDP on mgmt02


## Create Named Local Admin


## Create DMZ->LAN rules for RDP


## Create LAN->MGMT rules for RDP


## Invoke an SSH connection from Traveler to Jump

**This concludes the work for the lab!**

# Troubleshooting
* 