
***
### Beschreibung
Im Laufzeitdaten File werden Daten die zur Laufzeit des Programms entstehen persistent in einem JSON-File gespeichert.
Bei einem Neustart werden die Daten automatisch wieder geladen. Das ist für einige Daten sehr wichtig. Zum Beispiel wird im Laufzeitdaten File das Datum der letzten Aufladung der Batterie auf 100% SoC gespeichert. 

Eine automatische Speicherung der Daten erfolgt bei folgenden Ereignissen:
1. Wenn über die WebUI eine neue Version eingespielt wird
2. Wenn über die WebUI ein Reset ausgelöst wird
3. Immer um Mitternacht 00:00 Uhr

Den Zeitpunkt der letzten Speicherung und die Anzahl der Speicherungen findet man unter Info->System.

<img width="500" height="80" alt="grafik" src="https://github.com/user-attachments/assets/fb6c0a9c-339f-439a-ba59-c580f06cb8cb" />
<br> 



***
### Liste der Daten, die aktuell gespeichert werden.
**Batterie:** Zeitpunkt wann zum letzten mal 100% SoC erreicht wurden.<br>
**DPL:** Status der Batterie, wenn sie zwischen Stop-Schwelle und Start-Schwelle ist. Entladen möglich oder nicht.<br>
**Battery Guard:** Der berechnete DC-Puls Widerstand der Batterie<br>