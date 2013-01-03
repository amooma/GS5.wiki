## PBX-Network

Die Datei /opt/GS5/misc/freeswitch/scripts/ini/gateways.ini enthält die Konfiguration mit der Sie Ihre Telefonanlage z.B. mit einem externen SIP-Provider anschliessen können. Die Datei muss von Ihnen manuell angelegt werden. Nach einer Änderung müssen Sie FreeSWITCH mit _sudo /etc/init.d/freeswitch reload_ reloaden. 

### gateways.ini
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini

```
[profilname]
profile = gemeinschaft
username = 123456
password = ABCDEFG
proxy = sip.pbx-network.de
expire-seconds = 600
register = true
extension = {sip_h_P-Called-Party-ID}
```

##routes.ini:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini
```
[inbound]
^<sip:(%d+)@.+$         , +%1
```
