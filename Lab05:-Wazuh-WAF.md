# Network Diagram

<img width="707" height="679" alt="image" src="https://github.com/user-attachments/assets/26dadfa7-403a-461f-8333-7e1d5cb62fde" />

|      | FW01, EDGE01       | WEB01, nginx   | LOG01          | JUMP           | RW01,traveler     | WKS01            | FW-MGMT         | MGMT01(linux)    | wazuh(mgmt)      | MGMT02(windows)  | CA               |
|------|--------------------|----------------|----------------|----------------|-------------------|------------------|-----------------|------------------|------------------|------------------|------------------|
| WAN  | **10.0.17.133/24** | -              | -              | -              | **10.0.17.33/24** | -                | -               | -                | -                | -                | -                |
| DMZ  | 172.16.50.2/29     | 172.16.50.3/29 | 172.16.50.5/29 | 172.16.50.4/29 | -                 | -                | -               | -                | -                | -                | -                |
| LAN  | 172.16.150.2/24    | -              | -              | -              | -                 | 172.16.150.50/24 | 172.16.150.3/24 | 172.16.150.10/24 | -                | -                | -                |
| MGMT | -                  | -              | -              | -              | -                 | -                | 172.16.200.2/28 | -                | 172.16.200.10/28 | 172.16.200.11/28 | 172.16.200.12/28 |

# Lab Summary
In this lab, we augmented web01 by adding a web application firewall, or WAF. We then ran malicious http requests against web01 to see how the WAF performs!

> definitions taken from the internet, not my words!!!!

# Important Terms/Notes
* [URL escape codes](https://docs.microfocus.com/OMi/10.62/Content/OMi/ExtGuide/ExtApps/URL_encoding.htm)

# Lab Procedure
## Adding software to web01
web01's ability to talk to the WAN and vice versa is currently a bit restricted. We need to update/patch the server from time to time. VyOS can't filter by domain name like allowing traffic to updates.centos.org, so it has to be by IP address or subnet. We will use a workaround to a solution instead of going to an internal mirror!

### WAN-to-DMZ
On fw01, we need to add a new permanent rule to VyOS so that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall. 

`set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow packets back from WAN to DMZ"`<br>
`set firewall ipv4 name WAN-to-DMZ rule 1 action accept`<br>
`set firewall ipv4 name WAN-to-DMZ rule 1 state established`

<img width="1895" height="425" alt="image" src="https://github.com/user-attachments/assets/c53535bf-4724-4889-b685-90c015982e19" />

### DMZ-to-WAN
We need to add a temporary rule for software updates that we can delete/disable/discard when complete:

`set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"`<br>
`set firewall ipv4 name DMZ-to-WAN rule 999 action accept`<br>
`set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3`

<img width="1898" height="432" alt="image" src="https://github.com/user-attachments/assets/3a5479e1-dfa3-455a-bfc1-4193a7562007" />

## Adding mod_security, the core ruleset, and php to web01
Now, to install mod_security, the core ruleset associated with this layer 7 firewall and the php necessary to make a webshell work!

`sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

After this is installed, I disabled rule 999 on fw01, making sure to commit.

`set firewall ipv4 name DMZ-to-WAN rule 999 action drop`

On web01 via mgmt01, I restarted http and checked to see the security2_module was loaded:

<img width="566" height="128" alt="image" src="https://github.com/user-attachments/assets/7ddcbf99-365d-4772-b179-ec52cfa9e000" />

### Testing mod_security
I was able to test navigating to web01 from fw01 by curling my site.

<img width="311" height="215" alt="image" src="https://github.com/user-attachments/assets/185509d1-7772-40fd-9846-76ddaf54a2fc" />

Next, I saved a php webshell (enable rule 999 again) to /var/www/html/shell.php on web01. I used [this super simple one-liner](https://tanzilr.medium.com/decontructing-php-one-liner-webshells-625f6cbb96ff). On rw01, I utilized the shell to get information:

<img width="685" height="240" alt="image" src="https://github.com/user-attachments/assets/76c1d5b0-2d13-49af-8c61-643da692a62d" />

> had to `sudo dnf install net-tools` for ifconfig!

Now, to check what happens when I go to check `cat /etc/passwd`. 

> %20 is the escape character for space, %2F for slash!

<img width="692" height="223" alt="image" src="https://github.com/user-attachments/assets/cb84adbf-2dbd-470d-8458-eb1cac380161" />

I am forbidden! Going to the error logs in the apache error_log, I am able to see why:

<img width="640" height="138" alt="image" src="https://github.com/user-attachments/assets/6b6339bc-6606-49ed-a40a-7cbc679abc50" />

I am able to find this same alert in Wazuh with two types of events. One are 400 events directly from the apache logs, and the other are from mod_security!

<img width="1013" height="524" alt="image" src="https://github.com/user-attachments/assets/4acf95a3-ed6c-498e-8c38-01e61887347d" />

<img width="850" height="580" alt="image" src="https://github.com/user-attachments/assets/5e633e8d-c60d-49f5-9a3c-9a31839dd831" />

**This concludes the work for the lab!**

# Important Notes
* This lab was very cool! It was nice to delve back into web application and security aspects in our own environment and how these pieces interact with our firewall and new WAF!
* I had to look up escape codes for the URL in my shell, as well as the shell itself, but this was very simple to do since I remembered it from SEC-260!
* I also had to figure out how to simply disable rules on my firewall, rather than deleting it. This was easy as I just did some tab completion on VyOS and researching through VyOS documentation!