
***
### Probleme bei Invertern

An meinem HM-300 sind mir folgende Probleme aufgefallen:
1. Die Übertragungsfunktion ist nicht linear.
1. Leistungssprünge im unterem Limit-Bereich.
1. Der Inverter liefert falsche AC-Messwerte.

Um es nochmal ganz deutlich zu sagen. Das sind Probleme an einem HM-300 mit der Firmware-Version 1.0.14 betrieben an einer 24VDC Batterie.
Ob das bei anderen Invertern in andern Kombinationen genauso ist kann ich nicht sagen.

***
### Problem 1: Die Übertragungsfunktion ist nicht linear

Einige Inverter haben keine lineare Übertragungsfunktion. Zum Beispiel ist ein Limit von 15% bei einem 1000W Inverter nicht immer 150W. Es ist kein Problem, wenn die Abweichung nur ein paar Watt beträgt, aber bei einer höheren Abweichung kann es zu Problemen bei der Regelung führen.

Die Abweichung ist nicht konstant und wird von verschiedenen Faktoren beeinflusst. Dazu gehören zu Beispiel:

* Temperatur des Inverters
* Die Eingangs DC-Spannung
* Die Ausgangs AC-Spannung

Aus eigener Erfahrung weiß ich das es ganz übel wird, wenn HM-Inverter an 24VDC betrieben werden.

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/36d23e61-47d2-4374-94f8-113b3e556263" />

<br>
<br>

Die Grafik zeigt einen HM-300 der an 24V betrieben wird. Die blaue Linie zeigt die gewünschte lineare Übertragungsfunktion und die rote Linie die tatsächliche Übertragungsfunktion.

Vernünftig betreiben kann man den Inverter nur in einem Limit-Bereich von ca. 15% - 70% (45W - 210W)

***
### Problem 2: Leistungssprünge im unterem Limit-Bereich

Wir wissen, das die Inverter bei kleinen Leistungen die Steuerungsmethode von "Kontinuierlichen Betrieb" auf "Lückenden Betrieb" ändern.
Siehe https://github.com/hoylabs/OpenDTU-OnBattery/discussions/2220

Und wir wissen auch, das bei kleinen Leistungen die Inverter keine lineare Übertragungsfunktion haben.
Siehe https://github.com/hoylabs/OpenDTU-OnBattery/discussions/1601

In diesem Übergangs Bereich zwischen "Kontinuierlichen Betrieb" und "Lückenden Betrieb" kommt es zu sprungartigen Leitungsänderungen.

Wenn ich bei meinem HM-300 15% Limit einstelle dann liefert er ca. 45W (15% von 300W = 45W) und arbeitet im "Kontinuierlichen Betrieb"
Wenn ich bei meinem HM-300 14% einstelle dann liefert er ca. 33W (14% von 300W = 42W) und arbeitet im "Lückenden Betrieb"

Wenn ich bei meinem HM-300 auf 14.5% einstelle, dann springt er alle paar Sekunden zwischen 33W und 45W hin und her.

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/2afd9ce8-89ee-4b6d-839e-83f9fcaf9e29" />


***
###  Problem 3: Der Inverter liefert falsche AC-Messwerte

Die AC-Messwerte weichen teilweise erheblich vom realen Wert ab. 
Zum Beispiel kann ich an meinem HM-300 mit einem externen Powermeter 298W(1) messen während die interne Messung des Inverters 231W(3) liefert.

<img width="300" height="280" alt="grafik" src="https://github.com/user-attachments/assets/a3359874-70e6-4899-adc0-ddaf6b1b8f3a" />

<br>
<br>

**Lösung:**<br>
Die interne Leistungsmessung des Inverters durch ein externes Powermeter ersetzen.

<img width="600" height="130" alt="grafik" src="https://github.com/user-attachments/assets/88e7ce39-1b41-4d65-b82b-83030ad9ca7f" />

<br>

Ein Invertermeter habe ich implementiert. Aber nur sehr rudimentär, und in diesem Zustand werde ich das auch nicht veröffentlichen. 
