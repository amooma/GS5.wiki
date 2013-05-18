Die Provisioning Templates sind bei GS 5.1.2 unter /opt/GS5/app/views zu finden:
* config_polycom/
* config_siemens/
* config_snom/

**snom**

Das zentrale Template ist show.xml.haml, wobei das Dateiformat unter http://haml.info/ dokumentiert ist.
Will man beispielsweise seine Snoms dazu bringen SIP über TLS zu verwenden, dann ist die Zeile für den SIP Proxy user_outbound wie folgt zu ändern:

%user_outbound{:idx => index, :perm => 'R'}= sip_account[:outbound] + ':5061;transport=tls'

Man kann mit dieser Datei praktisch alle globalen Einstellungen für die Snoms vornehmen.
