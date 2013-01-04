# Zeitabhängige Routen
```
[outbound]
; 2200-2359 Uhr
^%+49(%d+)$ , class=gateway, endpoint=gateway1, time=^2[2-3], 0%1

; Montag-Freitag
^%+49(%d+)$ , class=gateway, endpoint=gateway1, date=[1-5]$, 0%1
```
Datum: **YYMMDDW** (W: 0=Sonntag..6=Samstag), Zeit: **HHMMSS** 