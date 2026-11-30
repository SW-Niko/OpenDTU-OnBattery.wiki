
***
### Funktionsweise
Der „Auflade Helfer“ bietet folgenden Funktionen:
* Kalibrieren des SoC, indem der Batterie geholfen wird, in definierbaren Zeitabständen, 100% SoC zu erreichen.
* Verhindert das die Batterie bei reduzierter Sonnenenergie (Winter), die meiste Zeit in der Nähe der Stop-Schwelle festhängt.

Es handelt sich dabei strenggenommen um eine Art indirekter Unterstützung, weil die Batterie nicht aktiv z.B. über einen AC-Charger geladen wird. Sondern eher passiv, weil die verfügbare Sonnenenergie verstärkt in die Batterie geleitet wird. Bei entsprechender Konfigurierung kann man z.B erreichen, das der „Auflade Helfer“ im Sommer gar nicht eingreift und im Winter alle 4 Wochen die Batterie auf 100% SoC auflädt.
<br>
<br>
Um dies zu erreichen, arbeitet der „Auflade Helfer“ mit vier verschiedenen Bereichen, die zeitlich hintereinander durchlaufen werden. In zwei Bereichen werden täglich um 12:00 Uhr neue Werte für den Batterie Start/Stop-Schwellen und für die maximale Inverter Leistung berechnet.

**Bereich 1 / Idle**<br>
Der "Auflade Helfer" ist nicht aktiv. Der DPL verwendet seine eigenen unter DPL konfigurierten Werte.<br>
<br>
**Bereich 2 / Erhöhe-Schwellwerte**<br>
Der "Auflade Helfer" erhöht täglich schrittweise die Batterie Start/Stop-Schwellwerte (Prozent oder Spannung), sodass die Batterie täglich immer höher aufgeladen wird. Die Schrittweite wird linear aus (Ziel_Wert - DPL_Wert) / Dauer berechnet.<br>
<br>
**Bereich 3 / Reduziere-Leistungslimit**<br>
Der "Auflade Helfer" verringert täglich schrittweise die maximale Inverter Leistung, sodass ein größerer Anteil der Sonnenenergie in die Batterie fließt. Die Schrittweite wird linear aus (Ziel_Wert - DPL_Wert) / Dauer berechnet. Die Ziel_Werte vom vorherigen Bereich bleiben erhalten.<br>
<br>
**Bereich 4 / Halte die Werte**<br>
Der "Auflade Helfer" behält die Ziel_Werte von den vorherigen Bereichen.<br>

Wenn zu irgendeinem Zeitpunkt, die Batterie wieder 100% SoC erreicht, startet der Zyklus wieder vom vorne. Als Start-Werte werden die im DPL konfigurierten Werte verwendet, als Ziel-Werte werden die im "Auflade Helfer" konfigurierten Werte verwendet.<br>
Einzelne Bereiche können deaktiviert werden indem die Zeitdauer des Bereichs auf 0 Tage gesetzt wird.<br>

<br>
Beispiel:
Eine grafische Darstellung des Verlaufs so wie sie im Abschnitt Konfiguration definiert wurde:<br>
<br>
<img width="600" height="310" alt="grafik" src="https://github.com/user-attachments/assets/c67032fe-f756-429f-95fa-c22856eb5538" />
<br>

***
### Konfiguration
Konfiguriert wird der „Auflade Helfer“ über Einstellungen -> Battery Guard -> Abschnitt: Auflade Helfer.<br>
<br>
<img width="600" height="550" alt="grafik" src="https://github.com/user-attachments/assets/b9df7d0f-ef7e-4e34-a075-88f6faff212a" />

<br>


**Aktiviere Auflade Helfer:** Aktivieren/Deaktivieren des „Auflade Helfers“.<br>
**Deaktiviere Überschüssige Solarenergie:** Funktionen wie Full Solar-Passthrough werden automatisch deaktiviert, wenn die Idle Zeitdauer überschritten wird. Dadurch landet mehr Sonnenenergie in der Batterie und sie wird schneller wieder aufgeladen.<br>
**Bereich 1: Idle:** Definiert wie viele Tage der „Auflade Helfer“ im Idle Zustand bleibt. In dieser Zeitdauer ist der "Auflade Helfer" passiv. Der DPL arbeitet ganz normal mit seinen Werten. Mit 0 kann man Idle Zeitdauer überspringen.<br>
**Bereich 2: Erhöhe-Schwellwerte** Definiert wie viele Tage der „Auflade Helfer“ im Erhöhe-Schwellwerte Zustand bleibt. In dieser Stufe werden die Start/Stop-Schwellenwerte täglich angehoben. Am letzten Tag werden die Ziel Werte erreicht. Mit 0 kann man die Stufe überspringen.<br>
**Verwende Spannungs-Schwellwerte:** Umschalten der Schwellwerte von SoC auf Spannung. Die DPL Start/Stop-Schwellenwerte und die „Recharge Helper“ Ziel-Start/Stop-Schwellenwerte müssen identische physikalische Größen verwenden. Entweder alle in SoC oder alle in Spannung.<br>
**Ziel Start-Schwellwert:** Der Zielwert auf den der Start-Schwellwert kontinuierlich angehoben wird. Er muss größer als der DPL Start-Schwellenwert und größer als der Ziel Stop-Schwellenwert sein.<br>
**Ziel Stop-Schwellwert:** Der Zielwert auf den der Stop-Schwellwert kontinuierlich angehoben wird. Er muss größer als der DPL Stop-Schwellenwert sein.<br>
**Bereich 3: Reduziere-Leistungslimit:** Definiert wie viele Tage der „Auflade Helfer“ im Reduziere-Leistungslimit Zustand bleibt. In dieser Stufe bleiben die Werte von der vorherigen Stufe bestehen und es wird zusätzlich das obere Leistungslimit täglich verringert. Am letzten Tag erreichen wir den Ziel Wert. Mit 0 kann man die Stufe überspringen.<br>
**Ziel maximales Leistungslimit:** Der Zielwert auf den das maximale Leitungslimit in der Reduziere-Leistungslimit Zeitdauer abgesenkt wird. Er muss kleiner als das DPL Leistungslimit sein.<br>
<br>
**Bereich 4: Halte die Werte:** Die Zielwerte werden gehalten bis die Batterie 100% SoC erreicht.<br>

