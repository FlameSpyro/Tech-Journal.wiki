# Lab 6-1 Static NAT
### Configuring a static NAT on router
```
Router(config)#interface fastEthernet 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#interface serial 0/0/0
Router(config-if)#ip nat outside
Router(config-if)#exit
```
* A static rule can be set by using:
`Router(config)#ip nat inside source static 10.0.0.2 50.0.0.1`


