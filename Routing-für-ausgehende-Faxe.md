# Gateway wählen
Um ausgehende Faxe immer über eine ISDN-Leitung zu verschicken, fügst du unter $IP/call_routes im Abschnitt "outbound" eine neue Regel an Position 1 hinzu.
* **Table:** outbound
* **Name:** outbound fax
* **Endpoint:** isdn (hier den Namen deines ISDN-Gateways aus dem Dropdown-Menü auswählen)

In der Liste der Routen-Elemente brauchst du möglicherweise mehrere Zeilen:

Das Fax soll als solches erkannt werden:

* **Var in:** auth_account_type
* **Pattern:** ^faxaccount$
* **Action:** match
* **Mandatory:** false

Danach musst du eventuell die Telefonnummern noch ein Format bringen, das das ISDN-Gateway erwartet, z.B. die +49 durch eine 0 ersetzen.