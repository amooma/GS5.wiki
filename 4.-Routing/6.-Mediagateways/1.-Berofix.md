## gateways.ini

Die Datei /opt/GS5/misc/freeswitch/scripts/ini/gateways.ini enthält die Konfiguration mit der Sie Ihre Telefonanlage mit dem Berofix Gateway verbinden können. Die Datei muss von Ihnen manuell angelegt werden. Nach einer Änderung müssen Sie FreeSWITCH mit _sudo /etc/init.d/freeswitch reload_ reloaden. 

### Freeswitch Gateway-Konfig für berofix Gateway

```
[gateway1]
profile = gemeinschaft
name = gateway1
realm = gemeinschaft
extension = {sip_to_user}
proxy = IP.Adresse.der.berofix 
expire-seconds = 600
register = false
caller-id-in-from = true
```

##routes.ini:
/opt/GS5/misc/freeswitch/scripts/ini/routes.ini

```
[prerouting]
; ... hier stehen die Steuercodes der Anlage ...

; für internationale Gespräche
^000(%d+)$              , +%1
; für nationale Gespräche und Mobilfunk
^00(%d+)$               , +49%1
; für Ortsgespräche im Ortsnetz Braunschweig (Vorwahl 0531)
^0(%d+)$                , +49531%1

[outbound]
^%+49(%d+)$             , class=gateway, endpoint=gateway1, 0%1
^%+(%d+)$               , class=gateway, endpoint=gateway1, 00%1

[inbound]
; die angerufene Nummer kommt von der Berofix ohne Landes- oder Ortsnetzvorwahl, also kann für
; Braunschweig konstant "+49531" vorangestellt werden.
^(%d+)$                  , +49531%1

[inbound_cid_number]
; eingehende internationale Gespräche
^00(%d+)$               , +%1
; eingehende sonstige Gespräche
^0(%d+)$                , +49%1
```

## Dialplan im Berofix Gateway
Im Berofix-Gateway muss unter "SIP" nur die IP-Adresse der GS5 eingegeben werden. Username und Passwort sind nicht erforderlich. Die Registrierung bleibt deaktiviert. 
```
Line    FromTech        ToTech  FromID  ToId    Orig.Dest       New Dest        Orig.Source     New Source
1       SIP             ISDN    p:GS5   g:ISDN  (.*)            \1              (.*)            \1
2       ISDN            SIP     g:ISDN  p:GS5   (.*)            \1              (.*)            \1
```