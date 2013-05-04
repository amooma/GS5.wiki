Seit Gemeinschaft Version 5.1 ist es möglich über die Linux Konsole weitere optionale Systembestandteile nachzuinstallieren, sogenannte System Add-Ons.

* Login als Benutzer `gsmaster`.
* Der Befehl `sudo gs-addon list` zeigt eine Liste der verfügbaren Add-Ons an.

`````
gsmaster@gs5:~$ sudo gs-addon list
[sudo] password for gsmaster: 
***    ------------------------------------------------------------------
***     GEMEINSCHAFT SYSTEM ADD-ON MANAGEMENT v1.0.2
***     Base System Build: #1302281156
***    ------------------------------------------------------------------

GENERAL ADD-ONS
  advanced-debug
	Install advanced debugging tools
  fs-sounds-de-at-ute-8khz
	FreeSwitch sound files in austrian-german language (Human voice: Ute)
  fs-sounds-de-tts-bing-16khz
	FreeSwitch HQ sound files in german language (via Bing TTS)
  fs-sounds-de-tts-bing-8khz
	FreeSwitch sound files in german language (via Bing TTS)
* fs-sounds-de-tts-google-16khz
	FreeSwitch HQ sound files in german language (via Google TTS)
* fs-sounds-de-tts-google-8khz
	FreeSwitch sound files in german language (via Google TTS)
* fs-sounds-en-callie-16khz
	FreeSwitch HQ sound files in english language (Human voice: Callie)
* fs-sounds-en-callie-8khz
	FreeSwitch sound files in english language (Human voice: Callie)
  fs-sounds-en-tts-bing-16khz
	FreeSwitch HQ sound files in english language (via Bing TTS)
  fs-sounds-en-tts-bing-8khz
	FreeSwitch sound files in english language (via Bing TTS)
  fs-sounds-en-tts-google-16khz
	FreeSwitch HQ sound files in english language (via Google TTS)
  fs-sounds-en-tts-google-8khz
	FreeSwitch sound files in english language (via Google TTS)
* fs-sounds-music-16khz
	FreeSwitch HQ music files (16 kHz)
* fs-sounds-music-8khz
	FreeSwitch music files (8 kHz)
  mon-ami
	Enable MonAMI Asterisk Manger Interface Emulator

***    ------------------------------------------------------------------
***     Use 'gs-addon install <ADD-ON NAME>' to install.
***     Use 'gs-addon remove <ADD-ON NAME>' to uninstall.
***    ------------------------------------------------------------------
`````

Bereits installierte Add-Ons werden dabei mit einem Sternchen vorne dran gekennzeichnet.

* Über den Befehl `sudo gs-addon help` erhält man eine Übersicht weiterer Befehle:

`````
gsmaster@gs5:~$ sudo gs-addon help
***    ------------------------------------------------------------------
***     GEMEINSCHAFT SYSTEM ADD-ON MANAGEMENT v1.0.2
***     Base System Build: #1302281156
***    ------------------------------------------------------------------

Usage: gs-addon [ install | remove | list | search | status ] <ADD-ON NAME>
`````

* Ein Add-On wird mittels `sudo gs-addon install <ADD-ON NAME>` installiert. Ersetzt man `install` durch `remove`, so wird es wieder entfernt.

*HINWEIS:* Es ist sinnvoll vor dem Installieren eines Add-Ons die Gemeinschaft Systemumgebung zu aktualisieren, um die aktuellste Version der Add-Ons zu installieren.
Der Befehl `sudo gse-update` macht genau das.

### Aktualisieren von bereits installierten Add-Ons
Derzeit werden installierte Add-Ons nicht automatisch aktualisiert, sofern sich dabei eine Neuerung ergibt.
Wenn eine Neuerung bekannt ist, die man gerne haben möchte, dann kann man einfach nach einem `gse-update` das jeweilige Add-On mittels `remove` entfernen und anschließend erneut installieren.

Hinweis: In der aktuellen Entwicklerversion werden nun auch Aktualisierungen der Add-Ons automatisch berücksichtigt.