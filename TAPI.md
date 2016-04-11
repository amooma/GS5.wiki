Getestet mit GS5.2 Beta3

Der Service **mon_ami** (MonAMI - Asterisk Manger Interface Emulator (mon_AMI (geschrieben in Python)) muss gestartet sein. 
Installiert wird das System-Add-On mittels `sudo gs-addon install mon-ami`, deinstalliert mit `sudo gs-addon remove mon-ami`.
Für einen Test kann man den Service mittels `sudo service mon_ami start` ausführen (nach der Installation wird der Dienst automatisch gestartet).

Die Installation läuft folgendermaßen ab:

    sudo gs-addon install mon-ami
    [sudo] password for gsmaster:
    ***    ------------------------------------------------------------------
    ***     GEMEINSCHAFT SYSTEM ADD-ON MANAGEMENT v1.1.0
    ***     Base System Build: #1303251159
    ***    ------------------------------------------------------------------
    
    Starting installation of add-on 'mon-ami' version 1.0.0 ...
    
    update-rc.d: using dependency based boot sequencing
    [ ok ] Starting MonAMI Asterisk Manger Interface Emulator: mon_ami.
    
    
    ***    ------------------------------------------------------------------
    ***     Add-on 'mon-ami' was INSTALLED SUCCESSFULLY!
    ***    ------------------------------------------------------------------

Dann benötigt man noch eine TAPI für Asterisk.

Ein User berichtet das er die kommerzielle Software von www.xtelsio.de verwendet (30 Tage kostenlos). 
(Das es hier keine anderen Erfahrungsberichte über OpenSource TAPI Varianten gibt, sollte der Verweis hier drinbleiben.)
Diese Software wie beschrieben installieren.
Bei der Konfiguration der "xtelsio TAPI for Asterisk" beim Punkt _Asterisk Server_ unter _Verbindung_ den Server Typ "Asterisk Manager Proxy" und bei Authentifizierung "-" auswählen. 

Das war alles.

### Debugging

Production images use lower debugging and logging settings to avoid too big logfiles. Additionally only static Ruby assets are used, dynamic creation is turned off for performance reasons. You may use command gs-change-state.sh to switch between development and production logging/debugging settings. The script will change settings for:

    Gemeinschaft Ruby/Rails scripts
    monAMI
    Apache2 Passenger
    FreeSwitch
    Cron

Die Logdatei des **MonAMI Asterisk Manger Interface Emulator** befindet sich hier:  `/var/log/mon-ami/`

Siehe auch: 

* [http://das-asterisk-buch.de/1.6/asterisk-manager-api.html](http://das-asterisk-buch.de/1.6/asterisk-manager-api.html)
* [https://github.com/amooma/GS5/wiki/System-Add-Ons](https://github.com/amooma/GS5/wiki/System-Add-Ons)
* [https://github.com/amooma/GS5/tree/master/misc/mon_ami](https://github.com/amooma/GS5/tree/master/misc/mon_ami)
* [https://github.com/amooma/GS5/wiki/Fehlersuche---Troubleshooting---Debugging](https://github.com/amooma/GS5/wiki/Fehlersuche---Troubleshooting---Debugging)