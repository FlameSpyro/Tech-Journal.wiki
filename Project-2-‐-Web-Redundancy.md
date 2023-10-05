# Project 2 - Web Redundancy

## Video Demonstration

## Goal
* Setup web02 pretty much exactly as web01
* Add the OPT network and configure vyos1/vyos2
* Add and configure ha1/ha2 to the OPT network
* Add the VRRP to the OPT network

## Web02 Configuration
* Wire the device to the LAN network
* Once Logged in:
```
nmtui
ip address: 10.0.5.101
Gateway and DNS: 10.0.5.1
```
* Test with a ping to 8.8.8.8 and google.com

## Install httpd
* Continue to use web02
```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

* Create a basic index in /var/www/html
* Make sure web01 and web02 are distinct enough

## OPT Network
* In the vm settings add a 3rd network adapter and add the OPT network.
* Add the OPT network to ha1 and ha2

* On vyos1:
```
show interfaces
configure
set interfaces ethernet eth2 description "OPT"
set interfaces ethernet eth2 address 10.0.6.2/24
commit
save
show interfaces

configure
set nat source rule 20 description "OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20

set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
```

* Vyos 2:
```
show interfaces
configure
set interfaces ethernet eth2 description "OPT"
set interfaces ethernet eth2 address 10.0.6.3/24
commit
save
show interfaces

configure
set nat source rule 20 description "OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20

set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
```

