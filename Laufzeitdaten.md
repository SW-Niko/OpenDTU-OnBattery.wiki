***
### Status: Am 18.05.26 im Upstream-Project in den Development-Branch eingepflegt. 👍 
***
### Beschreibung
Im Laufzeitdaten File werden Daten, die zur Laufzeit des Programms entstehen, persistent in einem JSON-File gespeichert.
Bei einem Neustart werden die Daten automatisch wieder geladen. Zum Beispiel wird hier das Datum der letzten Aufladung der Batterie auf 100% SoC gespeichert. 

Eine automatische Speicherung der Daten erfolgt nur bei folgenden Ereignissen:
1. Wenn über die WebUI eine neue Version eingespielt wird.
2. Wenn über die WebUI ein Neustart ausgelöst wird.
3. Immer kurz nach Mitternacht um 00:05 Uhr.
4. Nach einer Speicherung ist für 10 Minuten keine weitere Speicherung möglich.

Den Zeitpunkt der letzten Speicherung und die Anzahl der Speicherungen findet man unter Info->System.
<br>
<br>

<img width="500" height="80" alt="grafik" src="https://github.com/user-attachments/assets/fb6c0a9c-339f-439a-ba59-c580f06cb8cb" />
<br> 



***
### Liste der Daten, die aktuell gespeichert werden.
**Batterie:** Der Zeitpunkt, wann zum letzten mal 100% SoC erreicht wurden.<br>
**DPL, Batterie-Status:** Entladen möglich oder nicht.<br>
**Battery Guard:** Der berechnete DC-Puls Widerstand der Batterie und die Fallback Zeit des "Auflade Helfers".<br>