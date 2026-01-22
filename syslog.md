# syslog

First, you need to check that rsyslog is already installed and running on the server using `systemctl status rsyslog`. If not installed:

`dnf install rsyslog`<br>
`systemctl start/enable/status rsyslog`

## Allowing syslog traffic

To permanently allow UDP and TCP 514 for syslog traffic on the rsyslog server:

`sudo firewall-cmd --permanent --add-port=514/tcp`<br>
`sudo firewall-cmd --permanent --add-port=514/udp`<br>
`sudo firewall-cmd --reload`

To retrieve the syslog messages over 514/tcp+udp, the /etc/rsyslog.conf file needs to be modified. Using nano/vim, uncomment the following lines:

<img width="559" height="180" alt="image" src="https://github.com/user-attachments/assets/006ff212-f0f2-40fc-9870-a60fa75d411a" />

I can use the command `sudo ss -tupan | grep 514` to ensure that it is properly listening on these ports.

Take notes on the configuration steps necessary to create a syslog server and a syslog client