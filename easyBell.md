Konfiguration wie [Sipgate](https://github.com/amooma/GS5/wiki/Sipgate), jedoch mit Host sip.easybell.de.

# Gemeinschaft 5.1

### Gateway Konfiguration
```
domain: sip.easybell.de
username: 0049TTTTTTTTTT
password: PPPPPPPPPPPPPP
auth_source: sip_gateway
auth_pattern: ^gatewayX$
number_source: sip_to_user
```
Ersetzungen:

TTTTTTTTTT = Easybell-Telefonnummer mit Ortsvorwahl

PPPPPPPPPPPPPP = Easybell-Passwort

X = Nummer des eingerichteten Gateways, z.B. ^gateway1$

Wichtig! Gatewayeinstellung "contact" muss noch extra auf die Zielnummer gesetzt werden, da der Provider das Ziel nicht im Request mitschickt!