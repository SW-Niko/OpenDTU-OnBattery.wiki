
***
### Funktionsweise
Die Batterie Leerlaufspannung (Open Circuit Voltage) ist die Spannung, die an den Polen der Batterie anliegt, wenn kein Strom fließt. Wenn die Batterie entladen oder geladen wird dann bewirkt der Strom am Innenwiderstand der Batterie einen Spannungsabfall. Je nach Richtung des Stroms ist die an den Polen gemessene Batteriespannung dann niedriger oder höher als die Leerlaufspannung.

Der Spannungsabfall führt zu einem Fehler beim Vergleich mit dem Start-Schwellwert und dem Stop-Schwellwert. Im Endeffekt wird der Inverter dann zu früh eingeschaltet oder zu früh ausgeschaltet.

Hier greift die Batteriestrom-Kompensation ein und reduziert den Fehler. Eine 100% Kompensation ist wegen des stark schwankenden Innenwiderstandes der Batterie nicht möglich.<br>
<br>
Im Prinzip macht die Batteriestrom-Kompensation das gleiche wie die DPL-Lastkompensation bietet aber einige entscheidende Vorteile.

|    | Batteriestrom-Kompensation | DPL-Lastkompensation |
| -- | -------------------------- | -------------------- |
| Ort der Spannungsmessung | Immer an der Batterie | So nahe an der Batterie wie möglich |
| Strommessung / Leistung | Immer an der Batterie | Immer am Inverter |
| DC-Puls Widerstand | Wird kontinuierlich und automatisch ermittelt | --- |
| Load correction factor | --- | Statisch konfiguriert |
| Funktioniert wenn die Batterie geladen wird | ja | Nein|
| Zusätzliche aktive Energiequellen verfälschen das Ergebnis | Nein | Ja |
| Arbeitet auch ohne Batterie Datenanbieter | Nein | Ja |
| Gefahr der Überkompensation | Nein | Ja|
<br>
<br>
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/1449423a-b98f-445c-b600-17467dbddf60" />


***
### Konfiguration
Die "Batteriestrom-Kompensation" wird über Einstellungen -> Battery Guard <br>
<br>
<img width="600" height="240" alt="grafik" src="https://github.com/user-attachments/assets/bbc54cfe-a665-489b-a489-6e1a4003ddbc" />

***
### Information
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/66b72595-dc47-41c4-a89f-33362f3c9210" />
