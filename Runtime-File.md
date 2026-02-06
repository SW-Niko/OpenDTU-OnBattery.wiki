
***
### Beschreibung
Im Laufzeitdaten File werden Daten die zur Laufzeit des Programms entstehen persistent in einem JSON-File gespeichert.
Bei einem Neustart werden die Daten automatisch wieder geladen.

Eine automatische Speicherung der Daten erfolgt bei folgenden Ereignissen:
1. Wenn über die WebUI eine neue Version eingespielt wird
2. Wenn über die WebUI ein Reset ausgelöst wird
3. Immer um Mitternacht 00:00
 



***
### Liste der Daten, die aktuell gespeichert werden.
**Batterie:** Zeitpunkt wann zum letzten mal 100% SoC erreicht wurden.<br>
**DPL:** Zustand der Batterie wenn sie zwischen Stop-Schwelle und Start-Schwelle ist<br>
**Battery Guard:** Der berechnete DC-Puls Widerstand der Batterie<br>