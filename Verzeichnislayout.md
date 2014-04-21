Ordnerstruktur für deutsche Version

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
>>>>>>>> Many cache folders <<<<<<<<<<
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
>>>>>>>> Many cache folders <<<<<<<<<<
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