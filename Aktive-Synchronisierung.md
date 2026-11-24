### Status: Im Upstream-Project ist die Funktion ebenfalls verfügbar (Seit Release 2026.11.11). 👍
***
### Aktive Synchronisierung

Die Software-Variante mit aktiver Synchronisierung ergibt auf meinem System folgendes Ergebnis:

<br>

Das ist die alte Radio Statistik von meinem System (Version: 2026.05.18).

<img width="600" height="260" alt="grafik" src="https://github.com/user-attachments/assets/6e3dee17-6384-422f-bb79-c330137801eb" />

<br>
<br>

Auf den ersten Blick ist ein "RX Success" von 100% doch gar nicht schlecht!<br> 
Aber bei genauerer Betrachtung erkennt man wie viele "TX Re-Request Fragment" dafür notwendig sind.
Die "Re-Request Rate" liegt bei meinem System bei ca. 132%.
<br>

**Re-Request-Rate = TX Re-Request Fragment / RX Success * 100 = 20080 / 15200 * 100 = 132.10%**
<br>

Im Durchschnitt klappt also keine einzige Inverter Anfrage auf den ersten Versuch. 
Auf anderen Systemen, vor allem mit mehreren HM-Invertern, ist das teilweise noch schlimmer. 
Dann helfen auch die "Re-Requests" nicht mehr und "RX Success" sinkt erheblich unter 100%.

<br>

Und das ist die neue Radio Statistik mit aktiver Synchronisierung ([PR #147](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/147))

<img width="600" height="250" alt="grafik" src="https://github.com/user-attachments/assets/29fef93f-a3e6-46e8-b683-a2d559a761c0" />

<br>
<br>

Man sieht auf den ersten Blick die Reduzierung der Re-Requests.
<br>

**Re-Request-Rate = TX Re-Request Fragment / RX Success * 100 = 456 / 15406 * 100 = 2.95%**
<br>

Aber ... Das ist jetzt die Verbesserung auf meinem System mit einem HM-300 mit FW: 1.0.14. Ich hoffe ja, das alle Systeme mit HM-Invertern von den Verbesserungen profitieren werden, aber garantieren kann ich das nicht.

Wer die Testversion aus meinem Repo installiert, bekommt automatisch alle zusätzlichen Funktionen, die in diesem Wiki beschrieben sind!<br>
Ich empfehle dringend die config.json zu sichern, damit man ohne Probleme wieder auf die vorherige Version zurück kann. Nach dem Re-Installieren der Release (OpenDTU-OnBatterie) bitte die Intervalzeit des Powermeters kontrollieren. Ein Http/Json Powermeter wird automatisch zurück auf Default gesetzt (10 Sekunden)<br>

Falls es nicht funktioniert:

* Im Logging "Hoymiles RF" auf **verbose** und alle anderen auf **fault** stellen
* eine Minute loggen
* mir das File zukommen lassen

Eine gute Kommunikation sieht beispielsweise folgendermaßen aus:

_hoymiles: Queue size - NRF: 1 CMT: 0<br>_
_hoymiles: In Sync: Yes, Sync Lifetime: 1495ms<br>_
_hoymiles: TX RealTimeRunData Channel: 40 --> 15 xx xx xx xx xx xx xx 80 0B 00 6A 86 C4 38 00 00 00 00 00 00 00 00 30 F9 81<br>_
_hoymiles: Acknowledge: Yes, Attempts: 1, Performance: 96.36%<br>_
_hoymiles: Channel-Slot timing performance: 0-0.25CS: 86%, 0.25-0.5CS: 12%, 0.5-1CS: 2%<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Sync time shift: 1.280 ms<br>_
_hoymiles: RX Channel: 75 --> 95 xx xx xx xx xx xx xx xx 01 00 01 01 07 01 8E 04 11 00 16 D2 78 03 C4 09 29 52 | -80 dBm<br>_
_hoymiles: Interrupt received<br>_
_hoymiles: Sync time shift: 2.304 ms<br>_
_hoymiles: RX Channel: 61 --> 95 xx xx xx xx xx xx xx xx 82 13 8B 03 E2 00 01 00 2A 03 E8 01 A9 00 02 4E 01 4B | -80 dBm<br>_
_hoymiles: RX Period End<br>_
_hoymiles: Success<br>_

<br>

Aus dem Logging sieht man:

* Die DTU ist synchron zum Inverter (In Sync: Yes)
* Acknowledge vom Inverter kommt regelmäßig (Performance: 96.36%)
* Nach dem Erhalten der ersten Daten wird die DTU Zeit synchronisiert (Sync time shift: 1.280 ms)
* Das Umschalten auf den nächsten Kanal (Channel-Slot timing performance: 0-0.25CS: 86%, 0.25-0.5CS: 12%, 0.5-1CS: 2%)

<br>
<br>

**Hinweise**<br>
Aus dem Logging kann man erkennen wie gut die Funkverbindung funktioniert.<br>
_hoymiles: Acknowledge: Yes, Attempts: 1, Performance: 96.36%<br>_
Wenn die Performance über 90% liegt, dann hat man hier kein Problem.<br>
Siehe: [Wiki](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/nRF24#probleme-mit-der-hm-inverter-kommunikation)

<br>

Man kann auch erkennen ob andere Prozesse den ESP32 beanspruchen.<br>
_Channel-Slot timing performance: 0-0.25CS: 86%, 0.25-0.5CS: 12%, 0.5-1CS: 2%_<br>
Problematisch wird es vermutlich, wenn der 3te Wert über 10% liegt (50%-100% vom Channel-Slot, 2ter Time-Slot).<br>
Siehe: [Wiki](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Hintergrundwissen-nRF24#problem-umschalten-auf-den-n%C3%A4chsten-channel-slot)

<br> 

**Test**<br>
Bis jetzt wurden folgende Inverter-Modele getestet: 

|Inverter|FW Version|RF-Modul HW|RF-Modul SW |Result | Re-Request Rate: Old -> New |
|------|--------|----|-----|-----|------|
|HM-300|1.0.14|0.176.0.0|0.176.1.10|Ok|132% -> 3%
|HM-600|1.0.10| ? | ? | Ok | ? -> ?
|HM-1500 | 1.0.18 | ? | ? | Ok | 692% -> 16%
|TSOL-M800 (DE) | ? | ? | ? | Ok | 304% -> 19%

Dabei waren Systeme mit 1-3 HM-Invertern.



