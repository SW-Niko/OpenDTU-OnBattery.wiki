In Arbeit ...


***
### Funktionsweise

Die 'Adaptive Transfer Funktion' beseitigt das Problem mit der fehlerhaften Linearität.

Und das funktioniert folgendermaßen:

* Wir sammeln Limit-Werte und die zugehörigen AC-Messwerte
* Daraus bilde wir eine Korrekturtabelle
* Die ATF berechnet mit Hilfe der Korrekturtabelle den gesuchten Gegenwert Für ein gegebenes Limit kann der zugehörige Leistungswert berechnet werden und für einen gegebenen Leistungswert kann das zugehörige Limit berechnet werden.
* Jeder neue Messwert verändert die Korrekturtabelle.
* Die Korrekturtabelle wird mit der Zeit immer genauer und passt sich laufend an Temperatur, Batteriespannung oder andere Faktoren an.

Aber es gibt eine Einschränkung. Damit die Korrekturtabelle gebildet werden kann wird die korrekte Ausgangsleistung des Inverters benötigt. 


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

Um weitere Informationen zu erhalten kann man den DPL Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.

<br>
