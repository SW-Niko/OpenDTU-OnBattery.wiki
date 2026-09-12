
***
### Probleme mit der HM-Inverter Kommunikation

Bei der Kommunikation mit den **HM-Invertern** gibt es verschiedene Probleme, die alle in der Funk-Statistik zusammenlaufen.<br>
<br> 
**ACHTUNG:** Kommunikationsprobleme mit **HMS-Invertern** und **HMT-Invertern** werden hier nicht behandelt, weil diese Varianten mit einer anderen Funktechnologie arbeiten.<br>

Die **HM-Inverter** Verbindungsprobleme lassen sich grob in 3 Hauptbereiche aufteilen.

<img width="750" height="350" alt="grafik" src="https://github.com/user-attachments/assets/831c9a4a-f454-4806-a661-6565f71ebc16" />

<br>

**Problem-Bereich 1: Der SPI-Bus**

Der SPI-Bus ist die Kommunikationsschnittstelle zwischen dem ESP32 und dem nRF24. Er arbeitet mit 10MHz und kann Probleme machen, wenn die Leitungen zu lange sind oder wenn zu vielen Störungen in die Leitungen injiziert werden.
Wer jetzt zum Beispiel ein Fusion-Board hat ist wegen der kurzen Verbindungen auf dem Board definitiv nicht betroffen. Wer allerdings einen Eigenbau betreibt, sollte folgendes beachten:

* Die Verbindungsleitungen nicht länger als 40cm machen, ansonsten bekommt man Probleme mit der Signal-Laufzeit.
* Die Leitungen nicht in die Nähe von Störquellen bringen. Im besonderen ist die Nähe zum AC-Ausgang von HM-Invertern zu vermeiden. Wir wissen ja, das Hoymiles wegen Überschreitung der Störausstrahlungs-Grenzen, den Verkauf in Europa eingestellt hat.
* Vorzugsweise eine geschirmte Leitung verwenden oder die einzelnen Adern verdrillen.

Wir haben also ein individuelles Hardware / Aufbau / Verdrahtungs-Problem. Eine neue Software Version wird keine Verbesserung bringen.

<br>

**Problem-Bereich 2: Die Funkverbindung**

Die Funkverbindung zwischen dem nRF24 und dem Inverter kann durch viele Faktoren negativ beeinflusst werden. Dazu zählen:

* Zu weit entfernt vom Inverter
* Zu nahe am Inverter
* Störquellen / Andere Sender in der Nähe
* Kein PA/LNA zwischen nRF24 und Antenne (Power Amplifier / Low Noise Amplification)
* Es gibt nRF24 Plagiate, die hinsichtlich der Qualität nicht ganz so gut sind.
* Schwache Spannungsversorgung wegen langer Leitungen
* Unzureichende kapazitive Stützung des nRF24
* nRF24-Antenne und WiFi-Antenne sind räumlich zu nahe platziert und beeinflussen sich gegenseitig (Sie verwenden den gleichen Frequenzbereich) 

Wir haben also ein individuelles Hardware / Aufbau / Funkumgebung / Verdrahtungs-Problem. Auch hier wird eine neue Software Version keine Verbesserung bringen.

<br>

**Problem-Bereich 3: Channel-Hopping / Synchronisierung**

Die Inverter wechseln zyklisch den Übertragungs-Kanal. Damit die DTU erfolgreich mit dem Inverter kommunizieren kann müssen folgende Bedingen erfüllt werden:
* Die Sende/Empfangs-Kanäle müssen identisch sein
* Die Sende/Empfangs-Kanäle müssen in der gleichen Reihenfolge gewechselt werden
* Die Zeitintervalle der Kanal-Wechsel müssen gleich sein
* DTU und Inverter müssen synchronisiert sein

Und hier haben wir, meiner Meinung nach, ein Problem. Die Kanal-Wechsel auf der DTU Seite sind zu ungenau und dann kann der Inverter sich nicht synchronisieren und wir landen bei einer schlechten Funk-Statistik und Verzögerungen bei der Regelung.

***
### Fazit

Bei "Channel-Hopping / Synchronisierung" gibt es noch Verbesserungspotential. Aber ... wenn es Probleme mit dem SPI-Bus oder der Funkverbindung gibt, dann kann eine bessere Synchronisierung auch keine Wunder vollbringen.

<br>

Ein paar Verbesserungen habe ich mittlerweile erreicht. Eine Testversion und den zugehörigen Sourcecode findet ihr in diesem Repo.

**ACHTUNG: Momentan gibt es 2 Software-Varianten in meinem Repo**

Ohne aktive Synchronisierung (old): [PR #27](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/27) und das [Wiki](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Ohne-aktive-Synchronisierung)<br>
Mit aktiver Synchronisierung (new): [PR #147](https://github.com/SW-Niko/OpenDTU-OnBattery/pull/147) und das [Wiki](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Aktive-Synchronisierung)<br>

Auf meinem System erreiche ich mit aktiver Synchronisation nochmals deutlich bessere Werte. Aber ich lasse vorerst mal beide Varianten bestehen, bis ich positive Testergebnisse von weiteren Testern bekomme.

Siehe auch folgende Wiki Seiten:

[Ohne aktive Synchronisierung](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Ohne-aktive-Synchronisierung)<br>
[Mit aktiver Synchronisierung](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Aktive-Synchronisierung)<br>
[Hintergrundwissen](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Hintergrundwissen-nRF24)












