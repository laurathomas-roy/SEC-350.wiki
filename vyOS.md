# vyOS

vyOS is a fully functional but console based network appliance that incorporates router and firewall functionality. This document will include the commands utilized over the course of my labs this semester.

## General Config
To configure settings on vyOS, a certain command structure needs to be followed. This structure is shown below:

`configure`<br>
`YOUR CONFIGURATIONS`<br>
`commit`<br>
`save`<br>
`exit`

## Setting Hostname

Using the convention from above, all that is needed to set the hostname is this command:

`set system host-name fw01-laura`

## Changing Password

`set system login user vyos authentication plaintext-password <pw>`

## New Admin User

`set system login user laura full-name "Laura"` <br>
`set system login user laura authentication plaintext-password <pw>`

## Interfaces

### Delete interfaces

It's important when configuring interfaces to check if any interfaces are configured with DHCP. If so, these should be deleted with the following command (again following convention):

`delete interfaces ethernet eth0 address dhcp`

Interfaces should include descriptions saying what they represent for easier organization and to avoid making mistakes. This is done as such:

`set interfaces ethernet ethX description DESCRIPTION`

### Configure IP addresses

To configure the IP address per interface, use the following command:

`set interfaces ethernet ethX address IPADDRESS/MASK`

## Gateway

To set the default gateway and DNS server so the WAN interface can be informed on how to access the internet:

`set protocols static route 0.0.0.0/0 next-hop GATEWAY-IP`<br>
`set system name-server DNS-IP`

## NAT

For NAT:

`set nat source rule 10 description "NAT FROM DMZ to WAN"`<br>
`set nat source rule 10 outbound-interface name eth0`<br>
`set nat source rule 10 source address 172.16.50.0/29`<br>
`set nat source rule 10 translation address masquerade`

## DNS Forwarding
To resolve DNS, I need to tell fw01 to forward the DNS requests from the DMZ interface:

`set service dns forwarding listen-address 172.16.50.2`<br>
`set service dns forwarding allow-from 172.16.50.0/29`<br>
`set service dns forwarding system`