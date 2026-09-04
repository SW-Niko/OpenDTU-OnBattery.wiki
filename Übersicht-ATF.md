In Arbeit ...

***
### Problem

Die Inverter haben eine nichtlineare Übertragungsfunktion. Zum Beispiel ist ein Limit von 15% bei einem 1000W Inverter nicht immer 150W. In einigen Bereichen ist die Abweichung gering und zu vernachlässigen, in anderen Bereichen ist die Abweichung störend.

Zusätzlich ist die Abweichung nicht konstant und wird von einigen Faktoren beeinflusst:

* Temperatur
* DC-Spannung
* AC-Spannung

Ganz übel ist es, wenn HM-Inverter an 24VDC betrieben werden.

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/36d23e61-47d2-4374-94f8-113b3e556263" />

<br>
<br>

Die Grafik zeigt einen HM-300 der an 24V betrieben wird. Die blaue Linie zeigt die gewünschte linearen Übertragungsfunktion und die rote Linie den gemessenen Verlauf.


Darum erst mal eine Spezifikation von meinem Regel-Problem.
In meiner (kleinen) Anlage werkelt ein alter HM-300 der über eine 24V Batterie versorgt wird.
Und in dieser Kombination treten Regelprobleme auf. Zum Beispiel liegen die AC Werte weit daneben, das Limit wird nicht eingehalten, Überschwingen und auch permanentes Schwingen obwohl sich der Verbrauch nicht ändert.

Das Kernproblem liegt bei 2 HM-300 Fehlern.

    Die Inverter AC Messung ist ungenau und nicht besonders zuverlässig.
    Die Übertragungsfunktion von Limit [%] auf AC-Leistung [W] ist nicht linear.

Beide Probleme habe ich behoben.

    Die Inverter AC-Messung habe ich durch ein externes Powermeter ersetzt.
    Die nicht lineare Übertragungsfunktion durch eine adaptive Übertragungstabelle ersetzt.

<img width="700" height="150" alt="grafik" src="https://github.com/user-attachments/assets/afb48ae4-75d0-4212-96ba-7089a5a513e8" />

<br>

<img width="500" height="300" alt="grafik" src="https://github.com/user-attachments/assets/36d23e61-47d2-4374-94f8-113b3e556263" />

<br>

Überschwingen und seltsames Regelverhalten ist momentan ja ein großes Thema in der Community. Und auch meine Anlage war davon betroffen. Aber mittlerweile konnte ich die Kernproblematik identifizieren und beseitigen.

Langsam…jetzt nicht euphorisch werden. Es gibt viele verschiedene Ursachen für Regelprobleme und ich habe nur eines und vermutlich auch noch ein sehr spezielles Regelproblem gelöst.
