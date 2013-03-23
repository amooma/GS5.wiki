Das bereitgestellte Image für einen RaspberryPi ermöglicht die einfache Inbetriebnahme von GS5 auf dem kleinen, kompakten und günstigen Gerät.

Die fertige Installation unterscheidet sich im Grunde nicht von einer Installation auf einem PC mit dem ISO Image. Trotzdem gibt es einige Dinge, die man für eine saubere Inbetriebnahme beachten sollte.

1. Es wird dringend empfohlen einen RaspberryPi Revision B einzusetzen. Dieser hat doppelt so viel Arbeitsspeicher (512 MB statt 256 MB). Im Grunde kann man direkt sagen, dass die Revision A Variante mit ziemlicher Sicherheit nicht richtig läuft.
2. Es wird mindestens eine SD-Karte mit einer Größe von 4 GB benötigt (besser 8 GB).
3. Das von der AMOOMA Webseite herunter geladene Image ist im 7zip Format gepackt (Dateiendung ".img.7z") und muss vor der üblichen Übertragung auf die SD-Karte entpackt werden. Das sollte mit allen modernen Packprogrammen möglich sein. Danach heißt die Datei nur noch ".img" hinten. Das ist das Image für die SD-Karte.
4. Der erste Start kann sehr lange dauern. Je nach verwendeter SD-Karte zwischen 30 Minuten und 1 Stunde. Bitte geduldig sein und am besten einen Monitor anschließen (z.B. per HDMI an den Fernseher). Falls man keinen Monitor anschließt bitte nicht voreilig per SSH einloggen, einfach zur Sicherheit 1 Stunde warten!
5. Anschließend bitte zu allererst *unbedingt* die Partition auf die Größe der SD-Karte vergrößern und neu starten! Das raspi-config Programm startet dazu (wie vom RaspberryPi Standard-Image gewohnt) automatisch. Falls man keine Tastatur angeschlossen 
6. Einloggen auf der Konsole kann man sich anschließend sowohl mit dem Benutzer "pi" als auch "gsmaster". Beide haben das Passwort "raspberry", welches unbedingt mittels `passwd` geändert werden sollte.
7. Weitere Neustarts gehen wesentlich schneller. Updates via gs-update sind anschließend möglich, dauern aber ggf. wieder in etwa genauso lange die der erste Start. Das sollte man also mit einplanen.