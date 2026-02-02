# Network Diagram

<img width="698" height="466" alt="image" src="https://github.com/user-attachments/assets/78ac6530-b235-4cca-9159-2f98c6cca8f5" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.11/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we segmented our network by adding a new firewall and new network (MGMT).

## Configurations

### MGMT01
- placed on LAN
- configure IP
- change default PW, named admin
- NAT source rule for LAN
- add DNS forwarding entries
- install Chrome Remote Desktop

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure

### Configure wks01

### Update fw01 - LAN config

### Configure fw-mgmt

### Configure mgmt02

### RIP on fw01 and fw-mgmt

### Shutdown log01

### Configure server Wazuh

### Update client logging configurations



This concludes the work for the lab!

# Important Notes
*
