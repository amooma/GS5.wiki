Getestet mit GS5.2 Beta3

Der Service **mon_ami** (MonAMI - Asterisk Manger Interface Emulator (mon_AMI (geschrieben in Python)) muss gestartet sein. 
Installiert wird das System-Add-On mittels "sudo gs-addon install mon-ami", deinstalliert mit "sudo gs-addon remove mon-ami".
Für einen Test kann man den Service mittels "Service mon_ami start" ausführen.

Dann benötigt man noch eine TAPI für Asterisk.

Ein User berichtet das er die kommerzielle Software von www.xtelsio.de verwendet (30 Tage kostenlos). 
(Das es hier keine anderen Erfahrungsberichte über OpenSource TAPI Varianten gibt, sollte der Verweis hier drinbleiben.)
Diese Software wie beschrieben installieren.
Bei der Konfiguration der "xtelsio TAPI for Asterisk" beim Punkt _Asterisk Server_ unter _Verbindung_ den Server Typ "Asterisk Manager Proxy" und bei Authentifizierung "-" auswählen. 

Das war alles.

Die Logdatei des **MonAMI Asterisk Manger Interface Emulator** befindet sich hier:  `/var/log/mon-ami/`

Siehe auch: 

* [http://das-asterisk-buch.de/1.6/asterisk-manager-api.html](http://das-asterisk-buch.de/1.6/asterisk-manager-api.html)
* [https://github.com/amooma/GS5/wiki/System-Add-Ons](https://github.com/amooma/GS5/wiki/System-Add-Ons)
* [https://github.com/amooma/GS5/tree/master/misc/mon_ami](https://github.com/amooma/GS5/tree/master/misc/mon_ami)