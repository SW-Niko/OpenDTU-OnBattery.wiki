***
### Status: Im Upstream-Project ist die Funktion ebenfalls verfügbar (Seit Release 2026.05.18). 👍 

***
### Problem
Ein kurzzeitiges Unterschreiten der unteren Leistungsgrenze des Inverters führt dazu, das der Inverter in den Standby versetzt wird. Sehr häufig erscheint dann auch die Meldung **"124 Switched off by remote control"** im Eventlog. Der Inverter wird zwar wieder aus dem Standby geholt, aber das dauert ein paar Sekunden. Wenn das öfter auftritt dann verringert sich dadurch auch die Effektivität der Anlage.<br> 
<br>
Das kurzzeitige Unterschreiten kann z.B. durch folgende Ereignisse ausgelöst werden:
* Integrationszeit des Powermeters zu kurz.
* Inverter liefert falsche oder ungenaue AC Power Werte (24V Systeme).
* Anschalten oder Abschalten von Verbrauchern mit hoher Leistung.
* Zwei oder mehr Inverter in Kombination mit dynamischen Lasten.
* Die Messwerterfassung von Inverter und Powermeter sind nicht synchron.
* Die minimale Inverter-Leistung liegt unterhalb des minimalen Verbrauchs. 

**Achtung:**<br> 
Nicht verwechseln mit dem absichtlichen Standby, weil die Batterie unter den Stop-Schwellenwert gefallen ist. Dieser Standby wird nicht beeinflusst. Mit anderen Worten es gibt:

* Standby wegen Batterie unter dem Stop-Schwellenwert.
* Standby wegen Unterschreitung des minimalen Leistungslimits.

***
### Lösung
Mit "Standby erlauben" wird das Verhalten des Inverters festgelegt, wenn der Bedarf unter die untere Leistungsgrenze des Inverters fällt.<br>
Ist Standby erlaubt, dann wird der Inverter in den Standby versetzt.<br>
Ist Standby **nicht** erlaubt, dann wird der Inverter auf die untere Leistungsgrenze gesetzt.<br>
<br>
Diese Option gibt es schon länger für Solar-Inverter und für Smart-Battery-Inverter und **jetzt auch für Battery-Inverter.**

Wenn der minimale Verbrauch oft und für längere Zeit unterhalb der minimalen Inverterleistung liegt, dann ist das deaktivieren der Option eher nachteilig, weil dann in diesen Zeitabschnitten Energie in das öffentliche Netz exportiert wird.

***
### Konfiguration
Die Standby Option findet man im DPL und sie muss individuell für jeden Inverter konfiguriert werden.

<img width="320" height="160" alt="grafik" src="https://github.com/user-attachments/assets/ecff5ccd-1f7a-4078-9a70-1d3d257c5e9a" /> 

<br> 
<br>
<br>

| Element | Beschreibung |
| --      | --           |
| **Standby aktiviert:** | Der Inverter wird in den Standby versetzt, wenn der Bedarf unter die untere Leistungsgrenze fällt. Das ist das Standard Verhalten.|
| **Standby deaktiviert:** | Der Inverter wird auf das minimale Leistungslimit gesetzt, wenn der Bedarf unter die untere Leistungsgrenze fällt.|