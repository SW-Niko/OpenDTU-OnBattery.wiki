***
### Funktionsweise
Der "Stop-Spannungs Limiter" begrenzt nahe der Batterie-Stopschwelle die maximal entnehmbare Leistung. Diese Grenze wird vorausschauend und dynamisch aus der aktuellen Batteriespannung und dem DC-Puls Widerstand berechnet.

* Dynamisch: Das Limit folgt der Batteriespannung. Je näher man der  Batterie-Stopschwelle kommt desto kleiner wird die entnehmbare Leistung.
* Vorausschauend: Es werden nur Leistungen zugelassen, die nicht zu einer Unterschreitung des Batterie-Stop-Schwellenwertes führen würden.

Erst wenn die Inverter Leistung bis zum minimalen Leistungslimit reduziert wurde und der Batterie-Stop-Schwellenwert unterschritten ist, wird die Energieentnahme aus der Batterie gestoppt.<br>
<br>
**Achtung:** Wenn der "Stop-Spannungs Limiter" aktiviert ist, dann wird auch die DPL Spannungs Stop-Schwelle verwendet. Die DPL SoC Stop-Schwelle ist deaktiviert.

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
| Element | Beschreibung |
| --      | --           |
| Aktiviere Stop-Spannungs Limiter: | Aktiviert oder Deaktiviert den "Stop-Spannungs Limiter". Es wird die Spannungs Stop-Schwelle verwendet. Die SoC Stop-Schwelle wird nicht mehr beachtet. |
<br>

***
### Informationen
Informationen bekommt man über Info -> Battery Guard.<br>
<br>
<img width="600" height="240" alt="grafik" src="https://github.com/user-attachments/assets/863cf1a4-b7ec-45f9-a8ec-a9ea723001da" />
<br>
<br>
| Element | Beschreibung |
| --      | --           |
| Status:  | „Stop-Spannungs Limiter“ aktiviert oder nicht aktiviert.|
| Zustand: | Zeigt an, in welchen Zustand sich der „Stop-Spannungs Limiter“ befindet.|
| Momentanes Leistungslimit: | Das aktuelle Leistungslimit für alle Batterie-Versorgten-Inverter. „---“ zeigt an das der DPL mit seinem normalen Wert arbeitet.|
| Qualität der Regelung: | Zeigt an, ob die Limiter-Regelschleife stabil ist. Es gibt 5 Stufen: "No Data", "Excellent", "Good", "Bad" und "Very bad". Wenn permanent die beiden letzten Werte angezeigt werden, dann ist es besser den Limiter zu deaktivieren.|
| Zeit im Limitbereich: | Start- und Stop-Zeitpunkt des Limiters.|
| Letzte Stop-Zeit: | Zeitpunkt der Inverter Abschaltung.|
| Letzter Stop-Grund: | Ursache der Abschaltung. Dort sollte immer "Stopped by voltage limiter" stehen. Aber es gibt auch einen 2 Minuten Fallback, der eingreift, wenn der Limiter es nicht rechtzeitig schafft die Leistung zu reduzieren. Dann wird "Stopped by overtime" angezeigt. |

***
### Logging
Um weitere Informationen zu erhalten kann man den Batterie Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>

[18:13:32.021] D (721220) battery: [Guard]<br> 
[18:13:32.021] D (721220) battery: [Guard] ------------- Battery Guard Report (every minute) -------------<br>
[18:13:32.021] D (721221) battery: [Guard] <br>
...<br>
...<br>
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
...<br>
...<br>
[18:13:32.380] D (721223) battery: [Guard] ---------------------------------------------------------------<br>
[18:13:32.380] D (721223) battery: [Guard] <br>


***
### Weitere Informationen

Berechnet wird immer ein Limit für alle batterie-versorgten Inverter. Bei der Aufteilung auf einzelne Inverter mit mit einer Hysterese von 0W gerechnet.