# misc config

## SSH Keybased Authentication
To go from one host to another (for example, mgmt01 to web01), I can use the following commands:

`ssh-keygen -t ed25519`<br>
`ssh-copy-id laura@172.16.50.5`<br>
`ssh laura@172.16.50.5`

## Logging Authorization Events
To forward authorization events to the log server, I can type the following configuration into **/etc/rsyslog.d/sec350.conf** (below the first line):

<img width="215" height="40" alt="image" src="https://github.com/user-attachments/assets/1a10b191-249d-4503-b5e7-2e11049e30db" />

> After, make sure to restart rsyslog!

To test, I can make an incorrect ssh attempt into the host from rw01. Navigating back to log01 (log server), I can go to **/var/log/rsyslog/<host>01-laura**. This will show the incorrect attempts:

<img width="1206" height="285" alt="image" src="https://github.com/user-attachments/assets/8bff45c5-a302-4d81-b888-9730292519c1" />