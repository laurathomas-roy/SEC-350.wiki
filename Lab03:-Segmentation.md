# Network Diagram
ADD!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.11/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we segmented our network by adding a new firewall and new network (MGMT).

## Configurations

### WKS01
- placed on LAN
- configure IP/hostname
- change default PW, named admin
- NAT source rule for NAT FROM MGMT to WAN
- add DNS forwarding entries

### FW-MGMT
- placed on MGMT
- configure IP/hostname
- change default PW, named admin

### MGMT02
- placed on MGMT
- configure IP/hostname
- change default PW, named admin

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
