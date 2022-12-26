# Switch Konfiguration
> Kurzformen funktionieren unter Umständen nur im Packet-Tracer

## Benutzer und Hostname

```
>enable                                                      >en
#configure terminal                                          #conf t
(config)#hostname <hostname>                                 (c)#host <name>
(config)#username <user> password <pwd>                      (c)#user <user> pass <pwd>
(config)#service password-encryption                         (c)#se p
(schwacher Verschlüsselungs-Algorithmus)
```
oder besser md5-verschlüsselt:
```
(config)#username <user> privilege <0-15> secret <geheim>    (c)#user <user> pr <0-15> s <geheim>
```
> privilege 15 ist die höchste Privilegierungsstufe und lässt den User  
> bei der Anmeldung im privilegierten Modus starten.


## Konsolen

Console 0
```
(config)#line console 0                                      (c)#li co 0      
(config-line)#exec-timeout 0  (nur in Laborumgebung!!)       (c-line)#exec 0
(config-line)#history size <0-255>                           (c-line)#h s <0-255>
(config-line)#logging synchronous                            (c-line)#logg s
(config-line)#login local                                    (c-line)#logi l
```
vty 0 15
```
(config)#line vty 0 15                                       (c)#li v 0 15
(config-line)#  [alles wie in Console 0]
.
.
.
(config-line)#transport input ssh                            (c-line)#t i s 
(erlaubt nur ssh!)       
```

## SSH
> User muss angelegt und Hostname geändert worden sein!  
```
(config)#ip domain-name <domain.name>                         (c)#ip domain-n <d.name>
(config)#ip ssh version 2                                     (c)#ip ss v 2
(config)#crypto key generate rsa                              (c)#cr k g r
How many bits in the modulus [512]: <mindestens 1024>
```

## Spanning Tree

```
(config)#spanning-tree mode rapid-pvst                        (c)#sp m r
(pvst: per Vlan spanning-tree)
```

## Switchports

```
(config)#interface range fastEthernet <x>/<y-z>                (c)#in r f0/1-24
(config-if-range)#switchport mode access                       (c-if-range)#sw m a   
(wechselt vom Auto in den Access-Modus)
(config)#interface range gigabitEthernet <x>/<y-z>             (c)#in r g0/1-2
(config-if-range)#switchport mode trunk                        (c-if-range)#sw m t    
(Auto zu Trunk-Modus)
```
> Switchports im voreingestellten Auto-Modus sollten aus Sicherheitsgründen wie oben  
> fest konfiguriert werden, da ihr Modus sonst von außen durch einfaches Anschließen 
> eines Gerätes geändert werden kann!  

