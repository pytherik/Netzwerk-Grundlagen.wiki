# CLI Konfigurationsmodi

Die drei Hauptmodi
```
>_                User EXEC Mode
#_                Privilegierter EXEC-Modus
(config)#_        Globaler Konfigurationsmodus
```
weitere...
```
(config-if)#_     Schnittstellen-Konfigurationsmodus
(config-line)#_   Line-Konsolen-Konfigurationsmodus
usw.
```
### Hilfe zu möglichen Befehlen

Alle Befehle des aktiven Modus' auflisten
```
>?
#?
(config)#?
```
mögliche Vervollständigung eines Kommandos anzeigen
```
#show ip ?
  access-lists  List access lists
  arp           IP ARP table
  dhcp          Show items in the DHCP database
  interface     IP interface status and configuration
  ssh           Information on SSH

#show i?
interfaces ip
```

# Show

```
#show running-config                                        #sh r
#show startup-config                                        #sh sta
```

# Speichern der running-config
```
#copy running-config startup-config                         #w(rite)
```

# TFTP-Server (Trivial File Transfer Protocol)

> Um mit anderen Geräten kommunizieren zu können, muss vlan1 eine IP-Adresse haben  
> und hochgefahren sein!

Beispiel Speichern der config.txt Datei
```
#copy flash: tftp:
Source filename []? config.txt
Address or name of remote host []? <server-ip-address>
Destination filename [config.txt]? <filename-bak>
```
Andersrum kann die Datei zurückgeholt werden oder auch ein anderes OS aufgespielt werden.
