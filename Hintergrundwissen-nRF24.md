***
### Basis

Wie das Prinzip der nRF-Kommunikation funktioniert kann man hier nachlesen: [Gazell Link Layer](https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/gazell/gzll.html)<br>
Ich erspare mir ... das alles zu wiederholen.

Nach aktuellem Wissensstand verwendet Hoymiles für seine HM-Inverter folgende Rahmendaten:
* Time-Slot: 2596us
* Channel-Slot: 5192us (2 x Time-Slot)
* All-Slots: 25960us (5 x Channel-Slot = 10 x Time-Slot)
* Number of channels: 5
* Channel frequencies: 24**03**, 24**23**, 24**40**, 24**61** and 24**75**MHz.
* Channel order: 24**03**, 24**23**, 24**40**, 24**61**, 24**75**, 24**03**, 24**23**, 24**40** etc.
* Channel selection policy: Current

<br>

<img width="500" height="310" alt="grafik" src="https://github.com/user-attachments/assets/916878b5-b3a4-41fa-81f5-7c69127c58ee" />

<br>
<br>

Damit das Lesen etwas einfacher wird, entferne ich im folgenden Text die 4000MHz. 03 = 2403MHz, 23 = 2423MHz, usw.<br>
Der Sender sendet ein Datenpaket immer am Anfang eines Time-Slots.<br>
Ein Time-Slots reicht für ein Datenpaket und für ein Acknowledge vom Empfänger. 
 
***
### Änderungen

Folgende Änderungen habe ich an der Software vorgenommen:
* Die Channel-Slot Zeit von 4000us auf 5192us erhöht
* Senden an den Inverter erfolgt jetzt zeitlich am Anfang eines Time-Slots
* Beim Empfangen wird der Channel-Slot Zeit jetzt besser eingehalten
* Wenn beim Senden ein Acknowledge zurückkommt, erfolgt eine Synchronisierung auf den Channel.
* Wenn ein Datenpaket empfangen wird, erfolgt eine Synchronisierung auf die Zeit
* Es gibt 2 Zustände: "Synchronisiert" oder "Nicht Synchronisiert"
* Wenn innerhalb von 2 Sekunden keine weitere Synchronisierung erfolgt wird in den Zustand "Nicht Synchronisiert" gewechselt

Damit die Kommunikation gut funktioniert, müssen Sender und Empfänger mit den gleichen Übertragungsfrequenzen mit der gleichen Reihenfolge der Frequenzen und mit den gleichen Slot Zeiten arbeiten.<br> 
Was dann noch fehlt ist eine Synchronisierung damit beide Geräte zur gleichen Zeit mit der gleichen Frequenz arbeiten.


***
### Synchronisierung

Beim Synchronisieren müssen die Slots so verschoben werden, das Sender und Empfänger zeitgleich mit der gleichen Übertragungsfrequenz arbeiten.<br>
Ich beschreibe jetzt mal meinen Lösungsweg für die Synchronisation. Ob die Inverter das genauso machen weiß ich nicht.

<br>

<img width="500" height="420" alt="grafik" src="https://github.com/user-attachments/assets/090676a8-23ff-491e-8ecb-75cff2ae8c1c" />

<br>
<br>
<br>

**Zustand: Nicht Synchronisiert**<br>
Wenn wir im Zustand "Nicht Synchronisiert" sind, dann sendet der Sender bis zu 10 Time-Slots hintereinander auf der gleichen Übertragungsfrequenz um sicher zu stellen, das ein Kanal des Empfängers getroffen wird.

<br>

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/5d21b789-f2c2-477e-bf19-a195984aee4f" />

<br>
<br>

In diesem Beispiel bekommt der Sender nach dem 5 Versuch ein Acknowledge vom Empfänger zurück, weil beide zu diesem Zeitpunkt mit der gleichen Frequenz arbeiten. Je nachdem ob die DTU Sender oder Empfänger ist kann nun eine bestimmte Art der Synchronisation gemacht werden.<br>
Ist euch aufgefallen, das beim Empfang der Channel-Slot 40 länger dauert? 

