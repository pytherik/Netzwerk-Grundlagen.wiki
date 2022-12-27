# Redundantes Routing

- Routing
- HSRP (Hot Standby Routing Protocol)
- 2 Vlans
### Core Switch (3650 Multilayer)
```
CS1#sh ru 
Building configuration...

Current configuration : 2275 bytes
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname CS1
no ip cef
ip routing
no ipv6 cef
no ip domain-lookup

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 12288
spanning-tree vlan 2 priority 16384

interface GigabitEthernet1/0/1
 switchport mode trunk
.
.
interface GigabitEthernet1/0/24
 switchport mode trunk

interface GigabitEthernet1/1/1
.
.
interface GigabitEthernet1/1/4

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

ip classless
ip flow-export version 9

line con 0
 history size 222
 exec-timeout 0 0
 logging synchronous
```
### Distribution Switch (3650)
```
DS1#sh ru
Building configuration...

Current configuration : 2047 bytes

version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname DS1
no ip cef
no ipv6 cef
no ip domain-lookup

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 20480
spanning-tree vlan 2 priority 24576

interface GigabitEthernet1/0/1
 switchport mode trunk
.
.
interface GigabitEthernet1/0/24
 switchport mode trunk

interface GigabitEthernet1/1/1
.
.

interface GigabitEthernet1/1/4

interface Vlan1
 no ip address
 shutdown

ip classless

ip flow-export version 9

line con 0
 history size 222
 exec-timeout 0 0
 logging synchronous
```