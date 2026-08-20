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

**Synchronisierung beim Senden**
Beim Senden von Daten an den Inverter ist nur begrenzte Synchronisierung möglich. Und auch nur dann, wenn wir vom Inverter ein Acknowledge zurückbekommen.
Wir können nur sagen das wir beim Senden den Channel-Slot des Inverters getroffen haben. Ob wir dabei zeitlich gesehen am Anfang, am Ende oder irgendwo in der Mitte liegen wissen wir nicht. Darum ist nur eine Synchronisierung die Übertragungsfrequenz möglich.

**Synchronisierung beim Empfang**
Beim Empfang von Daten ist bereits klar das Sender und Empfänger mit der gleichen Übertragungsfrequenz arbeiten. Der Empfänger kann aber zusätzlich erkennen wann die Daten zeitlich innerhalb eines Channel-Slots angekommen sind und eine zeitliche Synchronisierung vornehmen indem der den aktuellen Channel-Slots verlängert oder verkürzt.

**Synchronisierungs Drift**
Die Taktgeber auf der DTU und im Inverter arbeiten nur mit einer gewissen Toleranz. Sie laufen also mit der Zeit auseinander vergleichbar mit 2 Uhren.
Wenn wir mit einer Taktgenauigkeit von +/-100ppm rechnen dann beträgt die Drift zwischen beiden Geräten im schlechtesten Fall +/-200ppm. Das ergibt nach 2 Sekunden einen Fehler von ... 
  



