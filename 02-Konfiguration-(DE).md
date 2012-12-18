Die Einrichtung der Geräte, Rufnummern etc. über die Weboberfläche sollte zunächst soweit selbsterklärend sein.


## Provisioning
Um ein Telefon automatisch zu konfigurieren (=provisionieren) gibt es verschiedene Möglichkeiten:

1. Manuell die Provisioning-URL in das Telefon eintragen: `https://<IP-Adresse>/settings-{mac}` wobei `<IP-Adresse>` durch die IPv4 Adresse der Gemeinschaft Anlage ersetzt wird. Den Anhang {mac} bitte nicht verändern oder alternativ die MAC-Adresse des Telefons anhängen (ist für jedes Gerät einmalig/eindeutig und somit immer verschieden!)

2. Den DHCP-Server in Gemeinschaft aktivieren, sofern kein anderer vorhanden ist:
 * als gsmaster einloggen und mittels `sudo su -` zum root-Benutzer wechseln
 * in der Beispieldatei /etc/dnsmasq.d/gemeinschaft_full.conf die Einträge entsprechend einkommentieren und die IP-Adressen den lokalen Gegebenheiten anpassen
 * sofern Gemeinschaft auch als lokaler DNS-Server genutzt werden soll in /etc/dnsmasq.d/gemeinschaft_simple.conf den Eintrag `port=0` auskommentieren
 * dnsmasq neu starten mittels `/etc/init.d/dnsmasq restart`
 * in Gemeinschaft über die Weboberfläche registrierte Telefone erhalten nun per DHCP neben der IP-Adresse auch die Information wie sie ihre Konfiguration von Gemeinschaft laden können

3. Die SIP-Zugangsdaten aus der Weboberfläche manuell in das Telefon eintragen. Tastenbelegungen etc. können dann nicht über Gemeinschaft verwaltet werden.