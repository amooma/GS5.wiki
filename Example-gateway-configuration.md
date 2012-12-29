## gateways.ini
### sipgate.com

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

### sipgate.de:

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

##routes.ini:
Der komplette Pfad:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini
```
[outbound]
^%+49(%d+)$               , class=gateway, endpoint=sipgate_1234567, 0%1
^%+(%d+)$                 , class=gateway, endpoint=sipgate_1234567, 00%1
```