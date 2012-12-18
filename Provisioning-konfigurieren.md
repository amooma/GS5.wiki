## Provisioning
Damit ein Telefon von Gemeinschaft automatisch provisioniert wird, muss es sich beim Gemeinschaft Server die Konfiguration downloaden. Dazu gibt es folgende Möglichkeiten:

1. Manuell die Provisioning-URL in das Telefon eintragen: `https://<IP-Adresse>/settings-{mac}` wobei `<IP-Adresse>` durch die IPv4 Adresse der Gemeinschaft Anlage ersetzt wird. Den Anhang {mac} bitte nicht verändern. Das Telefon wird sich nach dem nächsten Neustart die Konfiguration vom Gemeinschaft Server downloaden.

2. Den DHCP-Server in Gemeinschaft aktivieren, sofern kein anderer im Netz vorhanden ist:
 * als gsmaster einloggen und mittels `sudo su -` zum root-Benutzer wechseln
 * in der Beispieldatei /etc/dnsmasq.d/gemeinschaft_full.conf die Einträge entsprechend einkommentieren und die IP-Adressen den lokalen Gegebenheiten anpassen
 * sofern Gemeinschaft auch als lokaler DNS-Server genutzt werden soll in /etc/dnsmasq.d/gemeinschaft_simple.conf den Eintrag `port=0` auskommentieren
 * dnsmasq neu starten mittels `/etc/init.d/dnsmasq restart`
 * in Gemeinschaft über die Weboberfläche registrierte Telefone erhalten nun per DHCP neben der IP-Adresse auch die Information wie sie ihre Konfiguration von Gemeinschaft laden können

3. Den eigenen und bereits vorhandenen DHCP-Server benutzen. Bitte lesen Sie dazu die Dokumentation Ihres DHCP-Servers und übertragen Sie die notwendigen Werte aus Punkt 2.