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
### Optimierung 1: Synchronisierung der Abfrage von Inverter AC-Power Werten

In der aktuellen Implementierung werden die AC-Werte in einem konstanten Interval abgefragt. 
Eine Limit-Änderung über den DPL läuft aber asynchron zum Interval und dadurch hängt es vom Zufall ab, wann neue AC-Werte zur Verfügung stehen.
Dabei gibt es eine minimale Zeitdauer (0s) und eine maximale Zeitdauer (Interval x Inverter-Anzahl). Durchschnittlich dauert es (Interval x Inverter-Anzahl) / 2 bis der Wert ankommt.
Beispiel: Bei einem DTU-Interval von 5s und 3 Invertern also durchschnittlich 7.5s und maximal 15s.   

Lösung:
Es gibt eine sehr einfache Lösung für das Problem indem wir nach jedem Limit-Befehl zusätzlich die Inverter AC-Werte anfordern. 
Damit werden wir unabhängig vom DTU-Interval und erhalten die AC-Werte nach einer definierten kürzeren Zeitdauer.

Man muss nur etwas Zeit zwischen dem Limit-Befehl und der AC-Werte Abfrage einhalten, weil die AC-Messung etwas Zeit benötigt um den Messwert zu bilden.
Wenn man jetzt der Messung eine Einschwingzeit von 0.5s gibt und die Abfrage 0.5s dauert, dann landet man bei einer festen Zeitdauer von 1s.
Und das unabhängig davon wie viele Inverter vorhanden sind.

<Bild>

Wenn jetzt alle 3 Inverter ein neues Limit einstellen müssen dann dauert es insgesamt 1.5s.

<Bild>

Die Asynchrone Abfrage der AC-Werte bringt noch einen weiteren Vorteil. Die Regelung läuft dann unabhängig vom Inverter Interval. Man kann und sollte dann auch das Interval auf seinen Defaultwert von 10s oder höher zurückstellen.
Dadurch sinkt die Funkbelastung im System ohne Nachteile auf die Regelung.


 

 