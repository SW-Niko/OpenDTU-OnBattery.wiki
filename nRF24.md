
***
### Problem

Bei der Kommunikation mit den **HM-Invertern** gibt es verschiedene Probleme, die alle in der Funk-Statistik zusammenlaufen.<br> 
Hinweis: Die Probleme mit **HMS-Invertern** und **HMT-Invertern** werden hier nicht behandelt, weil mit einer anderen Funktechnologie arbeiten.<br>

**HM-Inverter** Verbindungsprobleme lassen sich grob in 3 Hauptbereiche aufteilen.

<img width="750" height="350" alt="grafik" src="https://github.com/user-attachments/assets/831c9a4a-f454-4806-a661-6565f71ebc16" />

**Problem-Bereich 1: SPI-Bus**

Der SPI-Bus ist die Kommunikationsschnittstelle zwischen dem ESP32 und dem nRF24. Er arbeitet mit 10MHz und kann Probleme machen, wenn die Leitungen zu lange sind oder wenn zu vielen Störungen in die Leitungen injiziert werden.
Wer jetzt zum Beispiel ein Fusion-Board hat ist wegen der kurzen Verbindungen auf dem Board definitiv nicht betroffen. Wer allerdings einen Eigenbau betreibt, sollte die Verbindungsleitungen nicht länger als 40cm machen, ansonsten bekommt man Probleme mit der Signal-Laufzeit. Und ich würde die Leitungen auch nicht in die Nähe von Störquellen bringen. Im besonderen ist die Nähe zum AC-Ausgang von HM-Invertern zu vermeiden. Wir wissen ja, das Hoymiles wegen Überschreitung der Störausstrahlungs-Grenzen, den Verkauf in Europa eingestellt hat.
Wir haben also ein individuelles Hardware / Aufbau / Verdrahtungs-Problem.

**Problem-Bereich 2: Funkverbindung**

Die Funkverbindung zwischen dem nRF24 und dem Inverter kann durch viele Faktoren negativ beeinflusst werden.

* Zu weit entfernt vom Inverter
* Zu nahe am Inverter
* Störquellen / Andere Sender in der Nähe
* Kein PA/LNA
* Es gibt nRF24 Plagiate, die hinsichtlich der Qualität nicht ganz so gut sind.
* Schwache Spannungsversorgung wegen langer Leitungen

Wir haben also ein individuelles Hardware / Aufbau / Funkumgebung / Verdrahtungs-Problem.

**Problem-Bereich 3: Channel-Hopping / Synchronisierung**

Die Inverter wechseln zyklisch den Sende/Empfangs-Kanal. Damit die DTU erfolgreich mit dem Inverter kommunizieren kann müssen folgende Bedingen erfüllt werden:
* Die Sende/Empfangs-Kanäle müssen identisch sein
* Die Sende/Empfangs-Kanäle müssen in der gleichen Reihenfolge gewechselt werden
* Die Zeitintervalle der Kanal-Wechsel müssen gleich sein
* DTU und Inverter müssen synchronisiert sein

Und hier haben wir, meiner Meinung nach, ein Problem. Die Kanal-Wechsel auf der DTU Seite ist zu ungenau und dann kann der Inverter sich nicht synchronisieren und wir landen bei einer schlechten Funk-Statistik.

***
### Synchronisierung / Channel-Hopping

Die Synchronisierung konnte ich Softwaretechnisch verbessern. Aber wie schon erwähnt ist das nur ein Teil in der Kommunikation.
Wenn es Probleme mit dem SPI-Bus oder der Funkverbindung gibt, dann kann die bessere Synchronisierung auch keine Wunder vollbringen.

<br>
<br>

**ACHTUNG: Momentan gibt es 2 Varianten in meinem Repo**

