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
## rw01
By looking at a log from rw01, I can see that the log entry does not include the timezone or the year. We want to change this!

<img width="510" height="117" alt="image" src="https://github.com/user-attachments/assets/d4c977b0-5369-42e2-94a4-f0cc5ba61cb4" />

Navigating to **/etc/rsyslog.conf**, I commented out the line highlighted below. This will make it use high precision timestamps. I restarted rsyslog on rw01 after!

<img width="503" height="205" alt="image" src="https://github.com/user-attachments/assets/efaac269-21e6-44d1-b6cb-7419867a4ad6" />

<img width="499" height="134" alt="image" src="https://github.com/user-attachments/assets/c4a00764-ff25-4578-b3ce-8ad58f869d78" />

> at the current moment, it is logging the local timezone (UTC). also, we are missing the year, which can be added later via remote syslog or siem server!

### Apply Changes to web01 and log01

On web01, I commented out the following line of the same conf file (and restarted rsyslog):

<img width="581" height="42" alt="image" src="https://github.com/user-attachments/assets/4ef0d042-be57-4c98-b56e-d392253943f8" />

<img width="633" height="119" alt="image" src="https://github.com/user-attachments/assets/0e2d7480-2b2d-4f57-931f-12961e0a286f" />

Log01 is done exactly the same, below is the output of log checks (ignore how many tests I ran):

<img width="600" height="162" alt="image" src="https://github.com/user-attachments/assets/eabd07a3-0d82-42f5-84f5-757f169a251a" />

## Set up mgmt01
First, ensure mgmt01's network interface is set to LAN. I then changed the default champuser PW and made a sudo user account for laura. Following this, I set up network config and hostname via `nmtui`: 

<img width="446" height="182" alt="image" src="https://github.com/user-attachments/assets/fcdac4aa-3c5e-4358-bdfa-54039036ddc7" />

> IP address: 172.16.150.10/24 <br>
> Gateway/DNS: 172.16.50.2 <br>
> Hostname: mgmt01-laura

Going onto fw01, I began to configure the NAT source rule from LAN to WAN for mgmt01.

<img width="865" height="323" alt="image" src="https://github.com/user-attachments/assets/d2e29da8-d56d-436a-9e61-5e852b4c8c54" />

Now, I need to resolve DNS via DNS forwarding:

<img width="838" height="212" alt="image" src="https://github.com/user-attachments/assets/4ae599ec-9899-414c-9e8b-4aed65122cc5" />

It works!

<img width="443" height="231" alt="image" src="https://github.com/user-attachments/assets/293c8a12-7655-49b6-bceb-0592bc9bb21d" />

Lastly, I changed the default account password and made a new user using [my vyOS document](https://github.com/laurathomas-roy/SEC-350/wiki/vyOS).

Now it's time to switch back to mgmt01 and install Chrome Remote Desktop! I first navigated to https://remotedesktop.google.com/headless and typed in my school credentials. Starting the "Set up via SSH" process, I downloaded the Debian Linux version of CRD. After downloading, I ran the following commands to install:

`sudo apt-get update` <br>
`sudo apt install /home/laura/Downloads/chrome-remote-desktop_current_amd64.deb`

Going back to the browser, I hit authorize and selected the Debian Linux command. I then copied and pasted the command into mgmt01's cmd, setting a pin for the connection.

To finalize my connection, I logged out of mgmt01 from Proxmox. Navigating to remotedesktop.google.com/access on my workstation, I can connect!

<img width="811" height="400" alt="image" src="https://github.com/user-attachments/assets/fc02e57d-9844-46db-a00e-cf71ef34693d" />

## log01: Log Organization
Right now, we have our logs stored in log01's /var/log/messages. To better organize, we are going to store our logs into a directory hierarchy! Starting off, I navigated back to log01's **/etc/rsyslog.conf** file and re-commented out the following lines:

<img width="477" height="155" alt="image" src="https://github.com/user-attachments/assets/38c67b40-58fd-4c7b-822b-8d4730e12f3f" />

### Custom rsyslog drop-in file
Now, to make our own custom "drop-in" configuration file for sec350. I started by changing my directory to **/etc/rsyslog.d** and wget the following Github URL:

<img width="938" height="393" alt="image" src="https://github.com/user-attachments/assets/0a3ff953-5550-4c08-8fda-0fb9ec288b35" />

> I had to install wget using `sudo dnf install wget`

This config file will dynamically create/name files based upon the hostname, date, and process name!

### Restart rsyslog and test
To restart rsyslog, I typed `sudo systemctl restart rsyslog`. Following this, I navigated to web01 and ran a logger test:

<img width="462" height="38" alt="image" src="https://github.com/user-attachments/assets/570e4620-75e8-419d-aa4c-d17c1bb9108e" />

Going back to log01, I can check that a file was created with the log!

<img width="754" height="88" alt="image" src="https://github.com/user-attachments/assets/14d03bbb-de06-4f5d-b932-ad2aa2d4f725" />

## web01: Logging Authorization Events
Now, logging auth events! Going to web01, I modify the rsyslog client config (**/etc/rsyslog.d/sec350.conf**) so authentication events are forwarded to the log server. I achieve this by adding a line called authpriv:

<img width="215" height="40" alt="image" src="https://github.com/user-attachments/assets/1a10b191-249d-4503-b5e7-2e11049e30db" />

### rw01 -> ssh -> web01
I now want to ssh between rw01 and web01, making sure to mess up the password/username at least once. This is what will spawn an authorization failed log.

<img width="387" height="164" alt="image" src="https://github.com/user-attachments/assets/f39272c7-e420-477d-a075-31f1b2b61021" />

<img width="1206" height="285" alt="image" src="https://github.com/user-attachments/assets/8bff45c5-a302-4d81-b888-9730292519c1" />

## fw01: Logging Authorization Events
Lastly, we adjusted the vyOS config to send auth messages from fw01 to log01! Before doing this, however, I changed the vyOS password using the following command (with config, commit, save):

`set system login user vyos authentication plaintext-password <pw>`

Again, using the same config/commit/save format, I used the following command to begin the flow of logs:

`set system syslog remote 172.16.50.5 facility authpriv level info`

Now, I continuously logged in and out of vyOS, using wrong usernames and passwords, as well as some correct attempts. This will spawn logs for log01. To check these logs in an efficient manner, I installed tree (`sudo dnf install tree`) to get the following view:

<img width="329" height="199" alt="image" src="https://github.com/user-attachments/assets/36120aad-9ffe-4023-bd3b-8cac9ebe15c4" />

I can see my fw01 logs now!

<img width="1263" height="230" alt="image" src="https://github.com/user-attachments/assets/ed397d69-24ba-4578-97fc-61cc0d8261c5" />

This concludes the work for the lab!

# Important Notes
- I forgot to restart rsyslog after changing the web01 and I wasn't getting any auth logs:( Don't forget to restart your services!!!!!!
