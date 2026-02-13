# Network Diagram
HI !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we configured a SIEM, Wazuh, to retrieve information from our endpoints for analysis. 

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure
## WAZUH

### Installation
Starting off, I ran the following command on my Wazuh server for a single node installation:

<img width="928" height="25" alt="image" src="https://github.com/user-attachments/assets/2aea7aa1-3f1d-41bf-8670-ef10e8d83a35" />

> the -i is added to ignore the minimum requirements of 2CPU and 4GB RAM!

After install, I made sure to take note of my admin password (put it in my password manager).

<img width="698" height="48" alt="image" src="https://github.com/user-attachments/assets/f14fff7f-0172-45ce-ac6a-eb22c191b5f2" />

Navigating to https://<wazuh-dashboard-ip> on mgmt01, I can see the interface of my Wazuh server!

<img width="1250" height="745" alt="image" src="https://github.com/user-attachments/assets/daa62ebe-7971-4a6e-904d-b9a4b18e0efb" />

### Wazuh/OSSEC Agent on web01

First, I navigated to the Groups Screen and created a new group called “linux:”

—--------------------------------NEW GROUP

Navigating to the Agents Screen, I deployed a new agent with the following configuration:

    Redhat/CentoS
    CentOS 6 or higher (Note, it will work on Rocky)
    x86_64
    172.16.200.10
    Linux
    This will give you syntax for a command that you can run on Web01 to install the agent, but first … 
    Install chkconfig on web01
    Then run the wazuh provided commands on web01 
    Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

I can now see the registered agent on web01!

—--------------------------REGISTERED AGENT

To test logs/events, I attempted an SSH login using an invalid user on web01. I was able to find the associated event!

—--------------------------SSH EVENT

## NETWORK FIREWALLS


**This concludes the work for the lab!**

# Important Notes
* 
