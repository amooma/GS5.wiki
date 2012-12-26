# Rufnummern in Gemeinschaft 5

Gemeinschaft 5 erlaubt es einem Ziel (SIP-Account, Konferenzraum, Fax, etc.) beliebig viele Rufnummern zuzuteilen.
Dies fuehrt zu dem kompletten Verzicht auf das Konzept von Durchwahlen, wie sie z.B. noch in der Version 3 ueblicher weise verwendet wurden.
GS5 ist weiterhin darauf ausgelegt e164 Rufnummern mit einem vorangestellten Pluszeichen zu verwenden (z.B. +17725550100).

Ein angeschlossenes Gateway sollte daher die Rufnummern wie auch die Caller-ID Nummer in diesem Format uebergeben und erwarten. Sollte dies nicht moeglich sein, koennen entsprechende Anpassungen auch in routes.ini vorgenommen werden.

Ein SIP-Account wird in den meisten Faellen daher mindestens zwei Rufnummern zugrordnet haben:
(z.B. 100, +49301234100).
Das Gateway wird den Account unter der +49301234100 erreichen, die Kollegen im Haus meist ueber die 100.

Zur Verdeutlichung geben wir dem SIP-Account in unserem Beispiel noch eine weitere Rufnummer aus einem fuer [fiktiven Rufnummern](http://en.wikipedia.org/wiki/555_telephone_number) reservieten bereich: +17725550100
 
Folgendes Beispiel in routes.ini sorgt nun dafuer, dass die richtige Rufnummer automatisch als Caller-ID fuer das richtige Gateway verwendet wird:


[outbound]

^%+(49%d+)$ , class=gateway, endpoint=gateway_de, +%1

^%+(%d+)$   , class=gateway, endpoint=gateway_us, +%1


[outbound_cid_number]

^(%+49%d+)$, class=gateway, endpoint=gateway_de, %1

^(%+1%d+)$ , class=gateway, endpoint=gateway_us, %1

