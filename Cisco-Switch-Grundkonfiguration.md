# Switch Konfiguration

## Benutzer und Hostname

```
>enable
#configure terminal
(config)#hostname <hostname>
(config)#username <user> password <pwd>
(config)#service password-encryption (schwacher Verschlüsselungs-Algorithmus)
```
oder besser md5-verschlüsselt:
```
(config)#username <user> privilege <1-15> secret <geheim>
```
> privilege 15 ist die höchste Privilegierungsstufe und lässt den User  
> bei der Anmeldung im privilegierten Modus starten.


## Konsolen

Console 0
```
(config)#line console 0
(config-line)#exec-timeout 0  (nur in Laborumgebung!!)
(config-line)#history size 222
(config-line)#logging synchronous
(config-line)#login local
```
vty 0 15
```
(config)#line vty 0 15
(config-line)#  [alles wie in Console 0]
.
.
.
(config-line)#transport input ssh  (erlaubt nur ssh!)
```

## SSH
> User muss angelegt und Hostname geändert worden sein!  
```
(config)#ip domain-name <domain.name>
(config)#ip ssh version 2
(config)#crypto key generate rsa
How many bits in the modulus [512]: <mindestens 1024>
```

## Spanning Tree

```
(config)#spanning-tree mode rapid-pvst (pvst: per Vlan spanning-tree)
```

## Switchports

```
(config)#interface range fastEthernet <x>/<y-z>
(config-if-range)#switchport mode access   (wechselt vom Auto in den Access-Modus)
(config-if-range)#interface range gigabitEthernet <x>/<y-z>
(config-if-range)#switchport mode trunk    (Auto zu Trunk-Modus)
```
> Switchports im voreingestellten Auto-Modus sollten aus Sicherheitsgründen wie oben  
> fest konfiguriert werden, da ihr Modus sonst von außen durch einfaches Anschließen 
> eines Gerätes geändert werden kann!  

