# Network Diagram

<img width="589" height="406" alt="image" src="https://github.com/user-attachments/assets/1268ed05-bad6-4b25-b989-ba1a3b11713a" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.11/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we were tasked with setting up our systems to record the timezone within the syslog entry.

## Configurations


> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure
## rw01

### Apply Changes to web01 and log01

## Set up mgmt01

## log01: Log Organization

### Custom rsyslog drop-in file

### Restart rsyslog and test

## web01: Logging Authorization Events

### rw01 -> ssh -> web01

## fw01: Logging Authorization Events

This concludes the work for the lab!

# Important Notes
- 
