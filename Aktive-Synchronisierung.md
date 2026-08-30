
***
### Aktive Synchronisierung (new)

Die Variante mit aktiver Synchronisierung ergibt auf meinem System folgendes Ergebnis:

<br>

Das ist die alte Radio Statistik von meinem System (Version: 2026.05.18).

<img width="600" height="260" alt="grafik" src="https://github.com/user-attachments/assets/6e3dee17-6384-422f-bb79-c330137801eb" />

<br>
<br>

Auf den ersten Blick ist ein "RX Success" von 100% doch gar nicht schlecht!<br> 
Aber bei genauerer Betrachtung erkennt man wie viele "TX Re-Request Fragment" dafür notwendig sind.
Die "TX Re-Request Rate" liegt bei meinem System bei 132% (20080/15200*100).
Im Durchschnitt klappt also keine einzige Inverter Anfrage auf den ersten Versuch. 
Auf anderen Systemen, vor allem mit mehreren HM-Invertern, ist das teilweise noch schlimmer. 
Dann helfen auch die "Re-Requests" nicht mehr und "RX Success" sinkt erheblich unter 100%.

<br>

Und das ist die neue Radio Statistik mit aktiver Synchronisierung

<img width="600" height="250" alt="grafik" src="https://github.com/user-attachments/assets/29fef93f-a3e6-46e8-b683-a2d559a761c0" />

<br>
<br>

Mit dem verbesserten Channel-Hopping erreiche ich jetzt eine **"TX Re-Request Rate" von ca. 3% (456/15406*100)**.

Aber ... Das ist jetzt nur auf meinem System mit einem HM-300 mit FW: 1.0.14 getestet. Ich hoffe ja, das alle Systeme mit HM-Invertern von den Verbesserungen profitieren werden aber garantieren kann ich das nicht.

Wer die Testversion aus meinem Repo installiert, bekommt automatisch alle zusätzlichen Funktionen, die in diesem Wiki beschrieben sind!<br>
Ich empfehle dringend die config.json zu sichern, damit man ohne Probleme wieder auf die vorherige Version zurück kann. Nach dem Re-Installieren der Release (OpenDTU-OnBatterie) die Intervalzeit des Powermeters kontrollieren. Ein Http/Json Powermeter wird automatisch zurück auf Default gesetzt (10 Sekunden)<br>

Falls es nicht funktioniert:

* Im Logging "Hoymiles RF" auf **verbose** und alle anderen auf **fault** stellen
* eine Minute loggen
* mir das File zukommen lassen

Eine gute Kommunikation sieht beispielsweise folgendermaßen aus:

_hoymiles: Queue size - NRF: 1 CMT: 0<br>_
_hoymiles: In Sync: Yes, Sync Time: 1495ms<br>_
_hoymiles: TX RealTimeRunData Channel: 40 --> 15 xx xx xx xx xx xx xx 80 0B 00 6A 86 C4 38 00 00 00 00 00 00 00 00 30 F9 81<br>_
_hoymiles: Acknowledge: Yes, Acknowledge performance: 97.22%, ARC used: 1, PayLoad: 27<br>_
_hoymiles: Channel switching timing performance: < 0.5 TS: 83%, 0.5-1 TS: 15%, > 1 TS: 2%<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Reference time shift: -1.280 ms<br>_
_hoymiles: RX Channel: 75 --> 95 xx xx xx xx xx xx xx xx 01 00 01 01 07 01 8E 04 11 00 16 D2 78 03 C4 09 29 52 | -80 dBm<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Reference time shift: 0.000 ms<br>_
_hoymiles: RX Channel: 61 --> 95 xx xx xx xx xx xx xx xx 82 13 8B 03 E2 00 01 00 2A 03 E8 01 A9 00 02 4E 01 4B | -80 dBm<br>_
_hoymiles: RX Period End<br>_
_hoymiles: Success<br>_

<br>

Aus dem Logging sieht man:

* Die DTU ist synchron zum Inverter (In Sync: Yes)
* Acknowledge vom Inverter kommt regelmäßig (Acknowledge performance: 97.22%)
* Nach dem Erhalten der ersten Daten wird die DTU Zeit synchronisiert (Reference time shift: -1.280 ms)
* Das nächsten Daten liegen perfekt im Empfangsfenster (Reference time shift: 0.000 ms)
* Das schalten auf den nächsten Kanal erfolgt mit ausreichender Genauigkeit (Channel switching timing performance: < 0.5 TS: 83%)

<br>

|Inverter|Version| Test Ergebnis |
|------|--------|----------|
|HM-300|1.0.14|Ok|
HM-1500 | 1.0.18 | Ok
TSOL-M800 (DE) | ? | Ok


