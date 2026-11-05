In Arbeit...

***

### Funktionsweise

Im Wesentlichen wird der zeitliche Ablauf der Daten-Abfrage vom Inverter und vom Powermeter umstrukturiert. Notwendige Warte- oder Einschwingzeiten werden zusammengelegt, wenn möglich. Im Einzelnen kann man das hier nachlesen: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Regelschleife)<br>

Im Betrieb bringt das folgende Vorteile bei der DPL-Regelung:
* Die Regelung wird deutlich schneller. Vor allem Systeme mit mehreren Invertern profitieren.
* Die Reaktionszeit auf eine Bedarfsänderung wird kürzer.
* Die Systemauslastung sinkt. Mehr Rechenzeit für andere Aufgaben.
* Der Funkverkehr zu den Invertern wird reduziert.


***
### Konfiguration
Eigentlich muss nichts konfiguriert werden. Aber, ich empfehle das DTU-Abfrageinterval nicht kleiner als 10s zu setzen.

<img width="600" height="35" alt="grafik" src="https://github.com/user-attachments/assets/ef023bd9-3e3e-4535-81aa-03a88799f1b9" />


***
### Web-UI

Keine Änderungen.


***
### Protokoll

Um weitere Informationen zu erhalten, kann man den 'Dynamic Power Limiter' Logging Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report.

_[Controller] ------------------ DPL Regulation Time Report -----------------<br>_
_[Controller] calculation time: 6ms, [Avg: 5, Min: 4, Max: 1168]<br>_
_[Controller] inverter update time: 536ms, [Avg: 561, Min: 507, Max: 30000]<br>_
_[Controller] power meter sync time: 1500ms, [Avg: 1504, Min: 0, Max: 1726]<br>_
_[Controller] inverter meter time: 60ms, [Avg: 55, Min: 0, Max: 1186]<br>_
_[Controller] power meter time: 11ms, [Avg: 19, Min: 0, Max: 2676]<br>_
_[Controller] power meter interval: 1100ms, [Avg: 1100, Min: 1097, Max: 31701]<br>_
_[Controller]<br>_
_[Controller] average reaction time: 1116<br>_
_[Controller] average wait time: 1578<br>_
_[Controller] average regulation cycle time: 2144<br>_
_[Controller] ---------------------------------------------------------------<br>_


***
### Informationen

Falls sich jemand fragt warum das DTU-Abfrageinterval 10s oder höher sein soll.<br>
Über das DTU-Abfrageinterval werden wie bisher viele Daten von den Invertern abgefragt, z.B. das Grid-Profil oder die Stats.
Der DPL sendet asynchron zum DTU-Abfrageinterval seine Limit-Befehle und jetzt holt er sich auch selbstständig die zeitlich passenden AC-Werte vom Inverter.
Dadurch wird der DPL vom DTU-Abfrageinterval entkoppelt und wir können das Interval wieder auf den Defaultwert von 10s oder höher zurücksetzen.
Das hat auch Vorteile für den DPL, weil der dadurch seine Befehle zum Inverter schneller absetzen kann.

