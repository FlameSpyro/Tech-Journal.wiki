# Lab  6-2 NAT PAT
### Configure PAT
```
Router(config)#interface fastEthernet 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#interface serial 0/0/0
Router(config-if)#ip nat outside
Router(config-if)#exit
```
* Create a pool
`Router(config)#ip nat pool <name> x.0.0.x x.0.0.x netmask x.x.x.x`
* Access-list
`Router(config)#access-list 1 permit x.x.x.x x.x.x.x`
* Assign rule and access interface with nat
`Router(config)#ip nat inside source list 1 pool test overload`