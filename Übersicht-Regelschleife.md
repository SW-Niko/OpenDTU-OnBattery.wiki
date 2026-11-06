In Arbeit....

***
### Optimierung der Reaktionszeit und der Regelzeit

Die Geschwindigkeit der DPL-Regelschleife kann noch erheblich gesteigert werden. 
Vor allem Systeme mit mehreren Invertern profitieren von den folgenden Optimierungen.

* Synchronisierung der Abfrage von Inverter AC-Power Werten
* Synchronisierung der Powermeter Werte
* Beseitigung der Default-Wartezeiten von Inverter-Befehlen und -Abfragen
* Individuelle Einschwingzeiten für die verschiedenen Geräte
* Start der DPL-Berechnung von einem reinen Zeit-Trigger auf einen Event/Zeit-Trigger umstellen
* Variable Inverter-Einstellzeit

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

**Gegenmaßnahme:**<br>
Es gibt eine sehr einfache Lösung für das Problem indem wir nach jedem Limit-Befehl zusätzlich die Inverter AC-Werte anfordern. 
Damit werden wir unabhängig vom DTU-Interval und erhalten die AC-Werte nach einer definierten kürzeren Zeitdauer.

Man muss nur etwas Zeit zwischen dem Limit-Befehl und der AC-Werte Abfrage einhalten, weil die AC-Messung etwas Zeit benötigt um den Messwert zu bilden.
Wenn man jetzt der Messung eine Einschwingzeit von 0.5s gibt und die Abfrage 0.5s dauert, dann landet man bei einer festen Zeitdauer von 1s.
Und das unabhängig davon wie viele Inverter vorhanden sind.

<img width="700" height="260" alt="grafik" src="https://github.com/user-attachments/assets/a04b6494-832c-473d-ad5b-20d83aa90eb7" />


Wenn jetzt alle 3 Inverter ein neues Limit einstellen müssen dann dauert es insgesamt 1.5s.

<Bild>

Die Asynchrone Abfrage der AC-Werte bringt noch einen weiteren Vorteil. Die Regelung läuft dann unabhängig vom DTU-Interval. Man kann und sollte dann auch das Interval auf seinen Defaultwert von 10s oder höher zurückstellen. Dadurch sinkt die Funkbelastung im System ohne Nachteile auf die Regelung.


***
### Optimierung 2: Synchronisierung der Powermeter Werte

Auch einige Powermeter können auf eine Limit-Änderung synchronisiert werden.
Dadurch kann man die Einschwingzeit des Powermeters, der Inverter AC-Messungen und der Batterie-Messung quasi parallel ablaufen lassen.

<Bild>

**Gegenmaßnahme:**<br>
Das gibt es bereits.  Siehe: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Regelungsgeschwindigkeit#synchronisation-powermeter---inverter)<br>

Das ergibt eine gute zeitliche Synchronisierung der Messungen.

<img width="450" height="200" alt="grafik" src="https://github.com/user-attachments/assets/934d882b-f81d-461f-b365-2bfeacfa049e" />

Das Gerät mit der längsten Einschwingzeit bestimmt den Lese-Zeitpunkt.

***
### Optimierung 3: Beseitigung der Default-Wartezeiten von Inverter-Befehlen und -Abfragen

Mit der Änderung "Earl Return" im Upstream-Projekt entfallen feste Wartezeiten bei den Inverter-Befehlen.
Das gibt nochmal enorme Zeitvorteile, weil man Einschwingzeiten von mehreren Invertern quasi zusammenfassen kann.

**Gegenmaßnahme:**<br>
Die Zeit für einen Limit-Befehl setzt sich aus der Kommunikationszeit und der Einschwingzeit zusammen. Momentan sind das fest 2s.
Mit "Early Return" entfällt die vordefinierte Einschwingzeit. Damit kann man Limit-Befehle an mehrere Inverter schnell hintereinander senden und dann anschließend die Einschwingzeit nur einmal abwarten. Die Kommunikation zum Inverter dauert ca 100ms.

Wenn wir bei dem Beispiel mit 3 Invertern bleiben und auf allen 3 Invertern ein neues Limit einstellen dann ergibt sich:
"Feste Wartezeit": 3 x 2s = 6s
"Early Return": 3 x 0.1s + 2s = 2.3s

<img width="500" height="120" alt="grafik" src="https://github.com/user-attachments/assets/156eb68e-55a2-4f26-b950-c4f64f6dab33" />


***
### Optimierung 4: Individuelle Einschwingzeiten für die verschiedenen Geräte

In der Regelschleife sind teilweise feste Wartezeiten hinterlegt. Zum Beispiel beträgt die Einschwingzeit für alle Arten von Powermetern 2s.
Wenn man ein schnelles Powermeter hat dann reichen vielleicht 100ms oder wenn die Daten über MQTT kommen dann sind vielleicht 3-4s besser.

**Gegenmaßnahme:**<br>
Die Einschwingzeiten sollen bei den Geräten sein und wenn nötig auch einstellbar. 
Für ein HTTP/Json Powermeter gibt es das schon: Siehe: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Regelungsgeschwindigkeit#settling-time)<br>
 
***
### Optimierung 5: Start der DPL-Berechnung von einem reinen Zeit-Trigger auf einen Event/Zeit-Trigger umstellen

Bei einem reinen Zeittrigger verlieren wir immer etwas Zeit, weil zwischen dem Zeitpunkt, an dem wir einen neuen Powermeter-Wert haben bis zu dem Zeitpunkt, an dem wir eine neue DPL Berechnung machen, immer erst den Zeittrigger abwarten. 

**Gegenmaßnahme:**<br>
Gibt es ebenfalls schon: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Regelungsgeschwindigkeit#stable-time)<br>

***
### Optimierung 6: Variable Inverter-Einstellzeit

Der Inverter benötigt für das Einstellen eines neuen Limits etwas Zeit. Er arbeitet mit einer konstanten Änderungsgeschwindigkeit (PRR) die im Grid-Profil hinterlegt ist. Je höher die Limit-Änderung ist desto mehr Zeit benötigt er.

**Gegenmaßnahme:**<br>
Die Einstellzeit automatisch an die Höhe der Limit-Änderung anpassen. 

 