Ohne aktive Synchronisierung (old): [PR #27](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/27)<br>
Aktive Synchronisierung (new): [PR #147](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/147)<br>

Auf meinem System erreiche ich mit aktiver Synchronisation (neu) nochmals deutlich bessere Werte. Aber ich lasse vorerst mal beide Varianten bestehen bis ich positive Rückmeldungen bekomme.


***
### Folgende Daten gelten für: "Aktive Synchronisierung (new)

Und das ist die neue Radio Statistik

<img width="600" height="250" alt="grafik" src="https://github.com/user-attachments/assets/849174a7-0d49-4a61-905d-cc8f732bfdf8" />

Mit dem verbesserten Channel-Hopping erreiche ich jetzt eine "TX Re-Request Rate" von ca. 4%.

Aber ... Das ist jetzt nur auf meinem System mit einem HM-300 mit FW: 1.0.14 getestet. Ich hoffe ja, das alle Systeme mit HM-Invertern von den Verbesserungen profitieren werden aber garantieren kann ich das nicht.

Wer die Testversion aus meinem Repo installiert, bekommt automatisch alle zusätzlichen Funktionen, die in diesem Wiki beschrieben sind!<br>
Ich empfehle dringend die config.json zu sichern, damit man ohne Probleme wieder auf die vorherige Version zurück kann.<br>

Falls es nicht funktioniert:

* Im Logging "Hoymiles RF" auf verbose stellen, eine Minute loggen und mir das File zukommen lassen.
* Nach dem Re-Installieren der Release (OpenDTU-OnBatterie) die Intervalzeit des Powermeter kontrollieren. Ein Http/Json wird zurück auf Default 10 Sekunden gesetzt.

Eine gute Kommunikation sieht folgendermaßen aus:

_hoymiles: Queue size - NRF: 1 CMT: 0<br>_
_hoymiles: In Sync: Yes, Sync Time: 1495ms<br>_
_hoymiles: TX RealTimeRunData Channel: 40 --> 15 82 84 64 21 80 10 83 96 80 0B 00 6A 86 C4 38 00 00 00 00 00 00 00 00 30 F9 81<br>_
_hoymiles: Acknowledge: Yes, Acknowledge performance: 97.22%, ARC used: 1, PayLoad: 27<br>_
_hoymiles: Channel switching timing performance: < 0.5 TS: 83%, 0.5-1 TS: 15%, > 1 TS: 2%<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Reference time shift: -1.280 ms<br>_
_hoymiles: RX Channel: 75 --> 95 82 84 64 21 82 84 64 21 01 00 01 01 07 01 8E 04 11 00 16 D2 78 03 C4 09 29 52 | -80 dBm<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Reference time shift: 0.000 ms<br>_
_hoymiles: RX Channel: 61 --> 95 82 84 64 21 82 84 64 21 82 13 8B 03 E2 00 01 00 2A 03 E8 01 A9 00 02 4E 01 4B | -80 dBm<br>_
_hoymiles: RX Period End<br>_
_hoymiles: Success<br>_

Die DTU ist synchron zum Inverter (Maximal für 2 Sekunden)<br>
Acknowledge vom Inverter bekommen (Erfolgsquote liegt bei über 97%)<br>
Nach dem Erhalten der ersten Daten wird die Zeit synchronisiert (Reference time shift: -1.280 ms)<br>
Das nächsten Daten liegen perfekt im Empfangsfenster (Reference time shift: 0.000 ms)<br>
Das schalten auf den nächsten Kanal erfolgt mit ausreichender Genauigkeit (83% im ersten Viertel eines Empfangsfensters)<br>  

<br>

|Inverter|Version| Test Ergebnis |
|------|--------|----------|
|HM-300|1.0.14|Ok|


<br>

***
### Folgende Daten gelten für: "Ohne aktive Synchronisierung (old)

Das ist die alte Radio Statistik von meinem System (Version: 2026.05.18).

<img width="600" height="260" alt="grafik" src="https://github.com/user-attachments/assets/6e3dee17-6384-422f-bb79-c330137801eb" />

<br>
<br>

Auf den ersten Blick ist ein "RX Success" von 100% doch gar nicht schlecht!<br> 
Aber bei genauerer Betrachtung erkennt man wie viele "TX Re-Request Fragment" dafür notwendig sind.
Die "TX Re-Request Rate" liegt bei meinem System bei 132% (20080/15800*100).
Im Durchschnitt klappt also keine einzige Inverter Anfrage auf den ersten Versuch. 
Auf anderen Systemen, vor allem mit mehreren HM-Invertern, ist das teilweise noch schlimmer. 
Dann helfen auch die "Re-Requests" nicht mehr und "RX Success" sinkt erheblich unter 100%.

Und jeder "Re-Request" kostet wertvolle Zeit.<br> 
Ein "Re-Request" (100-200ms) wird erst ausgeführt wenn die vorherige Anfrage in einen Timeout läuft.
Eine Limit-Änderung dauert dann auch mal schnell 4 Sekunden anstatt 200ms. 

Und das ist die neue Radio Statistik

<img width="600" height="260" alt="grafik" src="https://github.com/user-attachments/assets/a6077542-426b-4975-aef7-899d83e16d13" />

<br>
<br>

Mit dem verbesserten Channel-Hopping erreiche ich jetzt eine "TX Re-Request Rate" kleiner 10%.
Die Regelung des Inverters geht messbar schneller.

Und...mein "Event Log" wird nicht mehr mit ID2 "Time Calibration" überflutet.
Nur nach dem Inverter Reset um Mitternacht taucht er noch gelegentlich auf.

<img width="600" height="200" alt="grafik" src="https://github.com/user-attachments/assets/e17a1e35-5331-48a6-8b42-679b052df365" />

<br>
<br>

Aber ... Das ist jetzt nur auf meinem System mit einem HM-300 mit FW: 1.0.14 getestet.
Ich hoffe ja, das alle Systeme mit HM-Invertern von den Verbesserungen profitieren werden aber garantieren kann ich das nicht.

In meinem Projekt (SW-Niko OpenDTU-OnBattery) findet man eine Testversion hier: [PR #27](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/27)<br>
Im Upstream Projekt (OpenDTU-OnBattery) gibt es keine Testversion und keinen PR.
Im Upstream Projekt (OpenDTU) habe einen PR gemacht: [PR #3012](https://github.com/tbnobody/OpenDTU/pull/3012)

Wer die Testversion aus meinem Repo installiert, bekommt automatisch alle zusätzlichen Funktionen, die in diesem Wiki beschrieben sind!<br>
Ich empfehle dringend die config.json zu sichern, damit man ohne Probleme wieder auf die vorherige Version zurück kann.<br>

Das neue Channel-Hopping scheint nicht bei allen HM-Invertern zu funktionieren.<br> 
Ich genauen Gründe sind noch nicht bekannt.<br>

Falls es nicht funktioniert:

* Im Logging "Hoymiles RF" auf debug stellen, eine Minute loggen und mir das File zukommen lassen.
* Nach dem Re-Installieren der Release (OpenDTU-OnBatterie) die Intervalzeit des Powermeter kontrollieren. Ein Http/Json wird zurück auf Default 10 Sekunden gesetzt.

_hoymiles: TX RealTimeRunData Channel: 3 --> 15 82 84 64 21 80 10 83 96 80 0B 00 6A 50 C3 AE 00 00 00 00 00 00 00 00 07 79 71_<br>
_hoymiles: TX Result: Ok, ARC Count: 0, Rx-Channel: 3_<br>
_hoymiles: TX PayLoad: 27, ARD: 5, ART: 9_<br>
_hoymiles: TX Acknowledge statistics: 98.53%_<br>
_hoymiles: RX Channel: 75 --> 95 82 84 64 21 82 84 64 21 01 00 01 01 01 03 C2 09 90 00 15 61 FD 03 B7 09 32 CB | -80 dBm_<br>
_hoymiles: RX Channel: 3 --> 95 82 84 64 21 82 84 64 21 82 13 85 09 21 00 02 00 63 03 E8 01 C7 00 03 35 E0 33 | -80 dBm_<br>
_hoymiles: RX Period End_<br>
_(51733862) hoymiles: Success_<br>

<br>

|Inverter|Version| Test Ergebnis |
|------|--------|----------|
|HM-300|1.0.14|Ok|
|HM-1500|1.0.18|Ok|
|TSOL-M800 (DE)|?|Ok|
|HM-600|1.0.10|Nicht Ok|

