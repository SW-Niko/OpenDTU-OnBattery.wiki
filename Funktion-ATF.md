In Arbeit ...


***
### Funktionsweise

Die 'Adaptive Transfer Funktion' ist in der Lage, die fehlerhafte Übertragungsfunktion der Inverter zu korrigieren. 
Dabei wird die lineare Umrechnung von Limit zu Leistung, oder von Leistung zu Limit, durch einen neue Berechnungsmethode (ATF) ersetzt.


Und das funktioniert folgendermaßen:

* Wir sammeln Limit-Werte und die zeitlich zugehörigen AC-Messwerte aus dem laufen Betrieb.
* Mit diesen Wertepaaren bilden wir eine Korrekturtabelle mit 101 Werten.
* Die ATF berechnet mit Hilfe der Korrekturtabelle und einer linearen Interpolation den gesuchten Wert. Für ein gegebenes Limit kann der zugehörige Leistungswert berechnet werden und für einen gegebenen Leistungswert kann das zugehörige Limit berechnet werden.
* Jedes neue Wertepaar wird, mit einer gewichteten Mittelwertebildung, in die Korrekturtabelle eingepflegt.
* Die Korrekturtabelle wird mit der Zeit immer genauer und passt sich laufend an Temperatur, Batteriespannung oder andere Faktoren an.


Damit die Korrekturtabelle gebildet werden kann, wird die korrekte AC-Ausgangsleistung des Inverters benötigt. Wir wissen aber, das HM-Inverter an einer 24VDC Batterie, mitunter falsche Messwerte liefert. In diesem Fall wird zusätzlich noch ein externes Inverter-Meter benötigt. Bei HM-Invertern an 48V und bei HMS-Invertern sollte die interne AC-Messung des Inverters ausreichend genau sein.

Momentan kann die Funktion nur für Batterie-Inverter freigegeben werden. Bei SmartSolar-Inverten und Solar-Invertern ist nicht gewährleistet das Limit und AC-Leistung ein verwertbares Wertepaar liefern. 


***
### Konfiguration

Konfiguriert wird 'ATF' über Einstellungen -> Dynamic Power Limiter.

<img width="600" height="110" alt="grafik" src="https://github.com/user-attachments/assets/09ce65b4-fd13-41c2-83c2-e6e174e31617" />

<br>
<br>
<br>

| Element | Beschreibung |
| --      | --           |
| **Aktiviere ATF** | Aktiviert ATF für den Inverter. Maximal können 4 Inverter die ATF-Funktion nutzen |

<br>

Nach dem ersten Aktivieren von ATF dauert es einige Zeit, (Stunden) bis die Korrekturtabelle aus dem laufenden Betrieb gebildet wird. Die Daten werden auch im Runtime-File gespeichert und stehen dann bei jedem Neustart wieder sofort zur Verfügung.

***
### Anzeige

Wenn ATF für einen Inverter aktiviert ist, wird in der Web-UI das linear berechnete Limit durch das ATF Limit ersetzt.

<img width="300" height="100" alt="grafik" src="https://github.com/user-attachments/assets/3b0107ee-3226-4723-9129-e1f01f283816" />


***
### Logging

Um weitere Informationen zu erhalten, kann man den 'Hoymiles ATF' Logging Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report.
Stellt man den Level auf 'Verbose', dann wird zusätzlich noch die Korrekturtabelle ausgegeben.

_ATF: [112182xxxxxx] ------------------------- ATF Report --------------------------_<br>
_ATF: [112182xxxxxx] Inverter serial: 112182xxxxxx, Nominal power: 300W_<br>
_ATF: [112182xxxxxx] Data source: Initialized by runtime values_<br>
_ATF: [112182xxxxxx] New data out of range faults: 0 [Limit: 0.0%, New value: 0W, Linear: 0W]_<br>
_ATF: [112182xxxxxx] Data average warnings: 0 [New data: 0.0W, ATF data: 0.0W]_<br>
_ATF: [112182xxxxxx] Data array increasing: Yes_<br>
_ATF: [112182xxxxxx] Maximum deviation compared to linear formula: 42.2W [limit: 78%]_<br>
_ATF: [112182xxxxxx] ---------------------------------------------------------------_<br>

Die letzte Zeile ist auch die Interessanteste. Sie gibt die maximale Abweichung zwischen den ATF-Daten und den linear berechneten Werten an.
Wenn der Wert klein ist, dann hat der Inverter eine ausreichend lineare Übertragungsfunktion und man benötigt kein ATF.

<br>
