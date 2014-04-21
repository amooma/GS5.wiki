Backups können manuell beauftragt werden. 
Entweder unten auf der Hauptseite `http://<IP>/tenants/2` oder direkt auf der Backup Seite: `http://<IP>/backup_jobs` ).

Diese können über die Weboberfläche heruntergeladen werden.

Zentraler interner Ablageort für Backups: `/var/backups/GS5/`, z.B.: `/var/backups/GS5/GS5-backup-2014.03.22.21.07.29.tar.gz`<br>
Alternativ sind sie auch noch hier zu finden: `/opt/GS5/public/uploads/backup_job/backup_file/`,<br>
z.B.: `/opt/GS5/public/uploads/backup_job/backup_file/GS5-backup-2014.03.22.21.07.29.tar.gz`


Diese manuellen Backups enthalten:

1. MySQL dump aller Gemeinschaft Einstellungen
1. /var/opt/gemeinschaft/fax/
1. /var/opt/gemeinschaft/freeswitch/recordings/
1. /var/opt/gemeinschaft/freeswitch/voicemail/

Für den produktiven Betrieb empfiehlt sich eine regelmäßige automatische Sicherung.
