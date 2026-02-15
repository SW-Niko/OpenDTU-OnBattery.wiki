***
### Funktionsweise
Der "Stop-Spannungs Limiter" begrenzt nahe der Batterie-Stopschwelle die maximal entnehmbare Leistung. Diese Grenze wird vorausschauend und dynamisch aus der aktuellen Batteriespannung und dem DC-Puls Widerstand berechnet.

* Dynamisch: Das Limit folgt der Batteriespannung. Je näher man der  Batterie-Stopschwelle kommt desto kleiner wird die entnehmbare Leistung.
* Vorausschauend: Es werden nur Leistungen zugelassen, die nicht zu einer Unterschreitung des Batterie-Stop-Schwellenwertes führen würden.

Erst wenn die Inverter Leistung bis zum minimalen Leistungslimit reduziert wurde und der Batterie-Stop-Schwellenwert unterschritten ist, wird die Energieentnahme aus der Batterie gestoppt.

Der Limiter Ansatz bietet noch weitere Vorteile:

* Er arbeitet auch in die andere Richtung. Er ermöglicht ein sanftes Anfahren der Leistungsentnahme bei Spannungen nahe der Batterie-Stop-Schwelle. Zum Beispiel: morgens, wenn die Batterie sehr entladen ist und die Sonne langsam wieder Energie liefert. Das ermöglicht auch das die Startschwelle und die Stopschwelle sehr nahe zusammenliegen können.

* Und weil der Limiter in beide Richtungen arbeitet, ergibt sich auch noch ein sehr schöner Nebeneffekt.
Tagsüber wenn wenig Energie von der Sonne kommt wird der Inverter quasi auf die Sonnenenergie geregelt. Eine Art „Solar-Passthrough“ an der Batterie-Abschalt-Schwelle. Dabei ist es egal ob die Sonnen Energie über einen Solar-Laderegler oder über einen AC-Laderegler eingespeist wird.

***
### Konfiguration
Konfiguriert wird der „Stop-Spannungs Limiter“ über Einstellungen -> Battery Guard.<br>
<br>
<img width="600" height="240" alt="grafik" src="https://github.com/user-attachments/assets/bbc54cfe-a665-489b-a489-6e1a4003ddbc" />
<br>
<br>
**Aktiviere Stop-Spannungs Limiter:** Aktiviert oder Deaktiviert den "Stop-Spannungs Limiter".<br>
<br>

***
### Informationen
Informationen bekommt man über Info -> Battery Guard.<br>
<br>
<img width="600" height="240" alt="grafik" src="https://github.com/user-attachments/assets/863cf1a4-b7ec-45f9-a8ec-a9ea723001da" />
<br>
<br>
**Status:** „Stop-Spannungs Limiter“ aktiviert oder nicht aktiviert.<br>
**Zustand:** Zeigt an, in welchen Zustand sich der „Stop-Spannungs Limiter“ befindet.<br>
**Momentanes Leistungslimit:** Das aktuelle Leistungslimit für alle Batterie-Versorgten-Inverter. „---“ zeigt an das der DPL mit seinem normalen Wert arbeitet.<br>
**Qualität der Regelung:** Zeigt an, ob die Limiter-Regelschleife stabil ist. Es gibt 5 Stufen: "No Data", "Excellent", "Good", "Bad" und "Very bad". Wenn permanent die beiden letzten Werte angezeigt werden, dann ist es besser den Limiter zu deaktivieren.<br>
**Zeit im Limitbereich:** Start- und Stop-Zeitpunkt des Limiters.<br>
**Letzte Stop-Zeit:** Zeitpunkt der Inverter Abschaltung.<br>
**Letzter Stop-Grund:** Ursache der Abschaltung. Dort sollte immer "Stopped by voltage limiter" stehen. Aber es gibt auch einen 2 Minuten Fallback, der eingreift, wenn der Limiter es nicht rechtzeitig schafft die Leistung zu reduzieren. Dann wird "Stopped by overtime" angezeigt.

