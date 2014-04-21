Datei- und Ordnerstruktur für deutsche Version

1. [Allgemeines](#1-allgemeines)

2. [Gemeinschaft GS 5.1.2](#2-gemeinschaft-gs-512)

3. [Gemeinschaft GS 5.2-beta4-develop](#3-gemeinschaft-gs-52-beta4-develop)

### 1. Allgemeines

Das Hauptverzeichnis von GEMEINSCHAFT 5 liegt in `/opt/`.

Von dort aus sind auch fast alle wichtigen außerhalb liegenden Verzeichnisse per Softlink verlinkt. (Siehe `->` in der Ordnerstruktur.)

Folgende weitere Dateien/Verzeichnisse spielen eine Rolle:

* Backups: `/var/backups/GS5/`, z.B.: `/var/backups/GS5/GS5-backup-2014.03.22.21.07.29.tar.gz`

* FreeSWITCH Logdatei: `/var/log/freeswitch/freeswitch.log`

* Located under the {freeswitch_installation}/log/ directory. This file is how the FreeSWITCH pre-processor compiles your {freeswitch_installation}/conf/* files together. This file is a great place to start when troubleshooting XML and/or configuration issues. You could replace your freeswitch.xml file with this one if necessary for testing and troubleshooting.<br>
`/var/log/freeswitch/freeswitch.xml.fsxml`

* Log z.B. über Backups:
`/var/log/gemeinschaft/delayed_job.log` oder `/var/log/gemeinschaft/delayed_job.log.1`


* Log z.B. über Fehler im Templatesystem (Fehler in den Webseiten):<br>
`/var/log/gemeinschaft/development.log` oder `/var/log/gemeinschaft/development.log.1`<br>
`/var/log/gemeinschaft/production.log` oder `/var/log/gemeinschaft/production.log.1`

* Log der Firewall: `/var/log/shorewall-init.log` und `/var/log/shorewall6-init.log`


* Log des **MonAMI Asterisk Manger Interface Emulator**, z.B. für [TAPI](https://github.com/amooma/GS5/wiki/TAPI):  `/var/log/mon-ami/`


### 2. GEMEINSCHAFT GS 5.1.2

`tree -d /opt/`

```
/opt/
├── freeswitch
│   ├── conf -> /etc/freeswitch
│   ├── db -> /var/lib/freeswitch/db
│   ├── mod -> /usr/lib/freeswitch/mod
│   ├── recordings -> /var/lib/freeswitch/recordings
│   ├── scripts -> /usr/share/freeswitch/scripts
│   ├── sounds -> /usr/share/freeswitch/sounds
│   ├── storage -> /var/lib/freeswitch/storage
│   └── voicemail -> /var/lib/freeswitch/voicemail
├── gemeinschaft -> GS5
├── gemeinschaft-system -> GSE
├── GS5
│   ├── app
│   │   ├── assets
│   │   │   ├── images
│   │   │   │   ├── docu
│   │   │   │   ├── icons
│   │   │   │   ├── phones
│   │   │   │   │   └── snom
│   │   │   │   ├── screencasts
│   │   │   │   │   └── de
│   │   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   │   └── screenshots
│   │   │   ├── javascripts
│   │   │   └── stylesheets
│   │   │       └── bootstrap
│   │   ├── controllers
│   │   │   └── api
│   │   ├── helpers
│   │   │   └── api
│   │   ├── mailers
│   │   ├── models
│   │   │   ├── api
│   │   │   └── remote_gs_node
│   │   ├── uploaders
│   │   └── views
│   │       ├── access_authorizations
│   │       ├── acd_agents
│   │       ├── acd_callers
│   │       ├── addresses
│   │       ├── api
│   │       │   └── rows
│   │       ├── automatic_call_distributors
│   │       ├── backup_jobs
│   │       ├── call_forwards
│   │       ├── call_histories
│   │       ├── call_routes
│   │       ├── calls
│   │       ├── callthroughs
│   │       ├── conference_invitees
│   │       ├── conferences
│   │       ├── config_polycom
│   │       ├── config_siemens
│   │       ├── config_snom
│   │       ├── fax_accounts
│   │       ├── fax_documents
│   │       ├── freeswitch_voicemail_msgs
│   │       ├── gateway_parameters
│   │       ├── gateways
│   │       ├── gateway_settings
│   │       ├── gemeinschaft_setups
│   │       ├── group_memberships
│   │       ├── group_permissions
│   │       ├── groups
│   │       ├── gs_cluster_sync_log_entries
│   │       ├── gs_nodes
│   │       ├── gs_parameters
│   │       ├── gui_functions
│   │       ├── hunt_group_members
│   │       ├── hunt_groups
│   │       ├── intruders
│   │       ├── layouts
│   │       ├── manufacturers
│   │       ├── notifications
│   │       ├── page
│   │       │   └── docu
│   │       ├── parking_stalls
│   │       ├── phone_book_entries
│   │       ├── phone_books
│   │       ├── phone_models
│   │       ├── phone_number_ranges
│   │       ├── phone_numbers
│   │       ├── phones
│   │       ├── phone_sip_accounts
│   │       ├── restore_jobs
│   │       ├── ringtones
│   │       ├── route_elements
│   │       ├── sessions
│   │       ├── shared
│   │       ├── sim_card_providers
│   │       ├── sim_cards
│   │       ├── sip_accounts
│   │       ├── sip_domains
│   │       ├── softkeys
│   │       ├── switchboard_entries
│   │       ├── switchboards
│   │       ├── tenants
│   │       ├── trigger
│   │       ├── user_group_memberships
│   │       ├── user_groups
│   │       ├── users
│   │       ├── voicemail_messages
│   │       ├── voicemail_settings
│   │       └── whitelists
│   ├── config
│   │   ├── environments
│   │   ├── initializers
│   │   └── locales
│   │       ├── carrierwave
│   │       └── views
│   │           ├── access_authorizations
│   │           ├── acd_agents
│   │           ├── acd_callers
│   │           ├── addresses
│   │           ├── automatic_call_distributors
│   │           ├── backup_jobs
│   │           ├── call_forward_cases
│   │           ├── call_forwards
│   │           ├── call_histories
│   │           ├── call_routes
│   │           ├── calls
│   │           ├── callthroughs
│   │           ├── conference_invitees
│   │           ├── conferences
│   │           ├── fax_accounts
│   │           ├── fax_documents
│   │           ├── gateway_parameters
│   │           ├── gateways
│   │           ├── gateway_settings
│   │           ├── gemeinschaft_setups
│   │           ├── group_memberships
│   │           ├── group_permissions
│   │           ├── groups
│   │           ├── gs_cluster_sync_log_entries
│   │           ├── gs_nodes
│   │           ├── gs_parameters
│   │           ├── gui_functions
│   │           ├── hunt_group_members
│   │           ├── hunt_groups
│   │           ├── intruders
│   │           ├── manufacturers
│   │           ├── notifications
│   │           ├── pages
│   │           ├── parking_stalls
│   │           ├── phone_book_entries
│   │           ├── phone_books
│   │           ├── phone_models
│   │           ├── phone_number_ranges
│   │           ├── phone_numbers
│   │           ├── phones
│   │           ├── phone_sip_accounts
│   │           ├── restore_jobs
│   │           ├── ringtones
│   │           ├── route_elements
│   │           ├── sessions
│   │           ├── sim_card_providers
│   │           ├── sim_cards
│   │           ├── sip_accounts
│   │           ├── sip_domains
│   │           ├── softkeys
│   │           ├── switchboard_entries
│   │           ├── switchboards
│   │           ├── tenants
│   │           ├── user_group_memberships
│   │           ├── user_groups
│   │           ├── users
│   │           ├── voicemail_messages
│   │           ├── voicemail_settings
│   │           └── whitelists
│   ├── db
│   │   ├── migrate
│   │   └── to-dos
│   ├── lib
│   │   ├── assets
│   │   ├── generators
│   │   │   └── nifty
│   │   │       ├── authentication
│   │   │       │   └── templates
│   │   │       │       ├── tests
│   │   │       │       │   ├── rspec
│   │   │       │       │   ├── shoulda
│   │   │       │       │   └── testunit
│   │   │       │       └── views
│   │   │       │           ├── erb
│   │   │       │           └── haml
│   │   │       ├── config
│   │   │       │   └── templates
│   │   │       ├── layout
│   │   │       │   └── templates
│   │   │       └── scaffold
│   │   │           └── templates
│   │   │               ├── actions
│   │   │               ├── tests
│   │   │               │   ├── rspec
│   │   │               │   │   └── actions
│   │   │               │   ├── shoulda
│   │   │               │   │   └── actions
│   │   │               │   └── testunit
│   │   │               │       └── actions
│   │   │               └── views
│   │   │                   └── haml
│   │   ├── phone_controllers
│   │   ├── tasks
│   │   └── templates
│   │       └── erb
│   │           └── scaffold
│   ├── log -> /var/log/gemeinschaft
│   ├── misc
│   │   ├── freeswitch
│   │   │   ├── conf
│   │   │   └── scripts
│   │   │       ├── common
│   │   │       ├── configuration
│   │   │       ├── dialplan
│   │   │       ├── event
│   │   │       └── phones
│   │   └── mon_ami
│   ├── public
│   │   ├── assets
│   │   │   ├── docu
│   │   │   ├── icons
│   │   │   ├── phones
│   │   │   │   └── snom
│   │   │   ├── screencasts
│   │   │   │   └── de
│   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   └── screenshots
│   │   ├── gemeinschaft_setups
│   │   ├── images
│   │   │   ├── fallback
│   │   │   └── snom
│   │   └── uploads
│   │       ├── backup_job
│   │       │   └── backup_file
│   │       │       ├── 1
│   │       │       └── 2
│   │       └── tmp
│   ├── script
│   ├── test
│   │   ├── factories
│   │   ├── fixtures
│   │   ├── functional
│   │   │   └── api
│   │   ├── integration
│   │   ├── performance
│   │   └── unit
│   │       ├── api
│   │       └── helpers
│   │           └── api
│   ├── tmp
│   │   ├── cache
│   │   │   ├── assets
│   │   │   │   ├── C2A
│   │   │   │   │   └── C20
│   │   │   │   ├── C54
│   │   │   │   │   └── D80
│   │   │   │   ├── C63
│   │   │   │   │   └── A10
│   │   │   │   ├── C7A
│   │   │   │   │   └── 850
│   │   │   │   ├── C7B
│   │   │   │   │   └── 090
│   │   │   │   ├── C7C
│   │   │   │   │   └── F40
│   │   │   │   ├── C80
│   │   │   │   │   └── 840
│   │   │   │   ├── C86
│   │   │   │   │   └── E20
│   │   │   │   ├── C92
│   │   │   │   │   └── 320
│   │   │   │   ├── C96
│   │   │   │   │   ├── 8E0
│   │   │   │   │   └── E80
│   │   │   │   ├── C97
│   │   │   │   │   └── 870
│   │   │   │   ├── C9D
│   │   │   │   │   └── 2D0
│   │   │   │   ├── C9F
│   │   │   │   │   └── 3C0
│   │   │   │   ├── CA3
│   │   │   │   │   └── 880
│   │   │   │   ├── CA9
│   │   │   │   │   └── EF0
│   │   │   │   ├── CAA
│   │   │   │   │   └── 0D0
│   │   │   │   ├── CAC
│   │   │   │   │   └── DA0
│   │   │   │   ├── CB2
│   │   │   │   │   └── 560
│   │   │   │   ├── CB6
│   │   │   │   │   └── A50
│   │   │   │   ├── CB8
│   │   │   │   │   └── EA0
│   │   │   │   ├── CB9
│   │   │   │   │   └── 7E0
│   │   │   │   ├── CBE
│   │   │   │   │   └── 540
│   │   │   │   ├── CBF
│   │   │   │   │   ├── 3B0
│   │   │   │   │   └── 4D0
│   │   │   │   ├── CC0
│   │   │   │   │   └── 290
│   │   │   │   ├── CC1
│   │   │   │   │   └── 600
│   │   │   │   ├── CC7
│   │   │   │   │   └── 960
│   │   │   │   ├── CCD
│   │   │   │   │   ├── D30
│   │   │   │   │   └── F80
│   │   │   │   ├── CCE
│   │   │   │   │   ├── A10
│   │   │   │   │   └── A20
│   │   │   │   ├── CD3
│   │   │   │   │   ├── 9B0
│   │   │   │   │   └── F60
│   │   │   │   ├── CD4
│   │   │   │   │   └── F70
│   │   │   │   ├── CD5
│   │   │   │   │   └── 2C0
│   │   │   │   ├── CD7
│   │   │   │   │   └── 760
│   │   │   │   ├── CD8
│   │   │   │   │   └── 370
│   │   │   │   ├── CDB
│   │   │   │   │   └── 7B0
│   │   │   │   ├── CE1
│   │   │   │   │   ├── 2B0
│   │   │   │   │   └── DB0
│   │   │   │   ├── CE2
│   │   │   │   │   └── DE0
│   │   │   │   ├── CE3
│   │   │   │   │   └── 870
│   │   │   │   ├── CE4
│   │   │   │   │   └── 850
│   │   │   │   ├── CE8
│   │   │   │   │   ├── 480
│   │   │   │   │   └── 5E0
│   │   │   │   ├── CEA
│   │   │   │   │   └── 0C0
│   │   │   │   ├── CEC
│   │   │   │   │   └── EF0
│   │   │   │   ├── CED
│   │   │   │   │   └── 370
│   │   │   │   ├── CF0
│   │   │   │   │   └── 0F0
│   │   │   │   ├── CF5
│   │   │   │   │   └── B20
│   │   │   │   ├── CF8
│   │   │   │   │   └── 030
│   │   │   │   ├── D01
│   │   │   │   │   ├── 8C0
│   │   │   │   │   └── E30
│   │   │   │   ├── D02
│   │   │   │   │   └── C00
│   │   │   │   ├── D04
│   │   │   │   │   └── DA0
│   │   │   │   ├── D05
│   │   │   │   │   └── 7E0
│   │   │   │   ├── D07
│   │   │   │   │   └── 3D0
│   │   │   │   ├── D08
│   │   │   │   │   └── 5C0
│   │   │   │   ├── D11
│   │   │   │   │   └── D90
│   │   │   │   ├── D13
│   │   │   │   │   └── 990
│   │   │   │   ├── D19
│   │   │   │   │   └── 060
│   │   │   │   ├── D1A
│   │   │   │   │   └── 3E0
│   │   │   │   ├── D1C
│   │   │   │   │   └── 510
│   │   │   │   ├── D1D
│   │   │   │   │   ├── 270
│   │   │   │   │   └── 2F0
│   │   │   │   ├── D25
│   │   │   │   │   └── C80
│   │   │   │   ├── D26
│   │   │   │   │   └── AB0
│   │   │   │   ├── D28
│   │   │   │   │   └── DF0
│   │   │   │   ├── D2C
│   │   │   │   │   └── 860
│   │   │   │   ├── D30
│   │   │   │   │   └── 000
│   │   │   │   ├── D32
│   │   │   │   │   └── A10
│   │   │   │   ├── D38
│   │   │   │   │   ├── 270
│   │   │   │   │   └── DD0
│   │   │   │   ├── D3E
│   │   │   │   │   └── C40
│   │   │   │   ├── D3F
│   │   │   │   │   └── F70
│   │   │   │   ├── D44
│   │   │   │   │   └── A30
│   │   │   │   ├── D47
│   │   │   │   │   └── F80
│   │   │   │   ├── D49
│   │   │   │   │   └── 260
│   │   │   │   ├── D4B
│   │   │   │   │   └── A10
│   │   │   │   ├── D4C
│   │   │   │   │   └── 100
│   │   │   │   ├── D4D
│   │   │   │   │   └── C40
│   │   │   │   ├── D4E
│   │   │   │   │   └── 1B0
│   │   │   │   ├── D56
│   │   │   │   │   └── 020
│   │   │   │   ├── D59
│   │   │   │   │   └── D80
│   │   │   │   ├── D5A
│   │   │   │   │   └── EA0
│   │   │   │   ├── D60
│   │   │   │   │   └── 4E0
│   │   │   │   ├── D63
│   │   │   │   │   └── 720
│   │   │   │   ├── D66
│   │   │   │   │   ├── 320
│   │   │   │   │   └── 380
│   │   │   │   ├── D67
│   │   │   │   │   └── 9E0
│   │   │   │   ├── D6A
│   │   │   │   │   └── 7B0
│   │   │   │   ├── D6D
│   │   │   │   │   ├── 290
│   │   │   │   │   └── C30
│   │   │   │   ├── D6E
│   │   │   │   │   └── 850
│   │   │   │   ├── D6F
│   │   │   │   │   └── B30
│   │   │   │   ├── D70
│   │   │   │   │   └── 540
│   │   │   │   ├── D73
│   │   │   │   │   └── 730
│   │   │   │   ├── D75
│   │   │   │   │   └── F90
│   │   │   │   ├── D77
│   │   │   │   │   └── 3A0
│   │   │   │   ├── D79
│   │   │   │   │   └── 160
│   │   │   │   ├── D7E
│   │   │   │   │   └── 7F0
│   │   │   │   ├── D81
│   │   │   │   │   └── 200
│   │   │   │   ├── D84
│   │   │   │   │   └── 2E0
│   │   │   │   ├── D8A
│   │   │   │   │   └── 2A0
│   │   │   │   ├── D8B
│   │   │   │   │   └── FC0
│   │   │   │   ├── D8F
│   │   │   │   │   └── 6C0
│   │   │   │   ├── D91
│   │   │   │   │   └── 030
│   │   │   │   ├── D95
│   │   │   │   │   └── A30
│   │   │   │   ├── D96
│   │   │   │   │   └── C50
│   │   │   │   ├── D9E
│   │   │   │   │   └── 530
│   │   │   │   ├── DA2
│   │   │   │   │   └── 740
│   │   │   │   ├── DA7
│   │   │   │   │   └── 630
│   │   │   │   ├── DAB
│   │   │   │   │   └── 090
│   │   │   │   ├── DB0
│   │   │   │   │   └── 7E0
│   │   │   │   ├── DB5
│   │   │   │   │   └── 350
│   │   │   │   ├── DB7
│   │   │   │   │   └── 780
│   │   │   │   ├── DB9
│   │   │   │   │   └── BA0
│   │   │   │   ├── DBA
│   │   │   │   │   └── E50
│   │   │   │   ├── DBD
│   │   │   │   │   └── 400
│   │   │   │   ├── DBF
│   │   │   │   │   └── D80
│   │   │   │   ├── DC1
│   │   │   │   │   ├── 560
│   │   │   │   │   └── 630
│   │   │   │   ├── DCB
│   │   │   │   │   └── 2B0
│   │   │   │   ├── DD2
│   │   │   │   │   ├── 7E0
│   │   │   │   │   └── 900
│   │   │   │   ├── DD6
│   │   │   │   │   ├── BA0
│   │   │   │   │   └── DB0
│   │   │   │   ├── DDB
│   │   │   │   │   └── 5E0
│   │   │   │   ├── DDC
│   │   │   │   │   ├── 200
│   │   │   │   │   └── 400
│   │   │   │   ├── DDF
│   │   │   │   │   └── 240
│   │   │   │   ├── DE8
│   │   │   │   │   └── 5C0
│   │   │   │   ├── DF5
│   │   │   │   │   └── 1F0
│   │   │   │   ├── DF9
│   │   │   │   │   └── 130
│   │   │   │   ├── DFE
│   │   │   │   │   └── 160
│   │   │   │   ├── E03
│   │   │   │   │   └── 1C0
│   │   │   │   ├── E04
│   │   │   │   │   └── 890
│   │   │   │   ├── E18
│   │   │   │   │   └── 9F0
│   │   │   │   ├── E19
│   │   │   │   │   └── 3B0
│   │   │   │   ├── E53
│   │   │   │   │   └── A80
│   │   │   │   ├── E5D
│   │   │   │   │   └── 910
│   │   │   │   ├── E66
│   │   │   │   │   └── C00
│   │   │   │   ├── E67
│   │   │   │   │   └── 5B0
│   │   │   │   ├── E8C
│   │   │   │   │   └── BF0
│   │   │   │   └── E92
│   │   │   │       └── 0C0
│   │   │   └── sass
│   │   │       └── 873560fd160366ba7330aad05f4f408ce99c219d
│   │   └── pids
│   └── vendor
│       ├── assets
│       │   └── stylesheets
│       └── plugins
└── GSE
    ├── bin
    ├── dynamic
    │   └── etc
    │       ├── apache2
    │       │   └── sites-available
    │       ├── default
    │       ├── dnsmasq.d
    │       ├── haproxy
    │       ├── mysql
    │       │   └── conf.d
    │       ├── samba
    │       ├── shorewall
    │       ├── shorewall6
    │       └── snmp
    ├── lib
    │   └── addons
    └── static
        ├── boot
        │   └── grub
        ├── etc
        │   ├── apt
        │   │   └── preferences.d
        │   ├── cron.daily
        │   ├── dnsmasq.d
        │   ├── init.d
        │   ├── logrotate.d
        │   ├── monit
        │   │   └── conf.d
        │   ├── nginx
        │   │   ├── conf.d
        │   │   └── sites-available
        │   ├── security
        │   │   └── limits.d
        │   ├── shorewall
        │   └── sysctl.d
        └── usr
            ├── bin
            └── share
                └── mibs

575 directories
```


***

### 3. GEMEINSCHAFT GS 5.2-beta4-develop

`tree -d /opt/`

```
/opt/
├── freeswitch
│   ├── conf -> /etc/freeswitch
│   ├── db -> /var/lib/freeswitch/db
│   ├── mod -> /usr/lib/freeswitch/mod
│   ├── recordings -> /var/lib/freeswitch/recordings
│   ├── scripts -> /usr/share/freeswitch/scripts
│   ├── sounds -> /usr/share/freeswitch/sounds
│   ├── storage -> /var/lib/freeswitch/storage
│   └── voicemail -> /var/lib/freeswitch/voicemail
├── gemeinschaft -> GS5
├── gemeinschaft-system -> GSE
├── GS5
│   ├── app
│   │   ├── assets
│   │   │   ├── images
│   │   │   │   ├── docu
│   │   │   │   ├── icons
│   │   │   │   ├── phones
│   │   │   │   │   └── snom
│   │   │   │   ├── screencasts
│   │   │   │   │   └── de
│   │   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   │   └── screenshots
│   │   │   ├── javascripts
│   │   │   └── stylesheets
│   │   │       └── bootstrap
│   │   ├── controllers
│   │   │   └── api
│   │   │       └── v1
│   │   ├── helpers
│   │   │   └── api
│   │   ├── mailers
│   │   ├── models
│   │   │   ├── api
│   │   │   └── remote_gs_node
│   │   ├── serializers
│   │   ├── uploaders
│   │   └── views
│   │       ├── access_authorizations
│   │       ├── acd_agents
│   │       ├── acd_callers
│   │       ├── addresses
│   │       ├── api
│   │       │   └── rows
│   │       ├── automatic_call_distributors
│   │       ├── backup_jobs
│   │       ├── call_forwards
│   │       ├── call_histories
│   │       ├── call_routes
│   │       ├── calls
│   │       ├── callthroughs
│   │       ├── cdrs
│   │       ├── conference_invitees
│   │       ├── conferences
│   │       ├── config_gigaset
│   │       ├── config_pingtel
│   │       ├── config_polycom
│   │       ├── config_siemens
│   │       ├── config_snom
│   │       ├── config_yealink
│   │       ├── extension_modules
│   │       ├── fax_accounts
│   │       ├── fax_documents
│   │       ├── freeswitch_voicemail_msgs
│   │       ├── gateway_headers
│   │       ├── gateway_parameters
│   │       ├── gateways
│   │       ├── gateway_settings
│   │       ├── gemeinschaft_setups
│   │       ├── generic_files
│   │       ├── group_memberships
│   │       ├── group_permissions
│   │       ├── groups
│   │       ├── gs_cluster_sync_log_entries
│   │       ├── gs_nodes
│   │       ├── gs_parameters
│   │       ├── gui_functions
│   │       ├── hunt_group_members
│   │       ├── hunt_groups
│   │       ├── intruders
│   │       ├── layouts
│   │       ├── manufacturers
│   │       ├── notifications
│   │       ├── page
│   │       │   └── docu
│   │       ├── pager_group_destinations
│   │       ├── pager_groups
│   │       ├── parking_stalls
│   │       ├── phone_book_entries
│   │       ├── phone_books
│   │       ├── phone_models
│   │       ├── phone_number_ranges
│   │       ├── phone_numbers
│   │       ├── phones
│   │       ├── phone_sip_accounts
│   │       ├── restore_jobs
│   │       ├── ringtones
│   │       ├── route_elements
│   │       ├── sessions
│   │       ├── shared
│   │       ├── sim_card_providers
│   │       ├── sim_cards
│   │       ├── sip_accounts
│   │       ├── sip_domains
│   │       ├── softkeys
│   │       ├── switchboard_entries
│   │       ├── switchboards
│   │       ├── tenants
│   │       ├── trigger
│   │       ├── user_group_memberships
│   │       ├── user_groups
│   │       ├── users
│   │       ├── voicemail_accounts
│   │       ├── voicemail_messages
│   │       ├── voicemail_settings
│   │       └── whitelists
│   ├── config
│   │   ├── environments
│   │   ├── initializers
│   │   └── locales
│   │       ├── carrierwave
│   │       └── views
│   │           ├── access_authorizations
│   │           ├── acd_agents
│   │           ├── acd_callers
│   │           ├── addresses
│   │           ├── automatic_call_distributors
│   │           ├── backup_jobs
│   │           ├── call_forward_cases
│   │           ├── call_forwards
│   │           ├── call_histories
│   │           ├── call_routes
│   │           ├── calls
│   │           ├── callthroughs
│   │           ├── conference_invitees
│   │           ├── conferences
│   │           ├── config_snom
│   │           ├── extension_modules
│   │           ├── fax_accounts
│   │           ├── fax_documents
│   │           ├── gateway_headers
│   │           ├── gateway_parameters
│   │           ├── gateways
│   │           ├── gateway_settings
│   │           ├── gemeinschaft_setups
│   │           ├── generic_files
│   │           ├── group_memberships
│   │           ├── group_permissions
│   │           ├── groups
│   │           ├── gs_cluster_sync_log_entries
│   │           ├── gs_nodes
│   │           ├── gs_parameters
│   │           ├── gui_functions
│   │           ├── hunt_group_members
│   │           ├── hunt_groups
│   │           ├── intruders
│   │           ├── manufacturers
│   │           ├── notifications
│   │           ├── pager_group_destinations
│   │           ├── pager_groups
│   │           ├── pages
│   │           ├── parking_stalls
│   │           ├── phone_book_entries
│   │           ├── phone_books
│   │           ├── phone_models
│   │           ├── phone_number_ranges
│   │           ├── phone_numbers
│   │           ├── phones
│   │           ├── phone_sip_accounts
│   │           ├── restore_jobs
│   │           ├── ringtones
│   │           ├── route_elements
│   │           ├── sessions
│   │           ├── sim_card_providers
│   │           ├── sim_cards
│   │           ├── sip_accounts
│   │           ├── sip_domains
│   │           ├── softkeys
│   │           ├── switchboard_entries
│   │           ├── switchboards
│   │           ├── tenants
│   │           ├── user_group_memberships
│   │           ├── user_groups
│   │           ├── users
│   │           ├── voicemail_accounts
│   │           ├── voicemail_messages
│   │           ├── voicemail_settings
│   │           └── whitelists
│   ├── db
│   │   ├── migrate
│   │   └── to-dos
│   ├── lib
│   │   ├── assets
│   │   ├── generators
│   │   │   └── nifty
│   │   │       ├── authentication
│   │   │       │   └── templates
│   │   │       │       ├── tests
│   │   │       │       │   ├── rspec
│   │   │       │       │   ├── shoulda
│   │   │       │       │   └── testunit
│   │   │       │       └── views
│   │   │       │           ├── erb
│   │   │       │           └── haml
│   │   │       ├── config
│   │   │       │   └── templates
│   │   │       ├── layout
│   │   │       │   └── templates
│   │   │       └── scaffold
│   │   │           └── templates
│   │   │               ├── actions
│   │   │               ├── tests
│   │   │               │   ├── rspec
│   │   │               │   │   └── actions
│   │   │               │   ├── shoulda
│   │   │               │   │   └── actions
│   │   │               │   └── testunit
│   │   │               │       └── actions
│   │   │               └── views
│   │   │                   └── haml
│   │   ├── phone_controllers
│   │   ├── tasks
│   │   └── templates
│   │       └── erb
│   │           └── scaffold
│   ├── log -> /var/log/gemeinschaft
│   ├── misc
│   │   ├── freeswitch
│   │   │   ├── conf
│   │   │   └── scripts
│   │   │       ├── common
│   │   │       ├── configuration
│   │   │       ├── dialplan
│   │   │       ├── event
│   │   │       └── phones
│   │   └── mon_ami
│   ├── public
│   │   ├── assets
│   │   │   ├── docu
│   │   │   ├── icons
│   │   │   ├── phones
│   │   │   │   └── snom
│   │   │   ├── screencasts
│   │   │   │   └── de
│   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   ├── screenshots
│   │   │   └── sextant
│   │   ├── images
│   │   │   ├── fallback
│   │   │   └── snom
│   │   └── js
│   │       └── libs
│   │           └── moment
│   │               └── lang
│   ├── script
│   ├── test
│   │   ├── factories
│   │   ├── fixtures
│   │   ├── functional
│   │   │   └── api
│   │   ├── integration
│   │   ├── performance
│   │   └── unit
│   │       ├── api
│   │       └── helpers
│   │           └── api
│   ├── tmp
│   │   ├── cache
│   │   │   ├── assets
│   │   │   │   ├── C2F
│   │   │   │   │   └── 580
│   │   │   │   ├── C54
│   │   │   │   │   └── D80
│   │   │   │   ├── C63
│   │   │   │   │   └── A10
│   │   │   │   ├── C7A
│   │   │   │   │   └── 850
│   │   │   │   ├── C7B
│   │   │   │   │   └── 090
│   │   │   │   ├── C7C
│   │   │   │   │   └── F40
│   │   │   │   ├── C80
│   │   │   │   │   └── 840
│   │   │   │   ├── C86
│   │   │   │   │   └── E20
│   │   │   │   ├── C88
│   │   │   │   │   └── C70
│   │   │   │   ├── C92
│   │   │   │   │   └── 320
│   │   │   │   ├── C96
│   │   │   │   │   ├── 8E0
│   │   │   │   │   └── E80
│   │   │   │   ├── C97
│   │   │   │   │   └── 870
│   │   │   │   ├── C9D
│   │   │   │   │   └── 2D0
│   │   │   │   ├── C9F
│   │   │   │   │   └── 3C0
│   │   │   │   ├── CA3
│   │   │   │   │   ├── 880
│   │   │   │   │   └── BF0
│   │   │   │   ├── CA9
│   │   │   │   │   └── EF0
│   │   │   │   ├── CAA
│   │   │   │   │   ├── 0D0
│   │   │   │   │   └── E80
│   │   │   │   ├── CAB
│   │   │   │   │   └── 9D0
│   │   │   │   ├── CAC
│   │   │   │   │   └── DA0
│   │   │   │   ├── CB2
│   │   │   │   │   └── 560
│   │   │   │   ├── CB6
│   │   │   │   │   └── A50
│   │   │   │   ├── CB8
│   │   │   │   │   └── EA0
│   │   │   │   ├── CB9
│   │   │   │   │   └── 7E0
│   │   │   │   ├── CBE
│   │   │   │   │   └── 540
│   │   │   │   ├── CBF
│   │   │   │   │   ├── 3B0
│   │   │   │   │   └── 4D0
│   │   │   │   ├── CC0
│   │   │   │   │   └── 290
│   │   │   │   ├── CC1
│   │   │   │   │   └── 600
│   │   │   │   ├── CC7
│   │   │   │   │   └── 960
│   │   │   │   ├── CCD
│   │   │   │   │   ├── D30
│   │   │   │   │   └── F80
│   │   │   │   ├── CCE
│   │   │   │   │   └── A10
│   │   │   │   ├── CD3
│   │   │   │   │   └── 9B0
│   │   │   │   ├── CD4
│   │   │   │   │   └── F70
│   │   │   │   ├── CD5
│   │   │   │   │   └── 2C0
│   │   │   │   ├── CD7
│   │   │   │   │   └── 760
│   │   │   │   ├── CD8
│   │   │   │   │   └── 370
│   │   │   │   ├── CDB
│   │   │   │   │   └── 7B0
│   │   │   │   ├── CE1
│   │   │   │   │   └── 2B0
│   │   │   │   ├── CE2
│   │   │   │   │   └── DE0
│   │   │   │   ├── CE3
│   │   │   │   │   └── 870
│   │   │   │   ├── CE4
│   │   │   │   │   └── 850
│   │   │   │   ├── CE8
│   │   │   │   │   ├── 480
│   │   │   │   │   └── 5E0
│   │   │   │   ├── CEA
│   │   │   │   │   └── 0C0
│   │   │   │   ├── CEC
│   │   │   │   │   ├── EF0
│   │   │   │   │   └── F50
│   │   │   │   ├── CED
│   │   │   │   │   └── 370
│   │   │   │   ├── CF0
│   │   │   │   │   └── 0F0
│   │   │   │   ├── CF5
│   │   │   │   │   └── B20
│   │   │   │   ├── CF8
│   │   │   │   │   └── 030
│   │   │   │   ├── CFF
│   │   │   │   │   └── 3A0
│   │   │   │   ├── D01
│   │   │   │   │   ├── 8C0
│   │   │   │   │   └── E30
│   │   │   │   ├── D02
│   │   │   │   │   └── C00
│   │   │   │   ├── D04
│   │   │   │   │   └── DA0
│   │   │   │   ├── D05
│   │   │   │   │   └── 7E0
│   │   │   │   ├── D07
│   │   │   │   │   └── 3D0
│   │   │   │   ├── D08
│   │   │   │   │   └── 5C0
│   │   │   │   ├── D0D
│   │   │   │   │   └── 930
│   │   │   │   ├── D11
│   │   │   │   │   └── D90
│   │   │   │   ├── D13
│   │   │   │   │   └── 990
│   │   │   │   ├── D14
│   │   │   │   │   └── 6E0
│   │   │   │   ├── D17
│   │   │   │   │   └── B10
│   │   │   │   ├── D19
│   │   │   │   │   └── 060
│   │   │   │   ├── D1C
│   │   │   │   │   └── 510
│   │   │   │   ├── D1D
│   │   │   │   │   ├── 270
│   │   │   │   │   └── 2F0
│   │   │   │   ├── D25
│   │   │   │   │   └── C80
│   │   │   │   ├── D26
│   │   │   │   │   └── AB0
│   │   │   │   ├── D28
│   │   │   │   │   └── DF0
│   │   │   │   ├── D2C
│   │   │   │   │   └── 860
│   │   │   │   ├── D30
│   │   │   │   │   └── 000
│   │   │   │   ├── D32
│   │   │   │   │   └── A10
│   │   │   │   ├── D38
│   │   │   │   │   ├── 270
│   │   │   │   │   └── DD0
│   │   │   │   ├── D3E
│   │   │   │   │   └── C40
│   │   │   │   ├── D3F
│   │   │   │   │   └── F70
│   │   │   │   ├── D44
│   │   │   │   │   └── A30
│   │   │   │   ├── D47
│   │   │   │   │   └── F80
│   │   │   │   ├── D49
│   │   │   │   │   └── 260
│   │   │   │   ├── D4C
│   │   │   │   │   └── 100
│   │   │   │   ├── D4D
│   │   │   │   │   ├── B00
│   │   │   │   │   └── C40
│   │   │   │   ├── D4E
│   │   │   │   │   └── 1B0
│   │   │   │   ├── D56
│   │   │   │   │   └── 020
│   │   │   │   ├── D59
│   │   │   │   │   └── D80
│   │   │   │   ├── D5A
│   │   │   │   │   └── EA0
│   │   │   │   ├── D5B
│   │   │   │   │   └── 940
│   │   │   │   ├── D60
│   │   │   │   │   └── 4E0
│   │   │   │   ├── D66
│   │   │   │   │   ├── 320
│   │   │   │   │   └── 380
│   │   │   │   ├── D67
│   │   │   │   │   └── 9E0
│   │   │   │   ├── D6A
│   │   │   │   │   ├── 620
│   │   │   │   │   └── 7B0
│   │   │   │   ├── D6D
│   │   │   │   │   ├── 290
│   │   │   │   │   └── C30
│   │   │   │   ├── D6E
│   │   │   │   │   └── 850
│   │   │   │   ├── D6F
│   │   │   │   │   └── B30
│   │   │   │   ├── D70
│   │   │   │   │   └── 540
│   │   │   │   ├── D73
│   │   │   │   │   └── 730
│   │   │   │   ├── D75
│   │   │   │   │   └── F90
│   │   │   │   ├── D77
│   │   │   │   │   └── 3A0
│   │   │   │   ├── D79
│   │   │   │   │   └── 160
│   │   │   │   ├── D7E
│   │   │   │   │   └── 7F0
│   │   │   │   ├── D81
│   │   │   │   │   └── 200
│   │   │   │   ├── D84
│   │   │   │   │   └── 2E0
│   │   │   │   ├── D8A
│   │   │   │   │   └── 2A0
│   │   │   │   ├── D8B
│   │   │   │   │   ├── 200
│   │   │   │   │   └── FC0
│   │   │   │   ├── D8F
│   │   │   │   │   └── 6C0
│   │   │   │   ├── D91
│   │   │   │   │   └── 030
│   │   │   │   ├── D95
│   │   │   │   │   └── A30
│   │   │   │   ├── D96
│   │   │   │   │   └── C50
│   │   │   │   ├── D9E
│   │   │   │   │   └── 530
│   │   │   │   ├── DA7
│   │   │   │   │   └── 630
│   │   │   │   ├── DA9
│   │   │   │   │   └── 7D0
│   │   │   │   ├── DAB
│   │   │   │   │   └── 090
│   │   │   │   ├── DB0
│   │   │   │   │   └── 7E0
│   │   │   │   ├── DB5
│   │   │   │   │   └── 350
│   │   │   │   ├── DB7
│   │   │   │   │   └── 780
│   │   │   │   ├── DB9
│   │   │   │   │   └── BA0
│   │   │   │   ├── DBA
│   │   │   │   │   └── E50
│   │   │   │   ├── DBF
│   │   │   │   │   └── D80
│   │   │   │   ├── DC1
│   │   │   │   │   ├── 560
│   │   │   │   │   └── 630
│   │   │   │   ├── DCB
│   │   │   │   │   └── 2B0
│   │   │   │   ├── DCF
│   │   │   │   │   └── 7D0
│   │   │   │   ├── DD2
│   │   │   │   │   ├── 7E0
│   │   │   │   │   └── 900
│   │   │   │   ├── DD6
│   │   │   │   │   ├── BA0
│   │   │   │   │   └── DB0
│   │   │   │   ├── DDB
│   │   │   │   │   └── 5E0
│   │   │   │   ├── DDC
│   │   │   │   │   ├── 200
│   │   │   │   │   └── 400
│   │   │   │   ├── DDF
│   │   │   │   │   └── 240
│   │   │   │   ├── DE8
│   │   │   │   │   └── 5C0
│   │   │   │   ├── DF5
│   │   │   │   │   └── 1F0
│   │   │   │   ├── DF9
│   │   │   │   │   └── 130
│   │   │   │   ├── E03
│   │   │   │   │   └── 1C0
│   │   │   │   ├── E04
│   │   │   │   │   └── 890
│   │   │   │   ├── E15
│   │   │   │   │   └── 330
│   │   │   │   ├── E18
│   │   │   │   │   └── 9F0
│   │   │   │   ├── E19
│   │   │   │   │   └── 3B0
│   │   │   │   ├── E53
│   │   │   │   │   └── A80
│   │   │   │   ├── E5D
│   │   │   │   │   └── 910
│   │   │   │   ├── E66
│   │   │   │   │   └── C00
│   │   │   │   ├── E67
│   │   │   │   │   └── 5B0
│   │   │   │   ├── E8C
│   │   │   │   │   └── BF0
│   │   │   │   └── E92
│   │   │   │       └── 0C0
│   │   │   └── sass
│   │   │       └── 873560fd160366ba7330aad05f4f408ce99c219d
│   │   └── pids
│   └── vendor
│       ├── assets
│       │   └── stylesheets
│       └── plugins
├── GS5-5.2-beta4-develop
│   ├── app
│   │   ├── assets
│   │   │   ├── images
│   │   │   │   ├── docu
│   │   │   │   ├── icons
│   │   │   │   ├── phones
│   │   │   │   │   └── snom
│   │   │   │   ├── screencasts
│   │   │   │   │   └── de
│   │   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   │   └── screenshots
│   │   │   ├── javascripts
│   │   │   └── stylesheets
│   │   │       └── bootstrap
│   │   ├── controllers
│   │   │   └── api
│   │   │       └── v1
│   │   ├── helpers
│   │   │   └── api
│   │   ├── mailers
│   │   ├── models
│   │   │   ├── api
│   │   │   └── remote_gs_node
│   │   ├── serializers
│   │   ├── uploaders
│   │   └── views
│   │       ├── access_authorizations
│   │       ├── acd_agents
│   │       ├── acd_callers
│   │       ├── addresses
│   │       ├── api
│   │       │   └── rows
│   │       ├── automatic_call_distributors
│   │       ├── backup_jobs
│   │       ├── call_forwards
│   │       ├── call_histories
│   │       ├── call_routes
│   │       ├── calls
│   │       ├── callthroughs
│   │       ├── cdrs
│   │       ├── conference_invitees
│   │       ├── conferences
│   │       ├── config_gigaset
│   │       ├── config_polycom
│   │       ├── config_siemens
│   │       ├── config_snom
│   │       ├── config_yealink
│   │       ├── extension_modules
│   │       ├── fax_accounts
│   │       ├── fax_documents
│   │       ├── freeswitch_voicemail_msgs
│   │       ├── gateway_headers
│   │       ├── gateway_parameters
│   │       ├── gateways
│   │       ├── gateway_settings
│   │       ├── gemeinschaft_setups
│   │       ├── generic_files
│   │       ├── group_memberships
│   │       ├── group_permissions
│   │       ├── groups
│   │       ├── gs_cluster_sync_log_entries
│   │       ├── gs_nodes
│   │       ├── gs_parameters
│   │       ├── gui_functions
│   │       ├── hunt_group_members
│   │       ├── hunt_groups
│   │       ├── intruders
│   │       ├── layouts
│   │       ├── manufacturers
│   │       ├── notifications
│   │       ├── page
│   │       │   └── docu
│   │       ├── pager_group_destinations
│   │       ├── pager_groups
│   │       ├── parking_stalls
│   │       ├── phone_book_entries
│   │       ├── phone_books
│   │       ├── phone_models
│   │       ├── phone_number_ranges
│   │       ├── phone_numbers
│   │       ├── phones
│   │       ├── phone_sip_accounts
│   │       ├── restore_jobs
│   │       ├── ringtones
│   │       ├── route_elements
│   │       ├── sessions
│   │       ├── shared
│   │       ├── sim_card_providers
│   │       ├── sim_cards
│   │       ├── sip_accounts
│   │       ├── sip_domains
│   │       ├── softkeys
│   │       ├── switchboard_entries
│   │       ├── switchboards
│   │       ├── tenants
│   │       ├── trigger
│   │       ├── user_group_memberships
│   │       ├── user_groups
│   │       ├── users
│   │       ├── voicemail_accounts
│   │       ├── voicemail_messages
│   │       ├── voicemail_settings
│   │       └── whitelists
│   ├── config
│   │   ├── environments
│   │   ├── initializers
│   │   └── locales
│   │       ├── carrierwave
│   │       └── views
│   │           ├── access_authorizations
│   │           ├── acd_agents
│   │           ├── acd_callers
│   │           ├── addresses
│   │           ├── automatic_call_distributors
│   │           ├── backup_jobs
│   │           ├── call_forward_cases
│   │           ├── call_forwards
│   │           ├── call_histories
│   │           ├── call_routes
│   │           ├── calls
│   │           ├── callthroughs
│   │           ├── conference_invitees
│   │           ├── conferences
│   │           ├── config_snom
│   │           ├── extension_modules
│   │           ├── fax_accounts
│   │           ├── fax_documents
│   │           ├── gateway_headers
│   │           ├── gateway_parameters
│   │           ├── gateways
│   │           ├── gateway_settings
│   │           ├── gemeinschaft_setups
│   │           ├── generic_files
│   │           ├── group_memberships
│   │           ├── group_permissions
│   │           ├── groups
│   │           ├── gs_cluster_sync_log_entries
│   │           ├── gs_nodes
│   │           ├── gs_parameters
│   │           ├── gui_functions
│   │           ├── hunt_group_members
│   │           ├── hunt_groups
│   │           ├── intruders
│   │           ├── manufacturers
│   │           ├── notifications
│   │           ├── pager_group_destinations
│   │           ├── pager_groups
│   │           ├── pages
│   │           ├── parking_stalls
│   │           ├── phone_book_entries
│   │           ├── phone_books
│   │           ├── phone_models
│   │           ├── phone_number_ranges
│   │           ├── phone_numbers
│   │           ├── phones
│   │           ├── phone_sip_accounts
│   │           ├── restore_jobs
│   │           ├── ringtones
│   │           ├── route_elements
│   │           ├── sessions
│   │           ├── sim_card_providers
│   │           ├── sim_cards
│   │           ├── sip_accounts
│   │           ├── sip_domains
│   │           ├── softkeys
│   │           ├── switchboard_entries
│   │           ├── switchboards
│   │           ├── tenants
│   │           ├── user_group_memberships
│   │           ├── user_groups
│   │           ├── users
│   │           ├── voicemail_accounts
│   │           ├── voicemail_messages
│   │           ├── voicemail_settings
│   │           └── whitelists
│   ├── db
│   │   ├── migrate
│   │   └── to-dos
│   ├── lib
│   │   ├── assets
│   │   ├── generators
│   │   │   └── nifty
│   │   │       ├── authentication
│   │   │       │   └── templates
│   │   │       │       ├── tests
│   │   │       │       │   ├── rspec
│   │   │       │       │   ├── shoulda
│   │   │       │       │   └── testunit
│   │   │       │       └── views
│   │   │       │           ├── erb
│   │   │       │           └── haml
│   │   │       ├── config
│   │   │       │   └── templates
│   │   │       ├── layout
│   │   │       │   └── templates
│   │   │       └── scaffold
│   │   │           └── templates
│   │   │               ├── actions
│   │   │               ├── tests
│   │   │               │   ├── rspec
│   │   │               │   │   └── actions
│   │   │               │   ├── shoulda
│   │   │               │   │   └── actions
│   │   │               │   └── testunit
│   │   │               │       └── actions
│   │   │               └── views
│   │   │                   └── haml
│   │   ├── phone_controllers
│   │   ├── tasks
│   │   └── templates
│   │       └── erb
│   │           └── scaffold
│   ├── log -> /var/log/gemeinschaft
│   ├── misc
│   │   ├── freeswitch
│   │   │   ├── conf
│   │   │   └── scripts
│   │   │       ├── common
│   │   │       ├── configuration
│   │   │       ├── dialplan
│   │   │       ├── event
│   │   │       └── phones
│   │   └── mon_ami
│   ├── public
│   │   ├── assets
│   │   │   ├── docu
│   │   │   ├── icons
│   │   │   ├── phones
│   │   │   │   └── snom
│   │   │   ├── screencasts
│   │   │   │   └── de
│   │   │   │       └── firmen_sip_account_und_telefon_anlegen
│   │   │   ├── screenshots
│   │   │   └── sextant
│   │   ├── images
│   │   │   ├── fallback
│   │   │   └── snom
│   │   ├── js
│   │   │   └── libs
│   │   │       └── moment
│   │   │           └── lang
│   │   └── uploads
│   │       ├── backup_job
│   │       │   └── backup_file
│   │       │       ├── 1
│   │       │       └── 2
│   │       └── tmp
│   ├── script
│   ├── test
│   │   ├── factories
│   │   ├── fixtures
│   │   ├── functional
│   │   │   └── api
│   │   ├── integration
│   │   ├── performance
│   │   └── unit
│   │       ├── api
│   │       └── helpers
│   │           └── api
│   ├── tmp
│   │   ├── cache
│   │   │   ├── assets
│   │   │   │   ├── C2F
│   │   │   │   │   └── 580
│   │   │   │   ├── C54
│   │   │   │   │   └── D80
│   │   │   │   ├── C63
│   │   │   │   │   └── A10
│   │   │   │   ├── C7A
│   │   │   │   │   └── 850
│   │   │   │   ├── C7B
│   │   │   │   │   └── 090
│   │   │   │   ├── C7C
│   │   │   │   │   └── F40
│   │   │   │   ├── C80
│   │   │   │   │   └── 840
│   │   │   │   ├── C86
│   │   │   │   │   └── E20
│   │   │   │   ├── C88
│   │   │   │   │   └── C70
│   │   │   │   ├── C92
│   │   │   │   │   └── 320
│   │   │   │   ├── C96
│   │   │   │   │   ├── 8E0
│   │   │   │   │   └── E80
│   │   │   │   ├── C97
│   │   │   │   │   └── 870
│   │   │   │   ├── C9D
│   │   │   │   │   └── 2D0
│   │   │   │   ├── C9F
│   │   │   │   │   └── 3C0
│   │   │   │   ├── CA3
│   │   │   │   │   ├── 880
│   │   │   │   │   └── BF0
│   │   │   │   ├── CA9
│   │   │   │   │   └── EF0
│   │   │   │   ├── CAA
│   │   │   │   │   ├── 0D0
│   │   │   │   │   └── E80
│   │   │   │   ├── CAB
│   │   │   │   │   └── 9D0
│   │   │   │   ├── CAC
│   │   │   │   │   └── DA0
│   │   │   │   ├── CB2
│   │   │   │   │   └── 560
│   │   │   │   ├── CB6
│   │   │   │   │   └── A50
│   │   │   │   ├── CB8
│   │   │   │   │   └── EA0
│   │   │   │   ├── CB9
│   │   │   │   │   └── 7E0
│   │   │   │   ├── CBE
│   │   │   │   │   └── 540
│   │   │   │   ├── CBF
│   │   │   │   │   ├── 3B0
│   │   │   │   │   └── 4D0
│   │   │   │   ├── CC0
│   │   │   │   │   └── 290
│   │   │   │   ├── CC1
│   │   │   │   │   └── 600
│   │   │   │   ├── CC7
│   │   │   │   │   └── 960
│   │   │   │   ├── CCD
│   │   │   │   │   ├── D30
│   │   │   │   │   └── F80
│   │   │   │   ├── CCE
│   │   │   │   │   └── A10
│   │   │   │   ├── CD3
│   │   │   │   │   └── 9B0
│   │   │   │   ├── CD4
│   │   │   │   │   └── F70
│   │   │   │   ├── CD5
│   │   │   │   │   └── 2C0
│   │   │   │   ├── CD7
│   │   │   │   │   └── 760
│   │   │   │   ├── CD8
│   │   │   │   │   └── 370
│   │   │   │   ├── CDB
│   │   │   │   │   └── 7B0
│   │   │   │   ├── CE1
│   │   │   │   │   └── 2B0
│   │   │   │   ├── CE2
│   │   │   │   │   └── DE0
│   │   │   │   ├── CE3
│   │   │   │   │   └── 870
│   │   │   │   ├── CE4
│   │   │   │   │   └── 850
│   │   │   │   ├── CE8
│   │   │   │   │   ├── 480
│   │   │   │   │   └── 5E0
│   │   │   │   ├── CEA
│   │   │   │   │   └── 0C0
│   │   │   │   ├── CEC
│   │   │   │   │   ├── EF0
│   │   │   │   │   └── F50
│   │   │   │   ├── CED
│   │   │   │   │   └── 370
│   │   │   │   ├── CF0
│   │   │   │   │   └── 0F0
│   │   │   │   ├── CF5
│   │   │   │   │   └── B20
│   │   │   │   ├── CF8
│   │   │   │   │   └── 030
│   │   │   │   ├── CFF
│   │   │   │   │   └── 3A0
│   │   │   │   ├── D01
│   │   │   │   │   ├── 8C0
│   │   │   │   │   └── E30
│   │   │   │   ├── D02
│   │   │   │   │   └── C00
│   │   │   │   ├── D04
│   │   │   │   │   └── DA0
│   │   │   │   ├── D05
│   │   │   │   │   └── 7E0
│   │   │   │   ├── D07
│   │   │   │   │   └── 3D0
│   │   │   │   ├── D08
│   │   │   │   │   └── 5C0
│   │   │   │   ├── D0D
│   │   │   │   │   └── 930
│   │   │   │   ├── D11
│   │   │   │   │   └── D90
│   │   │   │   ├── D13
│   │   │   │   │   └── 990
│   │   │   │   ├── D14
│   │   │   │   │   └── 6E0
│   │   │   │   ├── D17
│   │   │   │   │   └── B10
│   │   │   │   ├── D19
│   │   │   │   │   └── 060
│   │   │   │   ├── D1C
│   │   │   │   │   └── 510
│   │   │   │   ├── D1D
│   │   │   │   │   ├── 270
│   │   │   │   │   └── 2F0
│   │   │   │   ├── D25
│   │   │   │   │   └── C80
│   │   │   │   ├── D26
│   │   │   │   │   └── AB0
│   │   │   │   ├── D28
│   │   │   │   │   └── DF0
│   │   │   │   ├── D2C
│   │   │   │   │   └── 860
│   │   │   │   ├── D30
│   │   │   │   │   └── 000
│   │   │   │   ├── D32
│   │   │   │   │   └── A10
│   │   │   │   ├── D38
│   │   │   │   │   ├── 270
│   │   │   │   │   └── DD0
│   │   │   │   ├── D3E
│   │   │   │   │   └── C40
│   │   │   │   ├── D3F
│   │   │   │   │   └── F70
│   │   │   │   ├── D44
│   │   │   │   │   └── A30
│   │   │   │   ├── D47
│   │   │   │   │   └── F80
│   │   │   │   ├── D49
│   │   │   │   │   └── 260
│   │   │   │   ├── D4C
│   │   │   │   │   └── 100
│   │   │   │   ├── D4D
│   │   │   │   │   ├── B00
│   │   │   │   │   └── C40
│   │   │   │   ├── D4E
│   │   │   │   │   └── 1B0
│   │   │   │   ├── D56
│   │   │   │   │   └── 020
│   │   │   │   ├── D59
│   │   │   │   │   └── D80
│   │   │   │   ├── D5A
│   │   │   │   │   └── EA0
│   │   │   │   ├── D5B
│   │   │   │   │   └── 940
│   │   │   │   ├── D60
│   │   │   │   │   └── 4E0
│   │   │   │   ├── D66
│   │   │   │   │   ├── 320
│   │   │   │   │   └── 380
│   │   │   │   ├── D67
│   │   │   │   │   └── 9E0
│   │   │   │   ├── D6A
│   │   │   │   │   ├── 620
│   │   │   │   │   └── 7B0
│   │   │   │   ├── D6D
│   │   │   │   │   ├── 290
│   │   │   │   │   └── C30
│   │   │   │   ├── D6E
│   │   │   │   │   └── 850
│   │   │   │   ├── D6F
│   │   │   │   │   └── B30
│   │   │   │   ├── D70
│   │   │   │   │   └── 540
│   │   │   │   ├── D73
│   │   │   │   │   └── 730
│   │   │   │   ├── D75
│   │   │   │   │   └── F90
│   │   │   │   ├── D77
│   │   │   │   │   └── 3A0
│   │   │   │   ├── D79
│   │   │   │   │   └── 160
│   │   │   │   ├── D7E
│   │   │   │   │   └── 7F0
│   │   │   │   ├── D81
│   │   │   │   │   └── 200
│   │   │   │   ├── D84
│   │   │   │   │   └── 2E0
│   │   │   │   ├── D8A
│   │   │   │   │   └── 2A0
│   │   │   │   ├── D8B
│   │   │   │   │   ├── 200
│   │   │   │   │   └── FC0
│   │   │   │   ├── D8F
│   │   │   │   │   └── 6C0
│   │   │   │   ├── D91
│   │   │   │   │   └── 030
│   │   │   │   ├── D95
│   │   │   │   │   └── A30
│   │   │   │   ├── D96
│   │   │   │   │   └── C50
│   │   │   │   ├── D9E
│   │   │   │   │   └── 530
│   │   │   │   ├── DA7
│   │   │   │   │   └── 630
│   │   │   │   ├── DA9
│   │   │   │   │   └── 7D0
│   │   │   │   ├── DAB
│   │   │   │   │   └── 090
│   │   │   │   ├── DB0
│   │   │   │   │   └── 7E0
│   │   │   │   ├── DB5
│   │   │   │   │   └── 350
│   │   │   │   ├── DB7
│   │   │   │   │   └── 780
│   │   │   │   ├── DB9
│   │   │   │   │   └── BA0
│   │   │   │   ├── DBA
│   │   │   │   │   └── E50
│   │   │   │   ├── DBF
│   │   │   │   │   └── D80
│   │   │   │   ├── DC1
│   │   │   │   │   ├── 560
│   │   │   │   │   └── 630
│   │   │   │   ├── DCB
│   │   │   │   │   └── 2B0
│   │   │   │   ├── DCF
│   │   │   │   │   └── 7D0
│   │   │   │   ├── DD2
│   │   │   │   │   ├── 7E0
│   │   │   │   │   └── 900
│   │   │   │   ├── DD6
│   │   │   │   │   ├── BA0
│   │   │   │   │   └── DB0
│   │   │   │   ├── DDB
│   │   │   │   │   └── 5E0
│   │   │   │   ├── DDC
│   │   │   │   │   ├── 200
│   │   │   │   │   └── 400
│   │   │   │   ├── DDF
│   │   │   │   │   └── 240
│   │   │   │   ├── DE8
│   │   │   │   │   └── 5C0
│   │   │   │   ├── DF5
│   │   │   │   │   └── 1F0
│   │   │   │   ├── DF9
│   │   │   │   │   └── 130
│   │   │   │   ├── E03
│   │   │   │   │   └── 1C0
│   │   │   │   ├── E04
│   │   │   │   │   └── 890
│   │   │   │   ├── E15
│   │   │   │   │   └── 330
│   │   │   │   ├── E18
│   │   │   │   │   └── 9F0
│   │   │   │   ├── E19
│   │   │   │   │   └── 3B0
│   │   │   │   ├── E53
│   │   │   │   │   └── A80
│   │   │   │   ├── E5D
│   │   │   │   │   └── 910
│   │   │   │   ├── E66
│   │   │   │   │   └── C00
│   │   │   │   ├── E67
│   │   │   │   │   └── 5B0
│   │   │   │   ├── E8C
│   │   │   │   │   └── BF0
│   │   │   │   └── E92
│   │   │   │       └── 0C0
│   │   │   └── sass
│   │   │       └── 873560fd160366ba7330aad05f4f408ce99c219d
│   │   └── pids
│   └── vendor
│       ├── assets
│       │   └── stylesheets
│       └── plugins
└── GSE
    ├── bin
    └── lib
        ├── addons
        └── cfg
            ├── any
            │   ├── dyn
            │   │   └── etc
            │   │       ├── apache2
            │   │       │   └── sites-available
            │   │       ├── default
            │   │       ├── dnsmasq.d
            │   │       ├── haproxy
            │   │       ├── samba
            │   │       ├── shorewall
            │   │       ├── shorewall6
            │   │       └── snmp
            │   └── stat
            │       ├── etc
            │       │   ├── apache2
            │       │   │   └── mods-available
            │       │   ├── apt
            │       │   │   └── preferences.d
            │       │   ├── cron.daily
            │       │   ├── dnsmasq.d
            │       │   ├── init.d
            │       │   ├── logrotate.d
            │       │   ├── monit
            │       │   │   └── conf.d
            │       │   ├── mysql
            │       │   │   └── conf.d
            │       │   ├── nginx
            │       │   │   ├── conf.d
            │       │   │   └── sites-available
            │       │   ├── opt
            │       │   │   └── fhem
            │       │   ├── security
            │       │   │   └── limits.d
            │       │   ├── shorewall
            │       │   └── sysctl.d
            │       └── usr
            │           ├── bin
            │           └── share
            │               └── mibs
            ├── rpi
            │   ├── dyn
            │   └── stat
            │       └── etc
            │           ├── init.d
            │           ├── mysql
            │           │   └── conf.d
            │           └── sysctl.d
            └── x86
                ├── dyn
                └── stat
                    ├── boot
                    │   └── grub
                    └── etc
                        └── apt
                            └── sources.list.d

1180 directories
```