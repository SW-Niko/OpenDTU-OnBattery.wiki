In Arbeit...

***
### Funktionsweise

Die 'Flicker Zone Detection' erkennt automatisch den Übergangsbereich und verhindert eine Ansteuerung in diesem Bereich.

Im Betrieb bringt FZD folgende Vorteile bei der DPL-Regelung:

* Unterdrückt periodisches Schwingen zwischen 2 Werten.
* Verhindert Warnungen wie: "expected limit of 14.5 % and actual limit of 16.8 % mismatch by more than 2 %, is the DPL in exclusive control over the inverter?"


***
### Konfiguration

Wenn 'ATF' über die Einstellungen -> Dynamic Power Limiter aktiviert wurde ist 'FZD' auch aktiv.


***
### Web-UI

Keine Anzeige über die Web-UI.

***
### Protokoll

Um weitere Informationen zu erhalten, kann man den 'Hoymiles ATF' Logging Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report. Stellt man den Level auf 'Verbose', dann wird zusätzlich noch die Korrekturtabelle ausgegeben.

ATF: [HM-300] ------------------------- ATF Report --------------------------<br>
ATF: [HM-300] Inverter name: HM-300, Nominal power: 300W<br>
ATF: [HM-300] Data source: Initialized by runtime values<br>
ATF: [HM-300] Data safety range faults: 1, Last fault: 0W [Min: 6W, Max: 42W, Limit: 8.0%]<br>
ATF: [HM-300] Data array increasing: Yes<br>
ATF: [HM-300] Maximum deviation ATF <-> Linear: 82.3W [limit: 76%]<br>
ATF: [HM-300] ---------------------------------------------------------------<br>

***
### Informationen

ATF funktioniert nicht ohne korrekte Korrekturtabelle. Damit möglichst keine falschen Werte aufgenommen werden, gibt es einen vordefinierten Sicherheitsbereich der automatisch aus der Inverter Nennleistung abgeleitet wird
