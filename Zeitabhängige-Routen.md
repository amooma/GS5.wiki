# Zeitabhängige Routen

## Gemeinschaft 5.0
```
[outbound]
; 2200-2359 Uhr
^%+49(%d+)$ , class=gateway, endpoint=gateway1, time=^2[2-3], 0%1

; Montag-Freitag
^%+49(%d+)$ , class=gateway, endpoint=gateway1, date=[1-5]$, 0%1

[inbound]
^%+49301234567$ , time=^0[9] , +49307654321 
^%+49301234567$ , time=^0[8] , f-vmleave-+49301234567
```
Datum: **YYMMDDW** (W: 0=Sonntag..6=Samstag), Zeit: **HHMMSS** 

## Gemeinschaft 5.1
![Inbound Time](http://65.23.153.46/gemeinschaft/gs51_inbound_time_sipgate.png)
Datum: **YYMMDDW** (W: 0=Sonntag..6=Samstag), Zeit: **HHMMSS**