**Erfolgsquote beim Senden**<br>
Beim Senden läuft ein Zähler für die erhalten Acknowledge mit. Das ist insofern ein interessanter Wert, weil hier die Synchronisierung nur eine untergeordnete Rolle spielt. Wenn dieser Wert niedrig ist, dann ist das ein Fingerzeig auf Probleme mit der Funkstrecke oder dem SPI-Bus.

Dazu gibt es eine neue Logging-Ausgabe: _Acknowledge: Yes, Acknowledge performance: 97.22%, ARC used: 1, PayLoad: 27_ 
   
**Synchronisierung beim Senden**<br>
Beim Senden von Daten an den Inverter ist nur eine begrenzte Synchronisierung möglich.
Wir können nur sagen, das wir beim Senden den Channel-Slot des Inverters getroffen haben. Ob wir dabei zeitlich gesehen am Anfang, am Ende oder irgendwo in der Mitte liegen wissen wir nicht. Darum ist nur eine Synchronisierung auf die Übertragungsfrequenz und den Sender Time_Slot möglich.
Das entspricht auch der Aussage im Gazell-Protokoll:
 
>Therefore, when an ACK is received, the timeslot_counter for the current timeslot is reset to zero, ...

<img width="500" height="175" alt="grafik" src="https://github.com/user-attachments/assets/2bc6853b-4357-480d-b48c-89d1ddab461e" />

<br>
<br>

In diesem Beispiel synchronisiert sich der Sender mit seinem Channel_Slot auf den Anfang des erfolgreichen Time_Slot. Oder anders ausgedrückt, nach dem Empfang von Acknowledge wechselt er in den Empfangsmodus, bleibt noch einen Time-Slot im Channel 40 und macht dann mit dem nächsten Channel_Slot mit Channel 61 weiter.  


**Synchronisierung beim Empfang**<br>
Im Gazell-Protokoll wird eine Synchronisierung beim Empfangen nicht erwähnt. Ich weiß auch nicht, ob Hoymiles sich strikt an das Protokoll hält. Aber, nach meinen Untersuchungen ist eine solche Synchronisierung möglich und sie bringt auch Vorteile.
Der Empfänger kann feststellen, wann die Daten zeitlich innerhalb eines Channel-Slots angekommen sind.<br>

<img width="500" height="175" alt="grafik" src="https://github.com/user-attachments/assets/38175436-ed34-43a9-aa13-9acc5b51228d" />

<br>
<br>

Eine Empfangs Synchronisierung wird erreicht indem der aktuelle Channel-Slot verlängert wird.
In diesem Beispiel kann der Empfänger die Position der Daten innerhalb seines Channel-Slots bestimmen und er verlängert Channel 40 damit er dann zeitlich synchron mit dem Sender auf Channel 61 wechselt.

Dazu gibt es eine neue Logging-Ausgabe: _Reference time shift: 0.768 ms_     

<br>

**Zustand: Synchronisiert**<br>
Wenn wir im Zustand "Synchronisiert" sind, dann kann der Sender sofort mit der richtigen Übertragungsfrequenz und dem richtigen Zeitpunkt anfangen. Im Normalfall bekommt man dann auch sofort ein Acknowledge vom Inverter zurück. Hier müssen wir uns an die aktuellen Zeiten anpassen und notfalls etwas warten bis der nächste Channel-Slot beginnt.

<img width="500" height="155" alt="grafik" src="https://github.com/user-attachments/assets/a19f93c2-82fb-49d3-aee8-e92efbe25ea1" />

<br>
<br>

Dazu gibt es eine neue Logging-Ausgabe: _In Sync: Yes, Sync Time: 418ms_  

<br>

