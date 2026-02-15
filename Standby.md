***
### Problem
Ein kurzzeitiges Unterschreiten der unteren Leistungsgrenze des Inverters führt dazu das der Inverter in den Standby versetzt wird. Der Inverter wird zwar wieder aus dem Standby geholt, aber das dauert ein paar Sekunden. Das kurzzeitige Unterscheiten kann z.B. durch folgende Ereignisse ausgelöst werden:
* Integrationszeit des Powermeters zu kurz.
* Inverter liefert falsche oder ungenaue AC Power Werte
* Abschaltung von Verbrauchern mit hoher Leistung
* Zwei oder mehr Inverter in Kombination mit dynamischen Lasten
* Die Messwerterfassung von Inverter und Powermeter sind nicht synchron.

***
### Beschreibung
Mit "Standby erlauben" wird das Verhalten des Inverters festgelegt, wenn der Energiebedarf unter die untere Leistungsgrenze des Inverters fällt.
Ist Standby erlaubt, dann wird der Inverter in den Standby versetzt. Ist Standby **nicht** erlaubt, dann wird der Inverter auf die untere Leistungsgrenze gesetzt.<br>
<br>
Diese Option gibt es schon länger für Solar-Betriebene-Inverter und für Smart-Battery-Betriebene-Inverter und **jetzt auch für Batterie-Betriebene-Inverter.**

***
### Konfiguration
Diese Option findet man im DPL und sie muss individuell für jeden Inverter konfiguriert werden.

<img width="320" height="160" alt="grafik" src="https://github.com/user-attachments/assets/ecff5ccd-1f7a-4078-9a70-1d3d257c5e9a" /> 
<br> <br>

**Standby aktiviert:** Der Inverter wird in den Standby versetzt. Das ist das Standard Verhalten.<br>
**Standby deaktiviert:** Der Inverter wird **nicht** in den Standby versetzt.