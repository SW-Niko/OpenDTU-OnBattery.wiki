Im Runtime File werden Daten die zur Laufzeit des Programms entstehen persistent in einem JSON-File gespeichert.
Bei einem Neustart werden die Daten automatisch geladen.

Eine automatische Speicherung der Daten erfolgt bei folgenden Ereignissen:
1. Wenn über die WebUI eine neue Version eingespielt wird
2. Wenn über die WebUI ein Reset ausgelöst wird
3. Immer um Mitternacht
 



Liste der aktuell gespeicherten Daten.
* Batterie: Zeitpunkt wann zum letzten mal 100% SoC erreicht wurden.
* DPL: Zustand der Batterie wenn sie zwischen Stop-Schwelle und Start-Schwelle ist
* Battery Guard: Der berechnete Innenwiderstand der Batterie