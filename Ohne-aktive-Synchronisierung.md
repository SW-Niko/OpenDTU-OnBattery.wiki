
***
### Ohne aktive Synchronisierung

Die Variante mit ohne aktiver Synchronisierung ergibt auf meinem System folgendes Ergebnis:

<br>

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

<br>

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

_hoymiles: TX RealTimeRunData Channel: 3 --> 15 xx xx xx xx xx xx xx xx 80 0B 00 6A 50 C3 AE 00 00 00 00 00 00 00 00 07 79 71_<br>
_hoymiles: TX Result: Ok, ARC Count: 0, Rx-Channel: 3_<br>
_hoymiles: TX PayLoad: 27, ARD: 5, ART: 9_<br>
_hoymiles: TX Acknowledge statistics: 98.53%_<br>
_hoymiles: RX Channel: 75 --> 95 xx xx xx xx xx xx xx xx 01 00 01 01 01 03 C2 09 90 00 15 61 FD 03 B7 09 32 CB | -80 dBm_<br>
_hoymiles: RX Channel: 3 --> 95 xx xx xx xx xx xx xx xx 13 85 09 21 00 02 00 63 03 E8 01 C7 00 03 35 E0 33 | -80 dBm_<br>
_hoymiles: RX Period End_<br>
_(51733862) hoymiles: Success_<br>

<br>

|Inverter|Version| Test Ergebnis |
|------|--------|----------|
|HM-300|1.0.14|Ok|
|HM-1500|1.0.18|Ok|
|TSOL-M800 (DE)|?|Ok|
|HM-600|1.0.10|Nicht Ok|
