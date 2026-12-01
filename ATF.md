***
### Funktionsweise

Die 'Adaptive Transfer Funktion' (ATF) ist in der Lage, die fehlerhafte Übertragungsfunktion eines Inverters zu korrigieren. 
Dabei wird die lineare Umrechnung von Limit zu Leistung, oder von Leistung zu Limit, durch eine neue Berechnungsmethode ersetzt.

**Im Betrieb bringt ATF folgende Vorteile bei der DPL-Regelung:**
* Die Regelung geht schneller, weil bei jedem Regelschritt die gewünschte Inverter Ausgangsleistung sofort erreicht wird und nicht 2 oder 3 zusätzliche Regelschritte benötigt werden.
* Vermeiden von Überschwingen und Unterschwingen.
* Unterdrückt periodisches Schwingen zwischen 2 Werten.
* Erlaubt die Leistungs-Toleranz enger zu fassen und verbessert damit die Import/Export Bilanz ins 230V-Netz.
* Die untere Inverter Leistungsgrenze kann weiter abgesenkt werden.


Und das funktioniert folgendermaßen:

* ATF sammelt Limit-Werte und die zeitlich zugehörigen AC-Leistungs-Werte aus dem laufen Betrieb.
* Mit diesen Wertepaaren bildet ATF eine Korrekturtabelle mit 101 Werten.
* ATF berechnet mit Hilfe der Korrekturtabelle und einer Interpolation den gesuchten Wert. Für ein gegebenes Limit kann der zugehörige Leistungswert berechnet werden und für einen gegebenen Leistungswert kann das zugehörige Limit berechnet werden.
* Jedes neue Wertepaar wird, mit einer gewichteten Mittelwertebildung, in die Korrekturtabelle eingepflegt.
* Die Korrekturtabelle wird mit der Zeit immer genauer und passt sich laufend an Temperatur, Batteriespannung oder andere Faktoren an.


Damit die Korrekturtabelle gebildet werden kann, wird die korrekte AC-Ausgangsleistung des Inverters benötigt. Wir wissen aber, das HM-Inverter an einer 24VDC Batterie, mitunter falsche Messwerte liefert. In diesem Fall wird zusätzlich noch ein externes Inverter-Meter benötigt. Bei HM-Invertern an 48V und bei HMS-Invertern an 24V/48V sollte die interne AC-Messung des Inverters ausreichend genau sein.

Momentan kann ATF nur für Batterie-Inverter verwendet werden. Bei SmartBuffer-Inverten und Solar-Invertern ist nicht gewährleistet das Limit und AC-Leistung ein verwertbares Wertepaar bilden. 

Nach dem erstmaligen Aktivieren von ATF dauert es einige Zeit, (Minuten/Stunden) bis die Korrekturtabelle aus dem laufenden Betrieb gebildet wird. Die gesammelten Daten werden im Runtime-File gespeichert und werden bei einem Neustart eingelesen und verwendet.

Tipp:
Wenn man sich nicht sicher ist, ob der Inverter ATF benötigt oder nicht, dann einfach mal für 1-2 Tage aktivieren und im Protokoll den Report überprüfen.
Dort wird unter anderem auch die maximale Abweichung vom linearen Wert angezeigt. Wer es noch genauer wissen will, kann die ATF Daten auch aus dem Protokoll oder aus dem Runtime File in eine Tabellenkalkulation kopieren. (Siehe Beispiel unten)

***
### Konfiguration

Konfiguriert wird 'ATF' über Einstellungen -> Dynamic Power Limiter.

<img width="600" height="110" alt="grafik" src="https://github.com/user-attachments/assets/09ce65b4-fd13-41c2-83c2-e6e174e31617" />

<br>
<br>
<br>

| Element | Beschreibung |
| --      | --           |
| **Aktiviere ATF** | Aktiviert ATF. Maximal können 4 Inverter die ATF-Funktion nutzen |


***
### Web-UI

Wenn ATF für einen Inverter aktiviert ist, wird in der Web-UI in der Inverter Kopfzeile, das über ATF berechnete Limit angezeigt.

<img width="300" height="100" alt="grafik" src="https://github.com/user-attachments/assets/3b0107ee-3226-4723-9129-e1f01f283816" />


***
### Protokoll

Um weitere Informationen zu erhalten, kann man den 'Hoymiles ATF' Logging Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report.
Stellt man den Level auf 'Verbose', dann wird zusätzlich noch die Korrekturtabelle ausgegeben.

_ATF: [HM-300] ------------------------- ATF Report --------------------------_<br>
_ATF: [HM-300] Inverter name: HM-300, Nominal power: 300W_<br>
_ATF: [HM-300] Data source: Initialized by runtime values_<br>
_ATF: [HM-300] Data safety range faults: 1, Last fault: 0W (Min: 6W, Max: 42W, Limit: 8.0%)_<br>
_ATF: [HM-300] Data array increasing: Yes_<br>
_ATF: [HM-300] Maximum deviation ATF <-> Linear: 82.3W (limit: 76%)_<br>
_ATF: [HM-300] ---------------------------------------------------------------_<br>

Die letzte Zeile ist auch die Interessanteste. Sie gibt die maximale Abweichung zwischen den ATF-Daten und den linear berechneten Werten an.
Wenn der Wert klein ist, dann hat der Inverter eine ausreichend lineare Übertragungsfunktion und man benötigt eigentlich kein ATF.


***
### Hinweise

ATF funktioniert nicht ohne korrekte Korrekturtabelle. Damit möglichst keine falschen Werte aufgenommen werden, gibt es einen vordefinierten Sicherheitsbereich, der automatisch aus der Inverter Nennleistung abgeleitet wird.

<img width="600" height="450" alt="grafik" src="https://github.com/user-attachments/assets/f9fb5dd0-1d49-4f16-8781-9a03a441d9c5" />

Werte außerhalb des Sicherheitsbereich werden verworfen. Im Report wird die Anzahl der Fehler und die letzten fehlerhaften Daten angezeigt.
Falls die Anzahl der Fehler über einen Tag 100 und mehr beträgt, dann bitte mich benachrichtigen.

Die falschen Messwerte werden unter anderem durch eine teilweise zu geringe Einschwingzeit für die Inverter AC-Messung erzeugt.
Mit der brandneuen [DPL Regelschleife](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Regelschleife wird das Problem behoben. 

Wie schon erwähnt, funktioniert ATF nicht für SmartBuffer-Inverter und Solar-Inverter. Bei dieser Betriebsart habe ich noch keine zuverlässige Methode gefunden, ob eine abweichende kleinere AC-Leistung durch einen Linearitätsfehler oder durch mangelnde Energie verursacht wird.
Solange es dafür keine Lösung gibt, bleibt ATF für SmartBuffer-Inverter und Solar-Inverter gesperrt.
  

 