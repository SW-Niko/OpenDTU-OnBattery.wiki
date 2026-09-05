In Arbeit ...

***
### Problem

Einige Inverter haben keine lineare Übertragungsfunktion. Zum Beispiel ist ein Limit von 15% bei einem 1000W Inverter nicht immer 150W. Es ist kein Problem wenn die Abweichung nur ein paar Watt beträgt, aber bei höheren Abweichung führt es zu Problemen bei der Regelung.

Die Abweichung ist nicht konstant und wird von verschiedenen Faktoren beeinflusst. Dazu gehören zu Beispiel:

* Temperatur des Inverters
* Die Eingangs DC-Spannung
* Die Ausgangs AC-Spannung

Aus eigener Erfahrung weiß ich das es ganz übel wird, wenn HM-Inverter an 24VDC betrieben werden.

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/36d23e61-47d2-4374-94f8-113b3e556263" />

<br>
<br>

Die Grafik zeigt einen HM-300 der an 24V betrieben wird. Die blaue Linie zeigt die gewünschte lineare Übertragungsfunktion und die rote Linie die tatsächliche Übertragungsfunktion.

Vernünftig betreiben kann man den Inverter nur ein einem Limit-Bereich von 15% - 70% (45W - 210W)


Überschwingen und seltsames Regelverhalten ist momentan ja ein großes Thema in der Community. Und auch meine Anlage war davon betroffen. Aber mittlerweile konnte ich die Kernproblematik identifizieren und beseitigen.

Langsam…jetzt nicht euphorisch werden. Es gibt viele verschiedene Ursachen für Regelprobleme und ich habe nur eines und vermutlich auch noch ein sehr spezielles Regelproblem gelöst.