***
### Hinweise

* Der „Auflade Helfer“ überprüft den logischen Zusammenhang der Schwellenwerte und des Leistungslimits. Bei einem Konfigurationsfehler geht der Zustand das "Auflade Helfers" auf Error.
* Der „Auflade Helfer“ benötigt den [100% SoC Zeitpunkt](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/100%25-SoC-Zeitpunkt).
* Das Ziel-Leistungslimit gilt für alle Batterie-Inverter oder für alle Smart-Buffer-Inverter.
* Das Ziel-Leistungslimit gilt nicht für Solar-Inverter.
* Wenn der „Auflade Helfer“ auf SoC Werte konfiguriert wird, dann kann der "Low-Voltage Limiter" nicht verwendet werden.
* Über MQTT könnte man eine ähnliche Steuerung realisieren. Aber ... der „Auflade Helfer“ hat einige Vorteile. Die Werte im DPL werden nicht überschrieben, die Konfiguration wird nicht laufend angepasst und Solar-Inverter werden nicht begrenzt.


Ein Konfigurationsfehler liegt vor wenn **eine** der folgenden Bedingungen nicht erfüllt ist:<br>
* "DPL" und "Auflade Helfer" müssen bei den Batterie Start/Stop-Schwellen mit den gleichen physikalischen Größen (SoC oder Spannung) arbeiten. 
* Wenn im "DPL" "Nur Spannungs-Schwellwerte nutzen" aktiviert ist dann muss im "Auflade Helfer" ebenfalls "Verwende Spannungs-Schwellwerte" aktiviert sein.
* Keiner der vier Schwellen-Werte darf 0 sein.
* Im "DPL" muss die Batterie Start-Schwelle > Stop-Schwelle sein.
* Im „Auflade Helfer“ muss die Ziel Start-Schwelle > Ziel Stop-Schwelle sein. 
* Die „Auflade Helfer“ Ziel-Start-Schwelle > "DPL" Start-Schwelle.
* Die „Auflade Helfer“ Ziel-Stop-Schwelle > "DPL" Stop-Schwelle.
* Die „Auflade Helfer“ Ziel-Leistung < "DPL" Maximale Gesamtausgangsleistung.
* Die „Auflade Helfer“ Ziel-Leistung < "DPL" Summe vom "Maximalen Leistungslimit" von allen Batterie-Betriebenen-Invertern sein.

***
### Informationen
Informationen bekommt man über Info -> Battery Guard
<br>
<img width="500" height="200" alt="grafik" src="https://github.com/user-attachments/assets/050ae4db-7e66-4e9e-97aa-367ff0649fb7" />
<br>

**Status:** „Auflade Helfer“ aktiviert oder nicht aktiviert.<br>
**Zustand:** Off = Nicht aktiviert, Error = Konfigurationsfehler, Startup = „Auflade Helfer“ ist in wenigen Sekunden aktiv, Idle = Idle Zustand, Increase-Thresholds Duration = Erhöhe-Schwellwerte Zeitdauer, Decrease-Power Duration = Reduziere-Leistungslimit Zeitdauer, Keep Limits = Alle Ziel-Werte werden gehalten.<br>
**Tage seit der SoC Kalibrierung:** Wie viele Tage sind seit der letzten Kalibrierung vergangen.<br>
**Momentaner Start-Schwellenwert:** Zeigt den aktuellen Schwellenwert an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>
**Momentaner Start-Schwellenwert:** Zeigt den aktuellen Schwellenwert an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>
**Momentanes Leistungs-Limit:** Zeigt das aktuelle Leistungslimit an. „---“ zeigt an das der DPL mit seinen normalen Wert arbeitet.<br>


***
### Logging
Um weitere Informationen zu erhalten kann man den Batterie Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>

[18:13:32.021] D (721220) battery: [Guard]<br> 
[18:13:32.021] D (721220) battery: [Guard] ------------- Battery Guard Report (every minute) -------------<br>
...<br>
...<br>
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
[18:13:32.380] D (721223) battery: [Guard] Power Limit: 0W [150W-50W]<br>
[18:13:32.380] D (721223) battery: [Guard] ---------------------------------------------------------------<br>
[18:13:32.380] D (721223) battery: [Guard] <br>

