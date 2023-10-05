# Project 2 - Web Redundancy

## [Video Demonstration](https://drive.google.com/file/d/1NiE7FyAVHOF2RfKpVBU13rX064Eo4Zf_/view?usp=drive_link)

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

* Now for VRRP Rules
* On both vyos:
```
configure
set high-availability vrrp group OPT vrid 152
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '200'
set high-availability vrrp group OPT address 10.0.6.1/24
show high-availability vrrp
commit
save
```

## ha1 and ha2 setup
* To start you are going to nano /etc/netplan/tab button
* Enter the following:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.6.**11**/24
      gateway4: 10.0.6.1
      nameservers:
        addresses: [10.0.6.1, 8.8.8.8]
```
* Replace the bolded so that
  * ha1 = 10.0.6.11
  * ha2 = 10.0.6.12
* Once done run;
```
sudo netplan apply
```

## Keepalived
* Install on ha1 and ha2
```
sudo apt update
sudo apt install -y haproxy
sudo nano /etc/haproxy/haproxy.cfg
```
* Write the following at the bottom!
```
frontend web
   bind *:80
   option tcplog
   mode TCP
   default_backend serversback
backend serversback
   mode TCP
   balance round-robin
   option tcp-check
   server web01 10.0.5.100:80 check fall 3 rise 2
   server web02 10.0.5.101:80 check fall 3 rise 2
```

* Once done, restart haproxy, if any errors pop try rebooting the device
```
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
sudo apt update 
sudo apt install -y keepalived
sudo nano /etc/keepalived/keepalived.conf
```

* Enter the following (I recommend ssh):
```
# Define the script used to check if haproxy is still working
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
# Configuation for the virtual interface
vrrp_instance VI_1 {
    interface ens160
    state MASTER # set this to BACKUP on the other machine
    priority 200        # set this to 100 on the other machine
    virtual_router_id 51
    smtp_alert          # Activate email notifications
    authentication {
        auth_type AH
        auth_pass myPassw0rd      # Set this to some secret phrase
    }
    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
10.0.6.10/24
    }
    # Use the script above to check if we should fail over
    track_script {
        chk_haproxy
    }
}
```

* Restart device to prevent any weird errors:
```
sudo systemctl restart keepalived
sudo systemctl enable keepalived
reboot
```

## Port Forwarding
* On both vyos 1 and 2
```
set nat destination rule 10 translation address 10.0.6.10
```

# Conclusion
* By simply running `curl 10.0.17.102` using xubuntu-wan the page will change between web01s page and web02s page. I had an error with the load balancing that was fixed up in class that it properly runs which has been updated here. The video may be inaccurate npw because of it however. Everything else works as planned however.
