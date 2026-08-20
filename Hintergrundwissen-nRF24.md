Auf dieser Seite fasse ich mal meine Erkenntnisse mit der nRF-Kommunikation zusammen.

Wie das ganze im Prinzip funktioniert kann man hier [Gazell Link Layer](https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/gazell/gzll.html) nachlesen.

Hoymiles verwendet dazu folgende Rahmendaten:
* timeslot: 2596us
* channelslot: 2 x timeslots
* 5 channel frequencies: 03, 23, 40, 61, 75
* channel order: 03, 23, 40, 61, 75, 03, 23, 40 usw.
* 5 x 2 timeslots per channel when out of sync


***
Änderungen

* Den channelslot von 4000us auf 5192us (2 x 2596us) erhöht
* Senden an den Inverter erfolgt jetzt synchron zum timeslot
* Beim Empfangen wird der timeslot besser eingehalten
* Wenn beim Senden ein Acknowledge zurückkommt erfolgt wie Synchronisierung auf die Übertragungsfrequenz
* Wenn ein Datenpaket empfangen wird erfolgt eine Synchronisierung auf die Zeit
* Es gibt 2 Zustände für die DTU: Synchronisiert oder Nicht Synchronisiert

**Synchronisierung beim Senden**<br>
Beim Senden von Daten an den Inverter ist nur begrenzte Synchronisierung möglich. Und auch nur dann, wenn wir vom Inverter ein Acknowledge zurückbekommen.
Wir können nur sagen das wir beim Senden den Channel-Slot des Inverters getroffen haben. Ob wir dabei zeitlich gesehen am Anfang, am Ende oder irgendwo in der Mitte liegen wissen wir nicht. Darum ist nur eine Synchronisierung die Übertragungsfrequenz möglich.

**Synchronisierung beim Empfang**<br>
Beim Empfang von Daten ist bereits klar das Sender und Empfänger mit der gleichen Übertragungsfrequenz arbeiten. Der Empfänger kann aber zusätzlich erkennen wann die Daten zeitlich innerhalb eines Channel-Slots angekommen sind und eine zeitliche Synchronisierung vornehmen indem der den aktuellen Channel-Slots verlängert oder verkürzt.

**Synchronisierung Drift**<br>
Die Taktgeber auf der DTU und im Inverter arbeiten nur mit einer gewissen Toleranz. Sie laufen also mit der Zeit auseinander vergleichbar mit 2 Uhren.
Wenn wir mit einer Taktgenauigkeit von +/-100ppm rechnen, dann beträgt die Drift zwischen beiden Geräten im schlechtesten Fall +/-200ppm. Das ergibt nach 2 Sekunden einen Fehler von 400us und bei einem Time-Slot von 2596us noch kein Problem.

**Synchronisierung Vorgang**<br> 
Wenn die DTU nicht zum Inverter synchronisiert ist dann sendet sie bis zu 10 Time-Slots hintereinander auf der gleichen Übertragungsfrequenz. Wenn sie ein Acknowledge zurückbekommt schaltet sie auf Empfangsmodus und schaltet auf die nächste Übertragungsfrequenz.
Wenn sie kein Acknowledge zurückbekommt versucht sie es einige Zeit später noch einmal mit der nächsten Übertragungsfrequenz.

Wenn die DTU bereits zum Inverter synchronisiert ist dann wartet sie bis zum nächsten Channel-Slot und sendet dann sofort mit der richtigen Übertragungsfrequenz. Im Normalfall bekommt sie dann auch sofort ein Acknowledge vom Inverter zurück.

Wenn jetzt ein Daten-Paket vom Inverter empfangen wird, dann können wir auch eine zeitliche Synchronisierung vornehmen.

**Umschalten der Übertragungsfrequenz**<br> 
Das Umschaltern der Übertragungsfrequenz solle eigentlich möglichst präzise am Anfang eines neuen Channel-Slots erfolgen. Aber die Steuerung läuft über eine Task-Schleife und die hängt davon ab wie oft sie in einer Millisekunde ausgeführt wird.
Dadurch ist die Umschaltung sehr ungenau und auch sehr individuell, weil je nach dem welche Funktionen oder Geräte verwendet werden auch der ESP32 unterschiedlich ausgelastet wird.
Auf meinem System sieht das zum Beispiel folgendermaßen aus.

Bild einfügen

Mit einem kleinen Kniff kann man das etwas kompensieren. Beim zeitlichen Synchronisieren versuche ich den Empfang weiter Datenpakete auf den zweiten Time-Slot in einem Channel-Slot zu verschieben. Dann stört es nicht so sehr, wenn die Umschaltung irgendwo im ersten Time-Slot erfolgt.     

Bild einfügen

**Blockieren beim Senden**<br>
Die verwendete write() Funktion blockiert den ESP32 für maximal 2.5ms-25ms. Das war vorher schon so. Aber durch die Synchronisierung liegen wir jetzt bei 2.5ms-7.5ms. Für die nRF-Kommunikation ist das kein Problem, aber vielleicht für andere Funktionen, darum wollte ich es hier mal ausdrücklich erwähnen.
