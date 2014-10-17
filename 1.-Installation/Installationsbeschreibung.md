## Wie installiere ich Gemeinschaft 5?
Für eine einfache Installation werden fertige ISO Dateien angeboten. Diese ISO Images können Sie entweder auf eine CD brennen und Ihren Server mit dieser CD zum Installieren booten oder Sie benutzen virtuelle Maschinen (z.B. [VMware](http://www.vmware.com/) oder [VirtualBox](https://www.virtualbox.org/)) und mounten das ISO Image dort virtuell.

## Woher bekomme ich die ISO Datei?
Siehe https://www.alternative-solution.de/postings/4

## Wie installiere ich Gemeinschaft über einen USB-Stick?
Die ISO Datei ist als sogenanntes Hybrid-Image erstellt und kann auch zum Starten von einem USB-Stick verwendet werden.

Das bloße Kopieren der ISO-Datei auf einen Stick reicht allerdings nicht aus, sie muss ähnlich wie bei einer richtigen CD auf den USB-Stick "gebrannt" werden.

Detailliertere Anleitungen finden sich auch auf dieser englischen Seite:
http://en.opensuse.org/SDB:Live_USB_stick

Hier ist eine kurze Schritt-für-Schritt Anleitung, der Sie folgen können:

### Für Mac Benutzer
Sie können es zunächst mit diesem kostenfreien Tool versuchen:
http://alltheware.wordpress.com/2012/12/11/easiest-way-sd-card-setup/
(die ISO-Datei muss dabei vorher ggf. so umbenannt werden, dass sie auf *.img* endet)


Alternativ:

1. Öffnen Sie ein Terminal Fenster (-> z.B. über Spotlight durch Eingabe von "Terminal").
2. Finden Sie heraus, wie Ihr USB-Stick im System angesprochen wird (sog. IDENTIFIER):

 `diskutil list`

  Sollten Sie den Stick dabei nicht direkt eindeutig identifizieren können, stecken Sie diesen ab und führen den Befehl nochmals aus. Durch den nun fehlenden Eintrag wissen Sie, welcher Gerätename gemeint ist. Stecken Sie den Stick anschließend wieder an.

3. Formatieren Sie den USB-Stick (*ACHTUNG!* Daten darauf gehen verloren. Achten Sie auch darauf nicht den falschen IDENTIFIER anzugeben!!)

 `sudo diskutil eraseDisk FAT32 %noformat% MBRFormat /dev/<IHR USB STICK IDENTIFIER, z.B. disk2>`

4. Geben Sie folgenden Befehl ein, um die ISO-Datei auf den USB-Stick zu kopieren:

 `sudo dd if=/path/to/gs5_1234567890.iso of=/dev/<IHR USB STICK IDENTIFIER, z.B. disk2>`

 Der Befehl dauert eine ganze Weile (abhängig davon wie schnell Ihr USB-Stick ist), bitte haben Sie Geduld.

5. Sobald die Eingabezeile wieder erscheint können Sie den USB-Stick zum Booten und Installieren von Gemeinschaft 5 verwenden.


### Für Linux Benutzer
1. Prüfen Sie mit `dmesg` oder `fdisk -l` um den Gerätenamen Ihres USB-Sticks herauszufinden.
2. Geben Sie folgenden Befehl ein, um die ISO-Datei auf den USB-Stick zu kopieren:

 `sudo dd if=/path/to/gs5_1234567890.iso of=/dev/<IHR USB STICK IDENTIFIER, z.B. sdc>`


### Für Windows Benutzer
Sie können einfache Programme wie z.B. https://launchpad.net/win32-image-writer/+download verwenden, um die ISO-Datei auf Ihren USB-Stick zu "brennen".