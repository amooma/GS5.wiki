Seit Gemeinschaft Version 5.1 ist es möglich das System in den Auslieferungszustand zurückzusetzen.
Eine Neuinstallation von CD ist damit nicht mehr notwendig.

* Einloggen als Benutzer `gsmaster`
* Der Befehl `sudo gs-update --factory-reset` startet nach einer Sicherheitsabfrage den Factory Reset, es wird automatisch neu gebootet.
* Sowohl GS5 als auch die Systemumgebung werden auf Werkseinstellungen zurückgesetzt
* Selbst vorgenommene Änderungen, die an Systemdateien vorgenommen worden sind, die von Gemeinschaft stammen, werden überschrieben. Andere Änderungen, die nicht Teil von Gemeinschaft bzw. der Systemumgebung sind, bleiben von dem Reset unberührt!

### Zurücksetzen der Systemumgebung
Die Systemumgebung kann auch alleine/separat zurückgesetzt werden. Dafür gibt es den Befehl `sudo gse-update --factory-reset`. Hiernach ist kein Neustart notwendig (aber ratsam, zumindest sollten die Dienste wie Apache und Freeswitch neu gestartet werden).

### Zurücksetzen einzelner Systemdateien
Für den Fall, dass man sich eine Systemdatei, die von Gemeinschaft mitgeliefert wurde, zerschossen hat, kann man diese auch separat in den Auslieferungszustand zurücksetzen. Dafür gibt es den Befehl `sudo gse-update --recover <Datei>`, welcher die Datei anschließend (ohne nochmalige Rückfrage!) zurücksetzt, sofern diese Teil der Gemeinschaft Systemumgebung ist.