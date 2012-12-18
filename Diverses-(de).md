Hier wird erstmal nur gesammelt und später ausführlich beschrieben und auf die richtigen Seiten verteilt.
Daher sind es womöglich einfach nur Textabschnitte aus anderen Quellen hier her kopiert und nicht jeder kann sofort damit etwas anfangen.


## Hardening
Da kannst Du die perimeter.ini editieren und "perimeter" in die events.ini eintragen. Damit kann man z.B. gut die Leute loswerden, die blindlings SIP-Pakete loslassen um an User/PW zu kommen.
 ...
Wenn man noch mehr Sicherheit will, dann z.B. noch:
 * PROVISIONING_KEY_LENGTH = 24
 * PROVISIONING_ADMIN_PASSWORD = true
 * PROVISIONING_SET_HTTP_USER = 'admin'
 * PROVISIONING_SET_HTTP_PASSWORD = 8