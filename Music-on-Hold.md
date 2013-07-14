Music on Hold wird bei FreeSwitch über .wav-Dateien bereit gestellt. Der Standard-Ort für die Dateien (mit niedriger Bitrate) ist
```
/opt/freeswitch/sounds/music/8000

(Quelle: /etc/freeswitch/freeswitch.xml, Schlüssel moh)
```
Wenn man sich diesen Ordner anschaut, enthält er im Auslieferungszustand 4 Dateien, von denen standardmäßig die erste abgespielt wird:
```
-rw-r--r-- 1 root root 6104850 Apr 15  2009 danza-espanola-op-37-h-142-xii-arabesca.wav
-rw-r--r-- 1 root root 4207128 Apr 15  2009 partita-no-3-in-e-major-bwv-1006-1-preludio.wav
-rw-r--r-- 1 root root 2339130 Apr 15  2009 ponce-preludio-in-e-major.wav
-rw-r--r-- 1 root root 6409496 Apr 15  2009 suite-espanola-op-47-leyenda.wav
```
Mittels scp können weitere Dateien hochgeladen und in diesen Ordern verschoben werden. Beispiel:
```
scp <Vollständiger Pfad der lokalen Datei> gsmaster@<IP oder Domainname des GS5>:<Zielpfad ohne Dateiname>
```

Um eine bestimme MOH-Auswahl zu treffen, gibt es GS5 die variable "hold_music" (zu sehen in /gs_parameters unter dialplan > variables). Diesen Wert aber bitte NICHT überschreiben. Es gibt einen besseren Ort: Im aktiven Gateway einfach einen Extra-Parameter anlegen:
```
Name: hold_music
Value: <der Name der .wav-Datei>
Class: String
```
###Wichtig
Danach mit folgendem Behel den FreeSwitch neu starten:
```
sudo /etc/init.d/freeswitch restart
```