**Drift der Synchronisierung**<br>
Die Taktgeber (Clock, Quartz) auf der DTU und im Inverter arbeiten mit einer gewissen Toleranz. Wie zwei Uhren laufen sie also mit der Zeit auseinander wenn sie nicht in bestimmten Abständen erneut synchronisiert werden.<br>
Wenn wir mit einer Taktgenauigkeit von +/-100ppm rechnen, dann beträgt die Drift zwischen beiden Geräten im schlechtesten Fall +/-200ppm. Das ergibt nach 2 Sekunden einen Fehler von 400us was bei einem Time-Slot von 2596us noch kein Problem ist.

Das kann ich auch gut reproduzieren indem ich die maximale Synchronisierungszeit deaktiviere und das Abfrageintervall der Inverter immer höher setze. Bis ca. 4s bekomme ich noch nach jedem 1. Versuch ein Acknowledge zurück, bei höheren Zeiten funktioniert es dann nicht mehr so gut. 

***
### Problem: Umschalten der Übertragungsfrequenz beim Empfang

Das Umschalten der Übertragungsfrequenz solle eigentlich möglichst präzise am Anfang eines jeden Channel-Slots erfolgen. Aber die Software-Steuerung läuft über den Scheduler. Dadurch ist der Zeitpunkt der Umschaltung ungenau und von System zu System unterschiedlich, weil je nach dem welche Funktionen oder Geräte verwendet werden, der ESP32 auch unterschiedlich ausgelastet wird.

Auf meinem System sieht das zum Beispiel folgendermaßen aus:

<img width="500" height="180" alt="grafik" src="https://github.com/user-attachments/assets/f5617d35-d666-45bc-a2a6-fcd658ccee56" />

<br>

Man kann erkennen, das beim Empfang, das Timing des Channel-Slot nicht eingehalten wird. Das ist aber auch kein Beinbruch, wenn die zeitliche Verzögerung nicht zu groß wird.

Dazu gibt es eine neue Logging-Ausgabe: _Channel switching timing performance: < 0.5 TS: 83%, 0.5-1 TS: 15%, > 1 TS: 2%_

Mit einer Wahrscheinlichkeit von 83% erfolgt die Umschaltung zwischen 0us - 1298us (0%-25% vom Channel-Slot)<br>
Mit einer Wahrscheinlichkeit von 15% erfolgt die Umschaltung zwischen 1299us - 2596us (25%-50% vom Channel-Slot)<br>
Mit einer Wahrscheinlichkeit von 2% erfolgt die Umschaltung zwischen 2597us - 5192us (50%-100% vom Channel-Slot)<br>

Problematisch wird es vermutlich wenn der 3te Wert (50%-100% vom Channel-Slot) über 10% liegt.

<br>
 
Mit einem kleinen Kniff kann man das etwas kompensieren. Beim zeitlichen Synchronisieren versuche ich den Empfang weiter Datenpakete auf den zweiten Time-Slot in einem Channel-Slot zu verschieben. Dann stört es nicht so sehr, wenn die Umschaltung irgendwo im ersten Time-Slot erfolgt.     

<img width="500" height="160" alt="grafik" src="https://github.com/user-attachments/assets/df1a5987-cff4-4648-b6e7-256d9396bd37" />

Nach dem Empfang des ersten Daten-Pakets kann ich die Synchronisierung so machen das das nächste Daten-Paket am Ende des Channel-Slots landet. Das funktioniert natürlich nur wenn der Sender seinerseits keine zeitlichen Anpassungen vornimmt. 

Dazu gibt es eine neue Logging-Ausgabe: _Reference time shift: -0.768 ms_

***
### Problem: Blockieren beim Senden

Die verwendete nRF24-Write() Funktion blockiert den ESP32 für maximal 2.5ms-25ms. Das war vorher auch schon so.<br>
Aber durch die Synchronisierung liegen wir jetzt bei durchschnittlich 2.5ms-7.5ms. Für die nRF-Kommunikation ist das kein Problem, aber vielleicht für andere Funktionen. Darum wollte ich es hier mal ausdrücklich erwähnen.
