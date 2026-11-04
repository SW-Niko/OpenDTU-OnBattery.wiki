In Arbeit....

***
### Optimierung der Reaktionszeit und der Regelzeit

Die Geschwindigkeit der DPL-Regelschleife kann noch erheblich gesteigert werden. 
Vor allem Systeme mit mehreren Invertern profitieren von den folgenden Optimierungen.

* Synchronisierung der Abfrage von Inverter AC-Power Werten
* Synchronisierung der Powermeter Werte
* Beseitigung der Default-Wartezeiten von Inverter-Befehlen und -Abfragen
* Individuelle Einschwingzeiten für die verschiedenen Geräte
* Umstellen DPL-Berechnung von einem reinen Zeit-Trigger auf einen Event/Zeit-Trigger

Bevor ich jetzt tiefer auf die einzelnen Optimierungen eingehe gebe ich noch einen Ausblick was am Ende dabei herauskommt.

**"Die Regelgeschwindigkeit fällt unter 4 Sekunden ganz egal wie viele Inverter geregelt werden"**

Jetzt muss ich noch kurz erklären was ich unter Reaktionszeit und Regelzeit verstehe.

* Die Reaktionszeit. 
Das ist die Zeit zwischen einer Bedarfsleistungsänderung bis zum Einstellen des neuen Inverter-Limits.
Die Reaktionszeit wird maßgeblich über das Powermeter definiert, aber auch andere Faktoren wie die Stable-Time spielen eine Rolle.
Das habe ich schon mal vor einiger Zeit zusammengefasst: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Regelungsgeschwindigkeit)
Die Reaktionszeit definiert wie schnell das System eine Leistungsänderung ausregeln kann.

* Die Regelzeit. 
Also die Zeit zwischen einer Bedarfsleistungsänderung und dem Zeitpunkt an dem erneut auf eine Bedarfsleistungsänderung reagiert werden kann.
Die Regelzeit ist einfach gesagt die Reaktionszeit + Inverter Einstellzeit + Powermeter Einschwingzeit.
Die Regelzeit definiert die Grenze bis zu der das System einer Intervallast gerade noch folgen kann.  

***
### Synchronisierung der Inverter Daten

Aktuell gibt ein konstantes Interval, in dem verschiedene Daten von den Invertern abgefragt werden. Dazu gehört auch die AC-Ausgangsleistung, die für die DPL-Regelschleife sehr wichtig ist. Dieses konstante Interval wird nur durch vom DPL verursachte Limit-Befehle unterbrochen.
Mit anderen Worten, die Limit-Befehle sind nicht synchron zum normalen Interval. Ja nach dem wie sie zeitlich mit dem Interval zusammenkommen dauert es manchmal länger bis die neue AC-Ausgangsleitung zur Verfügung steht.

<Bild einfügen>

 

 