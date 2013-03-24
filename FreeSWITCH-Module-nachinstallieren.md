Aus Platzgründen sind nicht alle FreeSWITCH Module installiert bzw. auch nicht aktiviert.
Fehlende Module können leicht mittels Debian Paketmanager `aptitude` oder `apt-get` nachinstalliert werden.

Eine Übersicht der vorhandenen Module gibt der Befehl `sudo aptitude search freeswitch-mod`, installiert wird es mit `sudo aptitude freeswitch-mod-<MODULNAME>`.

### Aktivieren eines Moduls
Sofern das Modul installiert ist muss Gemeinschaft ggf. noch konfiguriert werden, damit das Modul auch beim Starten automatisch geladen wird.
Dazu wird in der Datei /etc/freeswitch/freeswitch.xml ein entsprechender Eintrag benötigt.

1. Suchen nach dem Bereich `<configuration name="modules.conf" description="Modules">`.
2. Dort stehen die zu ladenden Module. In gleicher Weise muss eine neue Zeile für das nachinstallierte Modul eingefügt werden.
3. Ggf. erfordert das Modul weitere Konfigurationen. Dazu lesen Sie bitte die jeweilige Wiki-Seite für das entsprechende Modul unter http://wiki.freeswitch.org/. Sollte das Modul z.B. eine eigene Konfigurationsdatei benötigen, so muss in der Datei freeswitch.xml eine entsprechende Sektion hinzugefügt werden (analog dazu wie oben benannt für die Datei `modules.conf`).