***
### Logging
Um weitere Informationen zu erhalten kann man den Batterie Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>

[18:13:32.021] D (721220) battery: [Guard]<br> 
[18:13:32.021] D (721220) battery: [Guard] ------------- Battery Guard Report (every minute) -------------<br>
[18:13:32.021] D (721221) battery: [Guard] <br>
[18:13:32.021] D (721221) battery: [Guard] Quality of the battery data: Sufficient<br>
[18:13:32.021] D (721221) battery: [Guard] Voltage resolution: 1mV, Current resolution: 1mA<br>
[18:13:32.073] D (721221) battery: [Guard] Measurement period: 1001ms, V-I time stamp delay: 0ms<br>
[18:13:32.073] D (721221) battery: [Guard] <br>
[18:13:32.073] D (721221) battery: [Guard] Voltage Drop Compensation: Enabled<br>
[18:13:32.073] D (721221) battery: [Guard] State: Active<br>
[18:13:32.073] D (721221) battery: [Guard] Open circuit voltage: 26.045V, Actual battery voltage: 26.044V<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance in use: 14.4mOhm [Calculated: 14.4mOhm, Configured: 14.0mOhm]<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance calc.: 14.4mOhm_avg [Min: 14.4mOhm, Max: 14.4mOhm, Amount: 10]<br>
[18:13:32.073] D (721221) battery: [Guard] Resistance calculation state: Start data available<br>
[18:13:32.282] D (721222) battery: [Guard] <br>
[18:13:32.282] D (721222) battery: [Guard] Stop-Voltage Limiter: Enabled<br>
[18:13:32.282] D (721222) battery: [Guard] State: Idle<br>
[18:13:32.282] D (721222) battery: [Guard] Limiting active: No<br>
[18:13:32.282] D (721222) battery: [Guard] Inside limiting area: No<br>
[18:13:32.282] D (721222) battery: [Guard] Actual limit: 150W [22W-150W]<br>
[18:13:32.282] D (721222) battery: [Guard] Regulation quality: No data<br>
[18:13:32.282] D (721222) battery: [Guard] Regulation quality counter: 0.00 avg [Max: 0, Amount: 0]<br>
[18:13:32.282] D (721222) battery: [Guard] Safety counter: 0, Use lower power limit: 0<br>
[18:13:32.282] D (721222) battery: [Guard] Last active time: No data<br>
[18:13:32.333] D (721222) battery: [Guard] Target voltage range: 25.400V - 25.400V<br>
[18:13:32.333] D (721222) battery: [Guard] Delta to target voltage: 0mV_avg [Min: 0mV, Max: 0mV, Amount: 0]<br>
[18:13:32.333] D (721222) battery: [Guard] <br>
[18:13:32.333] D (721222) battery: [Guard] Recharge Helper: Enabled<br>
[18:13:32.333] D (721222) battery: [Guard] State: Idle<br>
[18:13:32.333] D (721222) battery: [Guard] Configuration error: No<br>
[18:13:32.333] D (721222) battery: [Guard] Using 100% SoC time from: Battery<br>
[18:13:32.333] D (721222) battery: [Guard] Time since the start of the cycle: 4 days<br>
[18:13:32.333] D (721222) battery: [Guard] Start day of state 'Increase Thresholds: 6<br>
[18:13:32.380] D (721222) battery: [Guard] Start day of state 'Decrease Power': 20<br>
[18:13:32.380] D (721223) battery: [Guard] Start day of state 'Keep Limits': 26<br>
[18:13:32.380] D (721223) battery: [Guard] Voltage Start Threshold: 0.000V [25.80V-27.00V]<br>
[18:13:32.380] D (721223) battery: [Guard] Voltage Stop Threshold: 0.000V [25.40V-26.80V]<br>
[18:13:32.380] D (721223) battery: [Guard] Power Limit: 0W [50W-150W]<br>
[18:13:32.380] D (721223) battery: [Guard] ---------------------------------------------------------------<br>
[18:13:32.380] D (721223) battery: [Guard] <br>
