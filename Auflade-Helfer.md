
***
### Funktionsweise

Bitte PDF öffnen: 
[RechargeHelper.pdf](https://github.com/user-attachments/files/25111491/RechargeHelper.pdf)


***
### Funktionsweise
Der „Recharge Helper“ unterstützt die Batterie mit folgenden Funktionen:
* Kalibrieren des SoC, indem die Batterie in definierbaren Zeitabständen auf 100% SoC aufgeladen wird.
* Verhindert das die Batterie bei reduzierter Sonnenenergie (Winter), die meiste Zeit in der Nähe der Stop-Schwelle festhängt.

Es handelt sich dabei strenggenommen um eine Art indirekter Unterstützung, weil die Batterie nicht aktiv z.B. über einen AC-Charger geladen wird. Sondern eher passiv, weil die verfügbare Sonnenenergie verstärkt in die Batterie geleitet wird. Bei entsprechender Konfigurierung kann man z.B erreichen, das der „Recharge Helper“ im Sommer gar nicht eingreift und im Winter alle 4 Wochen die Batterie auf 100% SoC auflädt.
<br>
<br>
Um dies zu erreichen, arbeitet der Recharge Helper mit vier verschiedenen Bereichen:

**Bereich 1 / Idle:** Der "Auflade Helfer" ist nicht aktiv. Der DPL verwendet seine konfigurierten Werte.<br>
**Bereich 2 / Erhöhe-Schwellwerte:** Der "Auflade Helfer" erhöht täglich schrittweise die Start/Stop-Schwellwerte (Prozent oder Spannung), sodass die Batterie auf einen höheren Wert aufgeladen wird.<br>
**Bereich 3 / Reduziere-Leistungslimit:** Der "Auflade Helfer" verringert täglich schrittweise die maximale Inverter Leistung, sodass mehr Energie in der  Batterie landet. Die Start/Stop-Schwellwerte behalten den Ziel-Wert von Bereich 2.<br>
**Bereich 4 / Halte die Ziel-Werte:** Der "Auflade Helfer" behält die Ziel-Werte von Bereich 2 und 3.<br>

* Von der Batterie benutzen wir die Zeitinformation, wann die Batterie zuletzt 100% SoC hatte.
* Vom DPL verwenden wir die beiden Start/Stop-Schwellenwerte und die Maximale Gesamtausgangsleistung als Anfangs-Werte.
* Im „Recharge Helper“ definieren wir zusätzlich noch Start/Stop-Schwellenwerte und eine Maximale Gesamtausgangsleistung als Ziel-Werte.
* Und dann werden zuerst die Schwellenwerte täglich um 12:00 Uhr prozentual vom Anfangs-Wert auf den Ziel-Wert angehoben.
* Nachdem die Ziel-Werte bei den Schwellen erreicht wurden wird die Maximale Gesamtausgangsleistung täglich um 12:00 abgesenkt.
* Nachdem auch die Maximale Gesamtausgangsleistung auf den Ziel-Wert abgesenkt wurde sind alle drei Ziel-Werte erreicht und bleiben in diesem Zustand.
* Auf diese Weise durchlaufen wir 4 unterschiedliche konfigurierbare Stufen.
* Wenn zu irgendeinem Zeitpunkt, die Batterie wieder 100% SoC erreicht, startet der Zyklus wieder vom Anfang (Idle).
<br>
<img width="500" height="260" alt="grafik" src="https://github.com/user-attachments/assets/c67032fe-f756-429f-95fa-c22856eb5538" />
<br>

***
### Konfiguration
Konfiguriert wird der „Recharge Helper“ über Einstellungen > Battery Guard.<br>
<img width="500" height="350" alt="grafik" src="https://github.com/user-attachments/assets/a8c4a8aa-8add-44b9-b734-5c8b78d8c2c7" />
<br>

**Aktiviere Auflade Helfer:** Aktivieren/Deaktivieren des „Recharge Helpers“<br>
**Deaktiviere Überschüssige Solarenergie:** Funktionen wie Full Solar-Passthrough werden automatisch deaktiviert, wenn die Idle Zeitdauer überschritten wird.Dadurch landet mehr Sonnenenergie in der Batterie und sie wird schneller wieder aufgeladen.<br>
**Verwende Spannungs-Schwellwerte:** Umschalten der Schwellwerte von SoC auf Spannung. Die DPL Start/Stop-Schwellenwerte und die „Recharge Helper“ Ziel-Start/Stop-Schwellenwerte müssen identische physikalische Größen verwenden. Entweder alle in SoC oder alle in Spannung.<br>
**Idle Zeitdauer:** Definiert wie viele Tage der „Recharge Helper“ im Idle Zustand bleibt. In dieser Zeitdauer ist der "Recharge Helper" passiv. Der DPL arbeitet ganz normal mit seinen Werten. Mit 0 kann man Idle Zeitdauer überspringen.<br>
**Erhöhe-Schwellwerte Zeitdauer:** Definiert wie viele Tage der „Recharge Helper“ im Erhöhe-Schwellwerte Zustand bleibt. In dieser Stufe werden die Start/Stop-Schwellenwerte täglich angehoben. Am letzten Tag werden die Ziel Werte erreicht. Mit 0 kann man die Stufe überspringen.<br>
**Reduziere-Leistungslimit Zeitdauer:** Definiert wie viele Tage der „Recharge Helper“ im Reduziere-Leistungslimit Zustand bleibt. In dieser Stufe bleiben die Werte von der vorherigen Stufe bestehen und es wird zusätzlich das obere Leistungslimit täglich verringert. Am letzten Tag erreichen wir den Ziel Wert. Mit 0 kann man die Stufe überspringen.<br>
**Ziel Start-Schwellwert:** Der Zielwert auf den der Start-Schwellwert kontinuierlich angehoben wird. Er muss größer als der DPL Start-Schwellenwert und größer als der Ziel Stop-Schwellenwert sein.<br>
**Ziel Stop-Schwellwert:** Der Zielwert auf den der Stop-Schwellwert kontinuierlich angehoben wird. Muss größer als der DPL Stop-Schwellenwert sein.<br>
**Ziel maximales Leistungslimit:** Der Zielwert auf den das maximale Leitungslimit in der Reduziere-Leistungslimit Zeitdauer abgesenkt wird. Er muss kleiner als das DPL Leistungslimit sein.<br>
<br>

***
### Informationen
Informationen bekommt man über Info -> Battery Guard
<br>
<img width="500" height="200" alt="grafik" src="https://github.com/user-attachments/assets/050ae4db-7e66-4e9e-97aa-367ff0649fb7" />
<br>

**Status:** „Recharge Helper“ aktiviert oder nicht aktiviert.<br>
**Zustand:** Off: Nicht aktiviert, Error: Konfigurationsfehler, Startup: „Recharge Helper“ ist in wenigen Sekunden aktiv, Idle: Idle Zustand, Increase-Thresholds Duration: Erhöhe-Schwellwerte Zeitdauer, Decrease-Power Duration: Reduziere-Leistungslimit Zeitdauer, Hold: Alle Ziel-Werte erreicht.<br>
**Tage seit der SoC Kalibrierung:** Wie viele Tage sind seit der letzten Kalibrierung vergangen.<br>
**Momentaner Start-Schwellenwert:** Zeigt den aktuellen Schwellenwert an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>
**Momentaner Start-Schwellenwert:** Zeigt den aktuellen Schwellenwert an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>
**Momentanes Leistungs-Limit:** Zeigt das aktuelle Leistungslimit an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>

***
### Hinweise

* Der „Recharge Helper“ überprüft den logischen Zusammenhang der Schwellenwerte und des Leistungslimits. Bei einem Fehler geht der Zustand auf Error.
* Einige Batterien liefern nativ keine Zeitinformation, wann zuletzt 100% SoC erreicht wurden. Um diesen Mangel zu beheben, wurden alle Batterie Provider mit einer allgemeinen Erkennung ausgestattet. Werden 100% SoC erreicht, dann wird die Zeit festgehalten und persistent im Runtime-File gespeichert. Falls beim Start des „Recharge Helpers“ kein gültiger Wert verfügbar ist, wird als Fallback die aktuelle Systemzeit verwendet.
* In der Hold Zeitdauer verwendet der DPL alle drei Ziel-Werte.
* Bei gemischten Systemen (Solar, Batterie, Smart-Batterie) gilt das Ziel-Leistungslimit nur für batterieversorgte Inverter. Alle anderen Inverter arbeiten mit dem im DPL konfiguriertem Wert.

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

