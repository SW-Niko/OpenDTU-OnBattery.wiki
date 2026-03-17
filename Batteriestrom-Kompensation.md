
***
### Funktionsweise
Kompensation von Entlade- und Ladeströmen, über eine kontinuierliche Berechnung der Batterie-Leerlaufspannung.<br>
Die Batterie Leerlaufspannung ist die Spannung, die an den Polen der Batterie anliegt, wenn kein Strom fließt. Wenn die Batterie entladen oder geladen wird dann bewirkt der Strom, der über den Innenwiderstand der Batterie fließt einen Spannungsabfall. Je nach Richtung des Stroms, ist die an den Polen gemessene Batteriespannung dann niedriger oder höher als die Leerlaufspannung.

Dieser Spannungsabfall führt zu einem Fehler beim Vergleich der Batteriespannung mit einem Start-Spannungs-Schwellwert oder Stop-Spannungs-Schwellwert. Im Endeffekt führt es dazu, das z.B. der Inverter zu früh eingeschaltet oder zu früh ausgeschaltet wird.

Hier greift die Batteriestrom-Kompensation ein und reduziert den Fehler. Eine 100% Kompensation ist wegen des stark schwankenden Innenwiderstandes der Batterie und der damit verbundenen Gefahr einer Überkompensation nicht möglich.<br>
<br>
Im Prinzip macht die Batteriestrom-Kompensation das gleiche wie die DPL-Lastkompensation, bietet aber einige entscheidende Vorteile.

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
* Die Leerlaufspannung / Batteriestrom-Kompensation wird dem "DPL" als mögliche Option zur Verfügung gestellt. Damit der "DPL" von dieser Möglichkeit auch Gebrauch macht, muss er zwingend auf die Verwendung von Spannungs-Schwellwerten konfiguriert werden. Solange er nur auf SoC-Schwellwerte schaut, bleibt die Batteriestrom-Kompensation de-facto ungenutzt.
Das Gleiche gilt im übrigen auch für die DPL-Lastkorrektur.
* Die"Batteriestrom-Kompensation" hat eine höhere Priorität als die "DPL-Lastkorrektur". Sollte die Berechnung der Leerlaufspannung nicht möglich sein, dann wird als Fallback wieder die "DPL-Lastkorrektur" verwendet. 

***
### Konfiguration
Konfiguriert wird die "Batteriestrom-Kompensation" über Einstellungen -> Battery Guard <br>
<br>
<img width="600" height="170" alt="grafik" src="https://github.com/user-attachments/assets/f78146ea-76c9-4cba-9ea5-95d7f3d3183a" />
<br>
<br>
**Aktiviere Batteriestrom-Kompensation:** Aktivieren/Deaktivieren der „Batteriestrom-Kompensation“.<br>
**Aktiviere Stop-Spannungs Limiter:** Der Limiter kann optinal aktiviert werden. Ein ausführliche Beschreibung ist unter "Stop-Spannungs Limiter" zu finden.<br>
**DC-Puls Widerstand:** Der DC-Puls Widerstand wird automatisch ermittelt, was allerdings einige Zeit in Anspruch nimmt. Falls der Wert im Datenblatt der Batterie angegeben oder bekannt ist, dann kann er hier als "Start-Wert" hinterlegt werden.<br>

***
### Information
Informationen bekommt man über Info -> Battery Guard<br>
<br>
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/66b72595-dc47-41c4-a89f-33362f3c9210" />
<br>
<br>
**Status:** Aktiviert oder nicht aktiviert<br>
**Zustand:** Zeigt an ob eine Berechnung möglich ist.<br>
**DC-Pulse Widerstand:** Der für die Berechnung verwendete Widerstand. Wenn kein Wert zur Verfügung steht wird "---" angezeigt.<br>
**Berechnete Leerlaufspannung:** Die aktuelle Leerlaufspannung der Batterie. Wenn kein Wert zur Verfügung steht wird "---" angezeigt.<br>


***
### Logging
Um weitere Informationen zu erhalten kann man den Batterie Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>
<br>
[18:13:32.021] D (721220) battery: [Guard]<br>
[18:13:32.021] D (721220) battery: [Guard] ------------- Battery Guard Report (every minute) -------------<br>
[18:13:32.021] D (721221) battery: [Guard]<br>
[18:13:32.021] D (721221) battery: [Guard] Quality of the battery data: Sufficient<br>
[18:13:32.021] D (721221) battery: [Guard] Voltage resolution: 1mV, Current resolution: 1mA<br>
[18:13:32.073] D (721221) battery: [Guard] Measurement period: 1001ms, V-I time stamp delay: 0ms<br>
[18:13:32.073] D (721221) battery: [Guard]<br>
[18:13:32.073] D (721221) battery: [Guard] Voltage Drop Compensation: Enabled<br>
[18:13:32.073] D (721221) battery: [Guard] State: Active<br>
[18:13:32.073] D (721221) battery: [Guard] Open circuit voltage: 26.045V, Actual battery voltage: 26.044V<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance in use: 14.4mOhm [Calculated: 14.4mOhm, Configured: 14.0mOhm]<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance calc.: 14.4mOhm_avg [Min: 14.4mOhm, Max: 14.4mOhm, Amount: 10]<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance calculation state: Start data available<br>
[18:13:32.282] D (721222) battery: [Guard]<br>
...<br>
...<br>
[18:13:32.380] D (721223) battery: [Guard] ---------------------------------------------------------------<br>
[18:13:32.380] D (721223) battery: [Guard]<br> 