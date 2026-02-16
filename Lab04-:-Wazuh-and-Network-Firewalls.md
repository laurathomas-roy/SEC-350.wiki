# Network Diagram

<img width="707" height="679" alt="image" src="https://github.com/user-attachments/assets/26dadfa7-403a-461f-8333-7e1d5cb62fde" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we configured a SIEM, Wazuh, to retrieve information from our endpoints for analysis. We also reconfigured our firewall rules to segment our networks, creating custom rules for how they should interact with each other.

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* Agent File Location: `/var/ossec/etc/shared/...`
* Agent Logs Location: `/var/ossec/logs/ossec.log`
* [More File Locations](https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html)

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

<img width="501" height="298" alt="image" src="https://github.com/user-attachments/assets/f86a9ff0-55af-4a98-bb47-23d384af8d63" />

<img width="541" height="292" alt="image" src="https://github.com/user-attachments/assets/f75c1c6b-124d-41b6-9ebc-ba1d2f91033b" />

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

<img width="267" height="79" alt="image" src="https://github.com/user-attachments/assets/6fe35ac9-3653-4308-9036-5745f04caf36" />

<img width="569" height="140" alt="image" src="https://github.com/user-attachments/assets/958c6613-2224-4762-9f0a-0a99d98bb1c9" />

<img width="556" height="120" alt="image" src="https://github.com/user-attachments/assets/851007d9-1605-4eb0-9931-c17a1dd0718d" />

I can now see the registered agent on web01!

<img width="1112" height="588" alt="image" src="https://github.com/user-attachments/assets/09763523-f9bf-457c-91f8-9e46b41972e0" />

To test logs/events, I attempted an SSH login using an invalid user on web01. I was able to find the associated event!

<img width="1219" height="622" alt="image" src="https://github.com/user-attachments/assets/d937e801-d430-4faf-89cb-2f335a7fce89" />

## NETWORK FIREWALLS
### Prereq
Before starting, I made sure:

> rw01 can ping web01 via its static route, rw01 can browse to web01

<img width="566" height="144" alt="image" src="https://github.com/user-attachments/assets/f00dc08e-1097-46e4-8d7f-80c203121ce2" />

> wks01 can browse web01

<img width="930" height="414" alt="image" src="https://github.com/user-attachments/assets/3ffd3aeb-c707-4823-bf4f-6e7044073e2d" />

> wks01 can browse wazuh

<img width="971" height="548" alt="image" src="https://github.com/user-attachments/assets/476799bd-5f54-4f12-86e8-6f080f938737" />

> web01 can ping wazuh

<img width="580" height="244" alt="image" src="https://github.com/user-attachments/assets/b4fa0d5a-6217-463f-b23f-91cbfa1585c4" />

### Configuring fw01
I first created and linked firewall zones to interfaces (eth0/1/2):

<img width="359" height="143" alt="image" src="https://github.com/user-attachments/assets/fc5f50c2-144b-4534-9943-647b7ff3dcac" />

### WAN and DMZ firewalls
We want to create firewalls for WAN to DMZ and DMZ to WAN. We are going to "lock them down" with default drop directives, meaning that any traffic that does not match the rule will be denied. 

`set firewall ipv4 name WAN-to-DMZ default-action drop`<br>
`set firewall ipv4 name DMZ-to-WAN default-action drop`

As well as this, we will log the violations of the firewall rules. 

`set firewall ipv4 name WAN-to-DMZ default-log`<br>
`set firewall ipv4 name DMZ-to-WAN default-log`

Lastly, we assigned the firewalls to the respective direction of communication between zones.

`set firewall zone WAN from DMZ firewall name DMZ-to-WAN`<br>
`set firewall zone DMZ from WAN firewall name WAN-to-DMZ`

> pay attention to how these commands are written... "WAN from DMZ" goes with "DMZ-to-WAN!"

Attempting to connect to/ping web01 via rw01, it fails:

<img width="437" height="128" alt="image" src="https://github.com/user-attachments/assets/60747171-85af-46af-aca1-20cc1fe3a784" />

I am able to monitor the firewall logs using the following command:

`tail -f /var/log/messages.1 | grep WAN`

In this below log, I am able to see the default drop rule for WAN-to-DMZ via eth0 being invoked, the source and destination (rw01 and web01), and the ICMP protocol.

