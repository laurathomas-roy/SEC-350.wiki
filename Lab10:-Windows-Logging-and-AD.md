# Network Diagram

<img width="1083" height="856" alt="image" src="https://github.com/user-attachments/assets/36536709-9561-4fc0-aed4-78c193bfeb29" />

|      | EDGE01       | nginx   | LOG01          | JUMP           | traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | DHCP (172.16.150.50) | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we installed Wazuh Agents on our LAN and MGMT based windows system.

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* 

# Lab Procedure
## Installing AD DS on mgmt02
On Server Manager on mgmt02, I navigated to `Manage > Add Roles and Features > AD DS`:

***
<img width="576" height="519" alt="image" src="https://github.com/user-attachments/assets/0b0c51ed-4756-40d4-8292-ccbf64e90246" />

***
<img width="1088" height="603" alt="image" src="https://github.com/user-attachments/assets/0d88f7a9-0b05-4e5e-9a4b-e333a3fc3a21" />

***

Via PowerShell, I ran the following commands to create my new domain/forest:

***
<img width="1050" height="387" alt="image" src="https://github.com/user-attachments/assets/47eda41d-b3e8-4998-b1b4-0bf7bf117d08" />

***

### Creating domain named user/admin

Following a restart, I created a domain user/admin on mgmt02:

***
<img width="1057" height="769" alt="image" src="https://github.com/user-attachments/assets/b1ad9cd7-5aad-41aa-9554-2fb7600cde54" />

***

## Firewall Configuration
### Port Rules
To allow a domain join to work on wks, I need to open up a decent amount of ports (TCP and UDP) between LAN and MGMT on the MGMT firewall. I used [this guide](https://infohub.essingtonits.co.uk/knowledge-base/firewall-ports-for-active-directory-domain-join/) to help figure out which ports needed to be opened. I decided to open all suggested:

***
**TCP:**
  * 88 (Kerberos Key Distribution Center)
  * 135 (Remote Procedure Call)
  * 139 (NetBIOS Session Service)
  * 389 (LDAP)
  * 445 (SMB,Net Logon)
  * 49152-65535 (Randomly allocated high TCP ports)
  * 53 (DNS)
  * 464 (Kerberos Password V5 – Used when user change their password from desktop)
  * 636 (LDAP SSL)
  * 3268 (Global Catalog)

***
**UDP:**
  * 53 (DNS)
  * 389 (LDAP, DC Locator, Net Logon)
  * 123 (NTP)
  * 137 (NetBIOS Name Resolution)
  * 138 (NetBIOS Datagram Service)
  * 636 (LDAP SSL)

***

Below shows the implementation onto fw-mgmt:

***
<img width="715" height="49" alt="image" src="https://github.com/user-attachments/assets/00bb1727-bf16-484e-af80-0badb8e5cfcd" />

***
<img width="665" height="340" alt="image" src="https://github.com/user-attachments/assets/4ec02855-a24c-4d10-95f9-49f11abf8cf0" />

***
<img width="714" height="50" alt="image" src="https://github.com/user-attachments/assets/d4d0b66f-3fb8-42ea-bec3-e46048eedef5" />

***
<img width="593" height="257" alt="image" src="https://github.com/user-attachments/assets/efcbe8bf-3d9d-47d5-b2a4-13d526b98281" />

***
### Firewall Rules - Port Groups
Now that I have the port groups defined, I need to add these to firewall rules allowing tcp/udp and the port groups. Below are the rules made LAN-to-MGMT:

    set firewall ipv4 name LAN-to-MGMT rule 40 description "Allow TCP port-group for AD join"
    set firewall ipv4 name LAN-to-MGMT rule 40 action accept
    set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp
    set firewall ipv4 name LAN-to-MGMT rule 40 destination group port-group adTCP

***
<img width="577" height="145" alt="image" src="https://github.com/user-attachments/assets/0d2c6f89-44ff-47e1-9167-d06bfbc31fcd" />

***

    set firewall ipv4 name LAN-to-MGMT rule 41 description "Allow UDP port-group for AD join"
    set firewall ipv4 name LAN-to-MGMT rule 41 action accept
    set firewall ipv4 name LAN-to-MGMT rule 41 protocol udp
    set firewall ipv4 name LAN-to-MGMT rule 41 destination group port-group adUDP

***
<img width="576" height="145" alt="image" src="https://github.com/user-attachments/assets/5b37bfd7-4e73-4aad-a475-b46cbe0e4116" />

***
The same is done MGMT-to-LAN:

    set firewall ipv4 name MGMT-to-LAN rule 40 description "Allow TCP port-group for AD join"
    set firewall ipv4 name MGMT-to-LAN rule 40 action accept
    set firewall ipv4 name MGMT-to-LAN rule 40 protocol tcp
    set firewall ipv4 name MGMT-to-LAN rule 40 destination group port-group adTCP

***
<img width="578" height="145" alt="image" src="https://github.com/user-attachments/assets/17a3e837-2173-480c-a932-6da591a50f71" />

***

    set firewall ipv4 name MGMT-to-LAN rule 41 description "Allow UDP port-group for AD join"
    set firewall ipv4 name MGMT-to-LAN rule 41 action accept
    set firewall ipv4 name MGMT-to-LAN rule 41 protocol udp
    set firewall ipv4 name MGMT-to-LAN rule 41 destination group port-group adUDP

***
<img width="577" height="148" alt="image" src="https://github.com/user-attachments/assets/ecad72d0-51c9-4c6d-bc7a-3d85bcdb975a" />

***
## Domain-Join WKS01-laura
Now that firewall rules are implemented, I can add wks01-laura to the domain. First, I changed wks01's DNS to mgmt02:

***
<img width="551" height="586" alt="image" src="https://github.com/user-attachments/assets/d1585e04-0d4e-4dc8-ad9e-2bd306b34f04" />

***
Next, I navigated to `Control Panel > System and Security > System > Change Computer name, domain, and workgroup settings`:

***
<img width="1047" height="660" alt="image" src="https://github.com/user-attachments/assets/bb96965d-fb9e-43f9-b78d-4c45e0839b15" />

***
<img width="380" height="208" alt="image" src="https://github.com/user-attachments/assets/2e6fbe78-010b-4b38-849a-693bbd467669" />

***
I can now test my domain join:



**This concludes the work for the lab!**

# Troubleshooting
* 