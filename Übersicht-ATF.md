
***
### Probleme bei Invertern

An meinem HM-300 sind mir folgende Probleme aufgefallen:
* Die Übertragungsfunktion ist nicht linear.
* Leistungssprünge im unterem Limit-Bereich.
* Falsche AC-Messwerte.


***
### Die Übertragungsfunktion ist nicht linear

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

<img width="400" height="375" alt="grafik" src="https://github.com/user-attachments/assets/061d8c62-bae5-43a4-b799-956adab52518" />


***
### Leistungssprünge im unterem Limit-Bereich

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/2afd9ce8-89ee-4b6d-839e-83f9fcaf9e29" />


***
### Falsche AC-Messwerte


***
### Lösung

Die Abweichungen sind weder konstant noch berechenbar und auch das Hinterlegen einer gemessenen Korrekturtabelle macht wenig Sinn.

Ich arbeite mit einer Transfer Funktion, genauer gesagt mit einer ATF (Adaptive Transfer Funktion).

Und die funktioniert folgendermaßen:
* Ich sammle Limit-Werte und die zugehörigen AC-Messwerte
* Daraus bilde ich eine Korrekturtabelle
* Die ATF berechnet mit Hilfe der Korrekturtabelle den gesuchten Gegenwert Für ein gegebenes Limit kann der zugehörige Leistungswert berechnet werden und für einen gegebenen Leistungswert kann das zugehörige Limit berechnet werden.
* Jeder neue Messwert verändert die Korrekturtabelle. 
* Die Korrekturtabelle wird mit der Zeit immer genauer und passt sich laufend an Temperatur, Batteriespannung oder andere Faktoren an.

