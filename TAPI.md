Getestet mit GS5.2 Beta3

Der Service **mon_ami** (MonAMI Asterisk Manger Interface Emulator) muss gestartet sein. Dafür gibt es auch eine Funktion mittels gs-addon, zu der ich allerdings derzeit nichts sagen kann.
Für einen Test kann man den Service mittels "Service mon_ami start" ausführen.

Dann benötigt man noch eine TAPI für Asterisk. Ich verwende die Software von www.xtelsio.de. Diese wie beschrieben installieren.

Bei der Konfiguration des Asterisk Server unter dem Punkt Verbindung den Server Typ "Asterisk Manager Proxy" und bei Authentifizierung "-" auswählen. 

Das war alles.