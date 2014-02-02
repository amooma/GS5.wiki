Konfiguration wie [Sipgate](https://github.com/amooma/GS5/wiki/Sipgate), jedoch mit Host sip.easybell.de.

# Gemeinschaft 5.1

### Gateway Einstellungen

![](http://img258.imagevenue.com/aAfkjfp01fo1i-26115/loc85/302020853_03_02_201401_39_40_122_85lo.jpg)

```
domain: sip.easybell.de
username: 0049TTTTTTTTTT
password: PPPPPPPPPPPPPP
auth_source: sip_gateway
auth_pattern: ^gatewayX$
number_source: sip_to_user
contact: +49TTTTTTTTTT
```

### Gateway Parameter

![](http://img105.imagevenue.com/aAfkjfp01fo1i-12154/loc154/302022550_03_02_201401_42_16_122_154lo.jpg)

```
from-user: 0049TTTTTTTTTT
from-domain: sip.easybell.de
```

Ersetzungen:

TTTTTTTTTT = Easybell-Telefonnummer mit Ortsvorwahl ohne Null, z.B 8932168 (für 08932168)

PPPPPPPPPPPPPP = Easybell-Passwort

X = Nummer des eingerichteten Gateways, z.B. ^gateway1$

Wichtig! Gatewayeinstellung "contact" muss noch extra auf die Zielnummer gesetzt werden, da der Provider das Ziel nicht im Request mitschickt!