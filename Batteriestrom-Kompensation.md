
***
### Funktionsweise
Kompensation von Entlade- und Ladeströmen, über eine kontinuierliche Berechnung der Batterie-Leerlaufspannung.<br>
Die Batterie Leerlaufspannung ist die Spannung, die an den Polen der Batterie anliegt, wenn kein Strom fließt. Wenn die Batterie entladen oder geladen wird dann bewirkt der Strom, der über den Innenwiderstand der Batterie fließt eine Spannungsabfall. Je nach Richtung des Stroms, ist die an den Polen gemessene Batteriespannung dann niedriger oder höher als die Leerlaufspannung.

Dieser Spannungsabfall führt zu einem Fehler beim Vergleich der Batteriespannung mit einem Start-Spannungs-Schwellwert oder Stop-Spannungs-Schwellwert. Im Endeffekt führt es dazu, das z.B. der Inverter zu früh eingeschaltet oder zu früh ausgeschaltet wird.

Hier greift die Batteriestrom-Kompensation ein und reduziert den Fehler. Eine 100% Kompensation ist wegen des stark schwankenden Innenwiderstandes der Batterie und der damit verbundenen Gefahr einer Überkompensation nicht möglich.<br>
<br>
Im Prinzip macht die Batteriestrom-Kompensation das gleiche wie die DPL-Lastkompensation bietet aber einige entscheidende Vorteile.

|    | Batteriestrom-Kompensation | DPL-Lastkorrektur |
| -- | -------------------------- | -------------------- |
| Ort der Spannungsmessung | Immer an der Batterie | _So nahe an der Batterie wie möglich_ |
| Strommessung / Leistung | Immer an der Batterie | _Immer am Inverter_ |
| DC-Puls Widerstand | Wird automatisch ermittelt | --- |
| Lastkorrekturfaktor | --- | _Manuelles Messen erforderlich_ |
| Funktioniert auch, wenn die Batterie geladen wird | Ja | _Nein_ |
| Energiequellen (Ladegeräte) verfälschen das Ergebnis | Nein | _Ja_ |
| Arbeitet auch ohne Batterie Datenanbieter | _Nein_ | Ja |
| Gefahr der Überkompensation | Nein | _Ja_ |
<br>
<br>
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/1449423a-b98f-445c-b600-17467dbddf60" />
<br>
<br>

***
### Achtung
Die Leerlaufspannung / Batteriestrom-Kompensation wird dem "DPL" als mögliche Option zur Verfügung gestellt. Damit der "DPL" von dieser Möglichkeit auch Gebrauch macht, muss er zwingend auf die Verwendung von Spannungs-Schwellwerten konfiguriert werden. Solange er nur auf SoC-Schellen schaut, bleibt die Batteriestrom-Kompensation de-facto ungenutzt.
Das Gleiche gilt im übrigen auch für die DPL-Lastkorrektur. 

***
### Konfiguration
Konfiguriert wird die "Batteriestrom-Kompensation" über Einstellungen -> Battery Guard <br>
<br>
<img width="600" height="240" alt="grafik" src="https://github.com/user-attachments/assets/bbc54cfe-a665-489b-a489-6e1a4003ddbc" />
<br>
<br>
**Aktiviere Batteriestrom-Kompensation:** Aktivieren/Deaktivieren der „Batteriestrom-Kompensation“. Die"Batteriestrom-Kompensation" hat eine höhere Priorität als die DPL-Lastkorrektur.<br>
**Aktiviere Stop-Spannungs Limiter:** Der Limiter kann optinal aktiviert werden. Ein ausführliche Beschreibung ist unter "Stop-Spannungs Limiter" zu finden.<br>
**DC-Puls Widerstand:** Der DC-Puls Widerstand wird automatisch ermittelt, was allerdings einige Zeit in Anspruch nimmt. Falls der Wert im Datenblatt der Batterie angegeben oder bekannt ist, dann kann er hier als "Start-Wert" hinterlegt werden. <br>
**DPL Start-Schwellwert:** Anzeige des im DPL konfigurierten Wertes. Wert ändern ist hier nicht möglich.<br> 
**DPL Stop-Schwellwert:** Anzeige des im DPL konfigurierten Wertes. Wert ändern ist hier nicht möglich.<br> 

***
### Information
Informationen bekommt man über Info -> Battery Guard<br>
<br>
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/66b72595-dc47-41c4-a89f-33362f3c9210" />
