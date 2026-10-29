
***
### Probleme bei Invertern

An meinem HM-300 sind mir mehrere Probleme aufgefallen, die sich negativ auf die DPL-Regelung auswirken. Im Einzelnen sind das:
1. Die Übertragungsfunktion von Limit -> Leistung oder Leistung -> Limit ist nicht linear.
1. Es kommt zu Leistungssprüngen im unterem Limit-Bereich.
1. Der Inverter liefert falsche AC-Leistungs-Messwerte im oberen Limit-Bereich.

Um es nochmal ganz deutlich zu sagen. Das sind Probleme an einem HM-300, mit der Firmware-Version 1.0.14, betrieben an einer 24VDC Batterie.
Ob das bei anderen Invertern und in andern Betriebsfällen genauso ist, kann ich nicht sagen.

Diese für uns mangelhafte Funktionalität können wir, nach meiner Meinung, nicht Hoymiles ankreiden. Immerhin verwenden wir die Inverter in einem Umfeld für das die Inverter nicht entwickelt wurden. Erstens betreiben wir sie an einer Batterie und zweitens verwenden wir ein Limit um eine präzise Null Einspeisung zu realisieren.

***
### Problem 1: Die Übertragungsfunktion ist nicht linear

Die Inverter haben keine lineare Übertragungsfunktion. Zum Beispiel ist ein Limit von 15% bei einem 1000W Inverter nicht immer 150W. Es ist kein Problem, wenn die Abweichung nur ein paar Watt beträgt, aber bei einer höheren Abweichung kann es zu Problemen bei der Regelung kommen.
Der Fehler ist nicht konstant und wird von verschiedenen Faktoren beeinflusst. Dazu gehören zu Beispiel:

* Temperatur des Inverters
* Die Eingangs DC-Spannung
* Die Ausgangs AC-Spannung

Aus eigener Erfahrung weiß ich, das es ganz übel wird, wenn HM-Inverter an 24VDC betrieben werden.

<img width="600" height="420" alt="grafik" src="https://github.com/user-attachments/assets/6d53519d-12d8-4764-9ddc-931a55311315" />


<br>
<br>

Die Grafik zeigt einen HM-300 der an einer Batterie mit 24VDC betrieben wird. Die blaue Linie zeigt die gewünschte lineare Übertragungsfunktion und die grüne Linie die tatsächliche Übertragungsfunktion.
Wenn wir jetzt ein Limit von 80% einstellen erhalten wir 345W und nicht wie gewünscht 260W.
Vernünftig betreiben kann man den Inverter nur im linearen Bereich von ca. 15% - 60% (45W - 180W)

**Gegenmaßnahme:**<br>
Das Problem kann man elegant umgehen, wenn man die lineare Umrechnung durch eine [Adaptive Transfer Funktion](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/ATF) ersetzt.

***
### Problem 2: Leistungssprünge im unterem Limit-Bereich

Wir wissen, das die Inverter bei kleinen Leistungen die Steuerungsmethode von "Kontinuierlichen Betrieb" auf "Lückenden Betrieb" ändern.
In diesem Übergangs-Bereich zwischen "Kontinuierlichen Betrieb" und "Lückenden Betrieb" kommt es zu sprunghaften Leistungsänderungen.
Vermutlich wird mit "keiner" oder "nicht ausreichender" Hysterese gearbeitet und der Inverter springt im Übergangsbereich im zwischen den beiden Fällen hin und her.

Wenn ich bei meinem HM-300 15% Limit einstelle, dann liefert er ca. 45W und arbeitet im "Kontinuierlichen Betrieb"<br>
Wenn ich bei meinem HM-300 14% einstelle, dann liefert er ca. 33W und arbeitet im "Lückenden Betrieb"<br>
Wenn ich bei meinem HM-300 14.5% einstelle, dann springt er alle 2-5 Sekunden zwischen 33W und 45W hin und her.<br>

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/2afd9ce8-89ee-4b6d-839e-83f9fcaf9e29" />

<br>
<br>

Es gibt also eine 'Flicker Zone' in der eine Regelung quasi nicht möglich ist. 
Bei meinem keinen 300W Inverter ist das ein überschaubarer Bereich von ca. 12W (33W-45W). Wenn 2000W Inverter das gleiche Verhalten haben, dann würde das theoretisch 80W (220W-300W) ergeben. Ich denke aber das es nicht ganz so schlimm ist, weil die großen Inverter mehrere MPPT Stufen haben.
   
**Gegenmaßnahme:**<br>
Ich habe eine Idee wie man das Problem umgehen kann [Flicker Zone Detection](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/FZD). Momentan läuft noch die Testphase.

***
###  Problem 3: Der Inverter liefert falsche AC-Messwerte

Die AC-Messwerte weichen teilweise erheblich vom realen Wert ab. 
Zum Beispiel kann ich an meinem HM-300 mit einem externen Powermeter 298W(1) messen während die interne Messung des Inverters 231W(3) liefert.

<img width="300" height="280" alt="grafik" src="https://github.com/user-attachments/assets/a3359874-70e6-4899-adc0-ddaf6b1b8f3a" />

<br>
<br>

**Gegenmaßnahme:**<br>
Die interne Leistungsmessung des Inverters durch ein externes Powermeter ersetzen.

<img width="600" height="130" alt="grafik" src="https://github.com/user-attachments/assets/88e7ce39-1b41-4d65-b82b-83030ad9ca7f" />

<br>

Ein Invertermeter habe ich implementiert. Aber nur sehr rudimentär, und in diesem Zustand werde ich das auch nicht veröffentlichen. 
