***
### Status: Am 06.11.26 im Upstream-Project in den Development-Branch eingepflegt. 👍
***
### Beschreibung
Im Laufzeitdaten File (runtime.json) werden unterschiedliche Daten, die zur Laufzeit des Programms entstehen, persistent gespeichert.
Bei einem Neustart werden die Daten automatisch wieder geladen. Zum Beispiel wird hier das Datum der letzten Aufladung der Batterie auf 100% SoC gespeichert. 

Eine automatische Speicherung der Daten erfolgt nur bei folgenden Ereignissen:
1. Wenn über die WebUI eine neue Firmware Version eingespielt wird.
2. Wenn über die WebUI ein Neustart ausgelöst wird.
3. Wenn der DPL einen Neustart auslöst. (Timeout Counter)
4. Immer kurz nach Mitternacht um 00:05 Uhr.

Weil sich einige Daten auch im Sekundentakt ändern, wurde auf eine automatische Speicherung verzichtet. Das würde nur den Flash-Speicher unnötig belasten. Das hat aber auch den Nachteil, das bei allen anderen Arten von Neustarts, die Daten nicht neu gespeichert wurden und man mit dem Zustand startet der zuletzt gespeichert wurde.
Wer sein System über USB oder über die serielle Schnittstelle updatet oder wegen Wartungsarbeiten die Spannungsversorgung ausschalten muss, kann eine Speicherung auch über einen Neustart über die WebUI erzwingen. 

**Achtung:** Nach einer Speicherung ist für 1 Minute keine weitere Speicherung möglich.

<br>
<br>

Den Zeitpunkt der letzten Speicherung und die Anzahl der Speicherungen findet man unter Info->System.
<br>

<img width="500" height="80" alt="grafik" src="https://github.com/user-attachments/assets/fb6c0a9c-339f-439a-ba59-c580f06cb8cb" />

<br>
<br>
<br> 

Ein Download der Datei ist unter  Einstellungen->Konfigurationsverwaltung möglich.
<br>

<img width="500" height="150" alt="grafik" src="https://github.com/user-attachments/assets/87d727ed-1387-4c55-ad16-684200af807e" />
<br>

***
### Liste der Daten, die aktuell gespeichert werden.

Gilt für Software aus meinem Repo:<br>
**Batterie:** Der Zeitpunkt, wann zum letzten mal 100% SoC erreicht wurden.<br>
**DPL, Batterie-Status:** Entladen möglich oder nicht.<br>
**Battery Guard:** Der berechnete DC-Puls Widerstand der Batterie und die Fallback Zeit des "Auflade Helfers".<br>
**Energy Logger:** Die Statistik der letzten zwei Tage.<br>
**Inverter ATF:** Die ATF Daten.<br>

Gilt für Software vom Upstream-Project:<br>
**DPL, Batterie-Status:** Entladen möglich oder nicht.<br>