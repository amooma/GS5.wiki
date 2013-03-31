Die Datei /opt/GS5/misc/freeswitch/scripts/ini/gateways.ini enthält die Konfiguration mit der Sie Ihre Telefonanlage z.B. mit einem externen SIP-Provider anschliessen können. Die Datei muss von Ihnen manuell angelegt werden. Nach einer Änderung müssen Sie FreeSWITCH mit _sudo /etc/init.d/freeswitch reload_ reloaden. 

### gateways.ini
/opt/GS5/misc/freeswitch/scripts/ini/gateways.ini

```
[gateway1]
profile = gemeinschaft
username = ?????
password = ?????
proxy = ??????
expire-seconds = 600
register = true
extension = {sip_to_user}
caller-id-in-from = true
```

##routes.ini:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini
```
[outbound]
^%+49(%d+)$             , 0%1
```

# Gemeinschaft 5.1

### Gateway Konfiguration
```
domain: voip.dus.net
username: 00038xxxxx
password: xxxxx
auth_source: sip_gateway
auth_pattern: ^gatewayX
number_source: sip_to_user
```

### Eingehende Route
```
Table: inbound
Name: replace dus.net user_id with phone number
Endpoint: phone number
```


####Liste Routen-Elemente

```
1.
Var in: destination_number
Var out: destination_number
Pattern: ^00038xxxxx$
Replacement: +49xxxxx
```

```
2.
Var in: caller_id_number
Var out: caller_id_number
Pattern: ^00038xxxxx$
Replacement: +49xxxxx
```


Die jeweiligen X mit den Dus.net Userdaten bzw. der Telefonnummber ersetzen