<img width="1919" height="138" alt="image" src="https://github.com/user-attachments/assets/71d66315-3c4a-4b32-9421-6527bcfd7c94" />

### Allow HTTP Inbound
Now, I want to allow http traffic from the WAN to the DMZ-based web01 using the commands below:

`set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to web01"`<br>
`set firewall ipv4 name WAN-to-DMZ rule 10 action accept`<br>
`set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3`<br>
`set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80`<br>
`set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp`

<img width="1912" height="603" alt="image" src="https://github.com/user-attachments/assets/cc7ba791-00c3-4ccd-a9e4-de8fb0650575" />

Trying to ping/connect via http, it still fails. This is due to another firewall, stopping the communication on the way back out, not on the way in. To fix this, we need to tell the DMZ-to-WAN to allow established connections initiated from the WAN back out again.

<img width="323" height="65" alt="image" src="https://github.com/user-attachments/assets/1b6e98b3-f730-4f4d-b1e3-fdd63e401319" />

### Allowing established connections back out
I updated my DMZ-to-WAN firewall rule that will allow connections back out:

`set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow packets back from DMZ to WAN"`<br>
`set firewall ipv4 name DMZ-to-WAN rule 1 action accept`<br>
`set firewall ipv4 name DMZ-to-WAN rule 1 state established`

<img width="1904" height="433" alt="image" src="https://github.com/user-attachments/assets/49209c0a-924c-4afa-9450-9633c50b6967" />

After configuration, I can test wget again.

> Prior to testing, I removed the default welcome.conf file (/etc/httpd/conf.d/) from web01 and added a simple index.html (var/www/html) banner. Restart httpd after!

<img width="433" height="239" alt="image" src="https://github.com/user-attachments/assets/bf03e4a7-2ab0-456d-b2b2-072b954fcb81" />

<img width="882" height="657" alt="image" src="https://github.com/user-attachments/assets/c46f8c53-8bdf-408d-996f-c29e8ea2092b" />

### DMZ and LAN Traffic Firewalls
Now, we want to create default firewalls for LAN and DMZ & link them to zone policies. I used the following commands:

`set firewall ipv4 name DMZ-to-LAN default-action drop`<br>
`set firewall ipv4 name LAN-to-DMZ default-action drop`<br>
`set firewall ipv4 name DMZ-to-LAN default-log`<br>
`set firewall ipv4 name LAN-to-DMZ default-log`

To link them to zones:

`set firewall zone LAN from DMZ firewall name DMZ-to-LAN`<br>
`set firewall zone DMZ from LAN firewall name LAN-to-DMZ`

My configurations now look like this!

<img width="1251" height="766" alt="image" src="https://github.com/user-attachments/assets/0c3a8144-1196-4279-8808-523fee9c8f63" />

<img width="962" height="380" alt="image" src="https://github.com/user-attachments/assets/9bb206cb-066e-459e-8861-1c8affb86ab9" />

### Allow Wazuh Agent Communications
For Wazuh, we need to allow ports 1514,1515/TCP through the DMZ-to-LAN firewall:

`set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent communications"`<br>
`set firewall ipv4 name DMZ-to-LAN rule 10 action accept`<br>
`set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10`<br>
`set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515`<br>
`set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp`

<img width="1446" height="347" alt="image" src="https://github.com/user-attachments/assets/ea9edc58-2334-4509-a6cb-4ee32760e548" />

### Allow established Wazuh traffic back
As done before, we need to allow traffic back through the related firewall, LAN-to-DMZ:

`set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow packets back from LAN to DMZ"`
`set firewall ipv4 name LAN-to-DMZ rule 1 action accept`
`set firewall ipv4 name LAN-to-DMZ rule 1 state established`

<img width="1271" height="338" alt="image" src="https://github.com/user-attachments/assets/2f6b042e-d0b8-4d32-9d98-ee3e465ff928" />

### Configure LAN-to-WAN Firewall
Lastly, we configured our firewall to allow all connections on WAN:

`set firewall ipv4 name LAN-to-WAN default-action drop`<br>
`set firewall ipv4 name LAN-to-WAN default-log`<br>
`set firewall zone WAN from LAN firewall name LAN-to-WAN`<br>
`set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN to WAN all connections"`<br>
`set firewall ipv4 name LAN-to-WAN rule 1 action accept`

