# rsyslog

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

## Configuring rsyslog client
On the client, create a file (/etc/rsyslog.d/sec350.conf) with the following info:

        user.notice @REMOTE_SYSLOG_SERVER_IP

> this signifies the syslog facility(user), the syslog priority(notice), UDP(@), and the remote syslog server(IP)!

## Testing rsyslog from client to log server

On the log server, `tail -f /var/log/messages`. Then, on the client, use the local logger util to send a syslog message:

`logger -t test TESTMESSAGE`

You should be able to see logs!
