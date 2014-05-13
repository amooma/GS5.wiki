Konfiguration wie [Sipgate](https://github.com/amooma/GS5/wiki/Sipgate), jedoch mit Host sip.easybell.de.

# Gemeinschaft 5.1
## Privatkunden Tarife (Eine Rufnummer)
### Gateway Einstellungen

![](http://abload.de/img/03-02-201401-39-40vzoqi.jpg)

```
domain: sip.easybell.de
username: 0049TTTTTTTTTT
password: PPPPPPPPPPPPPP
auth_source: sip_gateway
auth_pattern: ^gatewayX$
number_source: sip_to_user
contact: +49TTTTTTTTTT
```
***Ersetzungen:***   
TTTTTTTTTT = Easybell-Telefonnummer mit Ortsvorwahl ohne Null, z.B 8932168 (für 08932168)   
PPPPPPPPPPPPPP = Easybell-Passwort   
X = Nummer des eingerichteten Gateways, z.B. ^gateway1$

**Wichtig: Gatewayeinstellung "contact" muss noch extra auf die Zielnummer gesetzt werden, da der Provider das Ziel nicht im Request mitschickt!**

### Gateway Parameter

![](http://abload.de/img/03-02-201401-42-167ur8c.jpg)

```
from-user: 0049TTTTTTTTTT
from-domain: sip.easybell.de
```

***Ersetzungen:***   
TTTTTTTTTT = Easybell-Telefonnummer mit Ortsvorwahl ohne Null, z.B 8932168 (für 08932168)

## Business Tarife (Rufnummernblock)
Diese Einstellungen sind mit "clip -no-screening" und einem 10er Rufnummernblock im Trunk-Modus getestet.

### Gateway Einstellungen
![](http://abload.de/img/easybell_gatewayshimn.png)

auth_pattern – Ziffer muss der ID des Trunk entsprechen. 
### Gateway Parameter
![](http://abload.de/img/easybell_gateway_paraz1yxd.png)
### Inbound Filter
![](http://abload.de/img/easybell_inboundjmz46.png)
### Outbound Filter
![](http://abload.de/img/easybell_outboundawk9w.png)
Eventuell gibt es einen einfacheren Weg die caller_id_name gleich der caller_id_number zu setzten.
