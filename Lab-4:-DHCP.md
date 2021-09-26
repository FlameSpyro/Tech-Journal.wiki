# **Summary**
Using software called PuTTY and connecting using DHCP-eric as an SSH. We are able to connect to our DHCP machine and mess around with it which is the lab. 

* Using vi /etc/dhcp/dhcpd/dhcpd.conf we are able to type special commands to set up our DHCP
*:x saves and quits
* Entering default-lease-time NUMBER; and max-lease-time NUMBER; with the number being replaced by seconds will change those settings properly
* Changing the firewall to allow DHCP involved the command firewall-cmd --list-all
* **Important: Add a --permanent flag at the end to save entry after a reboot**
* After all information was entered change WKS01 to dynamic ipv4 to connect

# **Terms**
1. Transaction ID: A random number chosen by the client, used by the client and server to connect messages and responses between a client and server.
2. Hops: The maximum number of routers a DHCP broadcast can travel
3. Relay Agent: Any host that forwards DHCP packets between clients and servers


