In Arbeit ...


***
### Funktionsweise

Die 'Adaptive Transfer Funktion' ist in der Lage, die fehlerhafte Übertragungsfunktion der Inverter zu umgehen. 
Dabei wird die lineare Umrechnung von Limit zu Leistung, oder von Leistung zu Limit, durch einen neue Berechnungsmethode (ATF) ersetzt.


Und das funktioniert folgendermaßen:

* Wir sammeln Limit-Werte und die zeitlich zugehörigen AC-Messwerte aus dem laufen Betrieb
* Mit diesen Wertepaaren bilden wir eine Korrekturtabelle
* Die ATF berechnet mit Hilfe der Korrekturtabelle den gesuchten Wert. Für ein gegebenes Limit kann der zugehörige Leistungswert berechnet werden und für einen gegebenen Leistungswert kann das zugehörige Limit berechnet werden.
* Jedes neue Wertepaar wird in die Korrekturtabelle eingepflegt.
* Die Korrekturtabelle wird mit der Zeit immer genauer und passt sich laufend an Temperatur, Batteriespannung oder andere Faktoren an.

**Achtung:**<br>
Damit die Korrekturtabelle gebildet werden kann, wird die korrekte AC-Ausgangsleistung des Inverters benötigt. Wir wissen aber, das HM-Inverter an einer 24VDC Batterie, mitunter einen falschen Messwert liefern. In diesem Fall wird zusätzlich noch ein externes Inverter-Meter benötigt. Bei bei HM-Invertern an 48V und bei HMS-Invertern sollte die interne AC-Messung des Inverters ausreichend genau sein.

Momentan kann die Funktion auch nur für Batterie-Inverter freigegeben werden. Bei SmartSolar-Inverten und Solar-Invertern ist nicht gewährleistet das Limit und AC-Leistung synchron sind. 


***
### Konfiguration von ATF

Konfiguriert wird 'ATF' über Einstellungen -> Dynamic Power Limiter.

<img width="600" height="110" alt="grafik" src="https://github.com/user-attachments/assets/09ce65b4-fd13-41c2-83c2-e6e174e31617" />

<br>
<br>
<br>

| Element | Beschreibung |
| --      | --           |
| **Aktiviere ATF** | Aktiviert ATF für den Inverter. Maximal können 4 Inverter die Funktion nutzen |

Nach dem ersten Aktivieren der Funktion dauert es einige Zeit (Stunden) bis die Korrekturtabelle aus dem laufenden Betrieb gebildet wird. Die Daten werden auch im Runtime-File gespeichert und stehen dann bei jedem Neustart sofort zur Verfügung.

<br>

***
### Logging

Um weitere Informationen zu erhalten kann man den DPL Logging Level auf Info stellen. Man bekommt dann einmal in der Minute einen Report.

<br>