<img width="1254" height="299" alt="image" src="https://github.com/user-attachments/assets/93603471-b5d5-441f-bed0-804bb027b4a2" />

### Configure WAN-to-LAN Firewall

`set firewall ipv4 name WAN-to-LAN default-action drop`<br>
`set firewall ipv4 name WAN-to-LAN default-log `<br>
`set firewall zone LAN from WAN firewall name WAN-to-LAN`<br>
`set firewall ipv4 name WAN-to-LAN rule 1 description "Allow packets back from WAN to LAN"`<br>
`set firewall ipv4 name LAN-to-WAN rule 1 action accept`<br>
`set firewall ipv4 name LAN-to-WAN rule 1 state established`

I can now navigate the internet!

<img width="1082" height="621" alt="image" src="https://github.com/user-attachments/assets/0dcbe652-6392-4993-82cb-80faaa92cad0" />

### Configure LAN to DMZ Firewall
We want wks01 to be able to browse web01 and we want mgmt01 to be able to ssh into anything on the DMZ. To do this, I want to create firewall rules that allow:

- 80/tcp from LAN to web01
- 22/tcp from mgmt01 to the DMZ

For 80/tcp:

`set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow 80/tcp from LAN to web01"`<br>
`set firewall ipv4 name LAN-to-DMZ rule 20 action accept`<br>
`set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3`<br>
`set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80`<br>
`set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp`

For 22/tcp:

`set firewall ipv4 name LAN-to-DMZ rule 21 description "Allow 22/tcp from mgmt01 to DMZ"`<br>
`set firewall ipv4 name LAN-to-DMZ rule 21 action accept`<br>
`set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10`<br>
`set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22`<br>
`set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp`

### DMZ to LAN Firewall
To allow the established traffic back through:

`set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow packets back from DMZ to LAN"`<br>
`set firewall ipv4 name DMZ-to-LAN rule 1 action accept`<br>
`set firewall ipv4 name DMZ-to-LAN rule 1 state established`

I can now access web01 via wks01!

<img width="710" height="257" alt="image" src="https://github.com/user-attachments/assets/7ad78bc5-024e-4993-a6ae-5ce47942787a" />

I am able to ssh to web01 from mgmt01 now! I can see incorrect attempts via Wazuh:

<img width="1687" height="876" alt="image" src="https://github.com/user-attachments/assets/ff7d2aef-ad1a-4dae-8cc0-9c969ef304e9" />

--------------
## Configuring fw-mgmt
There's a lot to do here. We are also not given guidance, so I am going to go interface by interface.

### LAN-to-MGMT
Initial config:

`set firewall zone LAN`<br>
`set firewall zone MGMT`<br>
`set firewall zone LAN member interface eth0`<br>
`set firewall zone MGMT member interface eth1`<br>

`set firewall ipv4 name LAN-to-MGMT default-action drop`<br>
`set firewall ipv4 name LAN-to-MGMT default-log`<br>
`set firewall ipv4 name MGMT-to-LAN default-action drop`<br>
`set firewall ipv4 name MGMT-to-LAN default-log`<br>

`set firewall zone MGMT from LAN firewall name LAN-to-MGMT`<br>
`set firewall zone LAN from MGMT firewall name MGMT-to-LAN`

Allow 1514,1515/tcp from LAN to Wazuh:

`set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow 1514,1515/tcp from LAN to wazuh"`<br>
`set firewall ipv4 name LAN-to-MGMT rule 10 action accept`<br>
`set firewall ipv4 name LAN-to-WAN rule 10 destination address 172.16.200.10`<br>
`set firewall ipv4 name LAN-to-WAN rule 10 destination port 1514-1515`<br>
`set firewall ipv4 name LAN-to-WAN rule 10 protocol tcp`

<img width="508" height="193" alt="image" src="https://github.com/user-attachments/assets/2f6374a6-3930-4cc4-97a1-c345f82bf5eb" />

Allow 443/tcp from mgmt01 on LAN to Wazuh:

`set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01 to wazuh"`<br>
`set firewall ipv4 name LAN-to-MGMT rule 20 action accept`<br>
`set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10`<br>
`set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10`<br>
`set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443`<br>
`set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp`

