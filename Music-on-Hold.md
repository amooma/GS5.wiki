Music on Hold wird bei FreeSwitch über .wav-Dateien bereit gestellt. Der Ort für die Dateien (mit niedriger Bitrate) ist
```
/opt/freeswitch/sounds/music/8000

(Quelle: /etc/freeswitch/freeswitch.xml, Schlüssel moh)
```
Wenn man sich diesen Ordner anschaut, enthält er im Auslieferungszustand 4 Dateien, die zufällig* abgespielt werden:
```
-rw-r--r-- 1 root root 6104850 Apr 15  2009 danza-espanola-op-37-h-142-xii-arabesca.wav
-rw-r--r-- 1 root root 4207128 Apr 15  2009 partita-no-3-in-e-major-bwv-1006-1-preludio.wav
-rw-r--r-- 1 root root 2339130 Apr 15  2009 ponce-preludio-in-e-major.wav
-rw-r--r-- 1 root root 6409496 Apr 15  2009 suite-espanola-op-47-leyenda.wav
```
*Das ist in der freeswitch.xml über folgenden node voreingestellt;
`
<param name="shuffle" value="true"/> 
`

Derzeit gibt es in GS 5.1 keine Upload-GUI. Mittels scp können aber weitere Dateien hochgeladen und in diesen Ordern verschoben werden. Beispiel:
```
scp <Vollständiger Pfad der lokalen Datei> gsmaster@<IP oder Domainname des GS5>:<Zielpfad ohne Dateiname>
```
###Wichtig
Danach mit folgendem Behel den FreeSwitch neu starten:
```
sudo /etc/init.d/freeswitch restart
```