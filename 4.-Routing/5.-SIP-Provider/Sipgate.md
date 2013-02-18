# Gemeinschaft 5.0

Die Datei /opt/GS5/misc/freeswitch/scripts/ini/gateways.ini enthält die Konfiguration mit der Sie Ihre Telefonanlage z.B. mit einem externen SIP-Provider anschliessen können. Die Datei muss von Ihnen manuell angelegt werden. Nach einer Änderung müssen Sie FreeSWITCH mit _sudo /etc/init.d/freeswitch reload_ reloaden. 

### sipgate.de:
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini
```
[sipgate_1234567]
profile = gemeinschaft
name = sipgate
username = 1234567
password = AB1CDE
proxy = sipgate.de
register = true
extension = +4930123456
```

### sipgate.com
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini
```
[sipgate_1234500e0]
profile = gemeinschaft
name = sipgate
username = 1234500e0
password = A1BCDE
proxy = sipgate.com
register = true
extension = +15551234567
```


### sipgate trunk
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini
```
[sipgate_1234500e0]
profile = gemeinschaft
name = sipgate-trunk
username = 1234500e0
password = XXXYYY
proxy = sipconnect.sipgate.de
from-user = 1234500e0
from-domain = sipconnect.sipgate.de
register = true
expire-seconds = 600
ping = 25
extension = {sip_to_user}
```

##routes.ini:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini
```
[outbound]
^%+49(%d+)$               , class=gateway, endpoint=sipgate_1234567, 0%1
^%+(%d+)$                 , class=gateway, endpoint=sipgate_1234567, 00%1
```

# Gemeinschaft 5.1

### Gateway Konfiguration
![Gateway Sipgate](http://65.23.153.46/gemeinschaft/gs51_gw_sipgate.png)

### Eingehende Route
![Inbound Sipgate](http://65.23.153.46/gemeinschaft/gs51_inbound_sipgate.png)

### Ausgehende Route
![Outbound Sipgate](http://65.23.153.46/gemeinschaft/gs51_outbound_sipgate.png)
