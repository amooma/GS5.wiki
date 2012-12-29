# Rufnummern in Gemeinschaft 5

Gemeinschaft 5 erlaubt es einem Ziel (SIP-Account, Konferenzraum, Fax, etc.) beliebig viele Rufnummern zuzuteilen. Es gibt einen kompletten Verzicht auf das Konzept von Durchwahlen, wie sie z.B. noch in der Version 3 verwendet wurden. GS5 ist darauf ausgelegt [E.164 Rufnummern](http://de.wikipedia.org/wiki/E.164) mit einem vorangestellten Pluszeichen zu verwenden (z.B. +17725550100).

# Beispiel

Wenn ein SIP-Account über die Rufnummer 030-12345-67 von aussen und der 67 von intern erreichbar sein soll, dann muss die Nummer +49301234567 und 67 als zugeordnete Nummer eingetragen werden.

![Rufnummernbeispiel](https://raw.github.com/wiki/amooma/GS5/assets/screenshots/rufnummern-beispiel.png)

# Gateway

Ein angeschlossenes (Media)-Gateway muss daher die Rufnummern wie auch die Caller-ID Nummer in diesem Format übergeben und erwarten (also entweder 67 oder +49301234567). Sollte dies nicht möglich sein, können entsprechende Anpassungen auch in der Datei routes.ini vorgenommen werden.

Ein SIP-Account wird in den meisten Fällen daher mindestens zwei Rufnummern zugrordnet haben:
(z.B. 100, +49301234100). Das Gateway wird den Account unter der +49301234100 erreichen, die Kollegen im Haus meist über die 100.

Zur Verdeutlichung geben wir dem SIP-Account in unserem Beispiel noch eine weitere Rufnummer aus einem für [fiktiven Rufnummern](http://en.wikipedia.org/wiki/555_telephone_number) reservieten bereich: +17725550100
 
Folgendes Beispiel in routes.ini sorgt nun dafuer, dass die richtige Rufnummer automatisch als Caller-ID fuer das richtige Gateway verwendet wird:

```
[outbound]
^%+(49%d+)$ , class=gateway, endpoint=gateway_de, +%1
^%+(%d+)$   , class=gateway, endpoint=gateway_us, +%1

[outbound_cid_number]
^(%+49%d+)$, class=gateway, endpoint=gateway_de, %1
^(%+1%d+)$ , class=gateway, endpoint=gateway_us, %1
```