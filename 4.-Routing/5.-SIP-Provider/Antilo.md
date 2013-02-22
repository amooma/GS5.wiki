**Wer kann uns helfen hier die richtigen Daten einzutragen?**

Die Datei /opt/GS5/misc/freeswitch/scripts/ini/gateways.ini enthält die Konfiguration mit der Sie Ihre Telefonanlage z.B. mit einem externen SIP-Provider anschliessen können. Die Datei muss von Ihnen manuell angelegt werden. Nach einer Änderung müssen Sie FreeSWITCH mit _sudo /etc/init.d/freeswitch reload_ reloaden. 

### gateways.ini
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini

```
[gateway1]
profile = gemeinschaft
username = 
password = 
proxy = gate.ngn        (oder sip.antilo.de von extern)
expire-seconds = 600
register = false
extension = {sip_to_user}
caller-id-in-from = true
```

##routes.ini:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini
```
[outbound]
^%+49(%d+)$             , 0%1
```