<img width="476" height="177" alt="image" src="https://github.com/user-attachments/assets/a7cd959a-5438-4e5f-b56b-b33f849656bd" />

Allow 22/tcp from mgmt01 on LAN to Wazuh:

`set firewall ipv4 name LAN-to-MGMT rule 21 description "Allow 22/tcp from mgmt01 to wazuh"`<br>
`set firewall ipv4 name LAN-to-MGMT rule 21 action accept`<br>
`set firewall ipv4 name LAN-to-MGMT rule 21 destination address 172.16.200.10`<br>
`set firewall ipv4 name LAN-to-MGMT rule 21 source address 172.16.150.10`<br>
`set firewall ipv4 name LAN-to-MGMT rule 21 destination port 22`<br>
`set firewall ipv4 name LAN-to-MGMT rule 21 protocol tcp`

<img width="467" height="175" alt="image" src="https://github.com/user-attachments/assets/d1feb27f-ad00-4c3b-8610-5955953fb2b4" />

Allow traffic back in:

`set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow packets back from LAN to MGMT"`<br>
`set firewall ipv4 name LAN-to-MGMT rule 1 action accept`<br>
`set firewall ipv4 name LAN-to-MGMT rule 1 state established`

<img width="479" height="82" alt="image" src="https://github.com/user-attachments/assets/b219025c-db9a-4b6c-aaad-aa8f6dcdd0b2" />

### MGMT-to-LAN
Allow MGMT to initiate any connection to the LAN:

`set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"`<br>
`set firewall ipv4 name  MGMT-to-LAN rule 10 action accept`
`set firewall ipv4 name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'`

<img width="508" height="114" alt="image" src="https://github.com/user-attachments/assets/33fb21a7-8eac-421b-9deb-afe47f895b59" />

Allow MGMT to initiate any connection to the DMZ:

`set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ all connections"`<br>
`set firewall ipv4 name  MGMT-to-LAN rule 20 action accept`<br>
`set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'`

<img width="467" height="114" alt="image" src="https://github.com/user-attachments/assets/c32110d6-2cc1-4931-bb03-b71ae0405473" />

Allow established traffic back again:

`set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow packets back from MGMT to LAN"`<br>
`set firewall ipv4 name MGMT-to-LAN rule 1 action accept`<br>
`set firewall ipv4 name MGMT-to-LAN rule 1 state established`

<img width="486" height="81" alt="image" src="https://github.com/user-attachments/assets/a79c1957-4d7f-4483-954d-4f08b72103eb" />

To test I did this correctly, I should be able to do the following on mgmt02:

- wget to web01
- ping to mgmt01
- be unable to ping outside the LAN and DMZ

## Testing

Connectivity tests on mgmt02:

<img width="617" height="632" alt="image" src="https://github.com/user-attachments/assets/09a5693f-9088-447b-a48e-b859f5cb89c2" />

<img width="407" height="159" alt="image" src="https://github.com/user-attachments/assets/7c87f738-bed6-4844-b96a-f6fdabcf523c" />

`show firewall zone-policy` on fw-mgmt:

<img width="580" height="104" alt="image" src="https://github.com/user-attachments/assets/a649fe86-e57a-4c60-9822-335c7b301bc6" />

`show firewall name LAN-to-MGMT`:

<img width="720" height="283" alt="image" src="https://github.com/user-attachments/assets/71d44f20-80c1-4532-9a24-d51e465d3122" />

`show firewall name MGMT-to-LAN`:

<img width="722" height="248" alt="image" src="https://github.com/user-attachments/assets/9a039ccb-343f-4cc8-8abb-c9d0cd59e858" />

Lastly, on mgmt01, I ran an ssh test on web01 with a test user. Below is the attempt and Wazuh log!

<img width="1182" height="749" alt="image" src="https://github.com/user-attachments/assets/15959514-e79f-46fc-ad8b-a9cbab0a942f" />

**This concludes the work for the lab!**

# Important Notes
* This was a really hard and time-consuming lab. I spent a lot of time ensuring that I was inputting the correct information/commands. Something that really helped me was making sure I wrote my commands using the tab-complete to combat mistyping any configurations.
* I accidentally configured some rules wrong and it took me a while to troubleshoot. However, looking through the fw logs was incredibly helpful to see exactly why packets were being dropped!!
