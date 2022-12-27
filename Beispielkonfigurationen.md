# Redundantes Routing

- Routing
- HSRP (Hot Standby Routing Protocol)
- 2 Vlans
### Core Switch (3650 Multilayer)
```
hostname CS1

ip routing
no ip domain-lookup

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 12288
spanning-tree vlan 2 priority 16384

interface range GigabitEthernet1/0/1-2
 switchport mode trunk

interface Vlan1
 ip address 10.10.10.251 255.255.255.0
 standby 1 ip 10.10.10.254
 standby 1 priority 110
 standby 1 preempt

interface Vlan2
 mac-address 0002.4a42.ba01
 ip address 20.20.20.251 255.255.255.0
 standby 2 ip 20.20.20.254
 standby 2 preempt

line con 0
 history size 222
 exec-timeout 0 0
 logging synchronous
```
### Distribution Switch (3650)
```
hostname DS1

no ip domain-lookup

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 20480
spanning-tree vlan 2 priority 24576

interface range GigabitEthernet1/0/1-24
 switchport mode trunk

interface Vlan1
 no ip address
 shutdown

line con 0
 history size 222
 exec-timeout 0 0
 logging synchronous
```