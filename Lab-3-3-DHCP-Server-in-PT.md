# Lab 3-3 DHCP Server in PT
## How to create pools
* Within your DHCP server go to services/dhcp
* Switch it on
* Fill out the respective information for each vlan

***

## Using serverPool
* This ain't going anywhere so its best to use it for vlan 1
* Leave the DNS blank
* For starting IP, best to start it at 20, 50, or 100
* Ensure the subnet mask is correct!
* Try and get max users close to the host number
* Leave TFTP blank

***

## IP helper
```
Go to the connected server
enable & config t
interface vlan #
ip helper-address x.x.x.x (DHCP ip)
```

***

## Issues
* Getting DHCP to get to spread to the other switches properly