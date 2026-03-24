
***
### In Arbeit...


***
### Funktionsweise

Solar-Surplus Stage-II wird nur aktiv, wenn der Solar-Charger sich im Absorption/Float-Mode befindet. Die Batterie ist bereits vollgeladen oder nahezu vollgeladen. Für die Batterie muss keine Leistung reserviert werden. Anders als bei Stage-I geht man in Stage-II kein Risiko ein und kann problemlos die gesamte verfügbare Solar-Leistung für Surplus nutzen.

<img width="600" height="230" alt="grafik" src="https://github.com/user-attachments/assets/05d3defb-7048-42c9-9cfe-d5053735c21c" />

<br>
<br>

Die Inverter AC-Leistung wird nach folgenden Regeln gebildet:
* Wenn die Solar-Leistung höher ist als die maximale Surplus-Leistung, dann wird die Inverter-Leistung auf die Surplus-Leistung begrenzt.
* Wenn die Solar-Leistung kleiner ist als die maximale Surplus-Leistung, dann wird die Inverter-Leistung auf die Solar-Leistung begrenzt.
* Wenn die Verbrauchs-Leistung höher ist als die Surplus-Leistung, dann wird die fehlende Leistung aus der Batterie bezogen damit der Verbrauch gedeckt werden kann.


***
### Hinweise: 
* Die Solar-Leistung ist immer etwas höher als die Surplus-Leistung um die Verluste zu decken.
* Die Regelgeschwindigkeit in Stage-II ist sehr langsam. Das hat damit zu tun das die Solarladeregler im Absorption- Float-Mode die maximal verfügbare Solarleistung nicht automatisch zur Verfügung stellen und wir nur langsam und schrittweise uns dieser Grenze nähern können.

Per Default wird die maximale Surplus-Leistung auf die Summe aller batteriebetriebenen Inverter festgelegt. Wer lieber einen kleineren Wert möchte kann das über die Feineinstellung konfigurieren.

***
### Konfiguration
Konfiguriert wird "Solar-Surplus" über Einstellungen -> Dynamic Power Limiter

<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/66e4d378-47c6-4b49-8588-9f40ff9968ef" />
<br>
<br>
<img width="600" height="155" alt="grafik" src="https://github.com/user-attachments/assets/d7f9909f-a637-4590-95f2-122eefa6f5ee" />

<br>
<br>
<br>


**Aktiviere Solar-Surplus:** Aktiviert Solar-Surplus<br>
**Solar-Surplus Leistungslimit:** Legt die maximale Leistung für Surplus fest. Bei einem Wert von 0W wird automatisch die Gesamtleistung aller batteriebetriebenen Inverter verwendet.<br>
**Solar-Surplus Start-Schwellenwert.** Legt den Start-Schwellenwert fest. Es können wahlweise SoC oder Spannungswerte verwendet werden.


***
### Hinweise
* Stage-2 wird erst gestartet wenn der Solar-Charger in den Absorption-Mode geht.
* Die Regelung ist langsam. Es dauert 1-2 Minuten bis die volle Leistung erreicht wird.
* Beim Wechsel von Absorption-Mode in Float-Mode wird vom Charger keine Energie geliefert bis die Spannung der Batterie bis zu Float-Spannung abgesunken ist. In dieser Zeit ruht Solar-Surplus auch.
* Wenn der Bedarf höher ist als die Surplus-Leistung dann wird der Inverter auf den Bedarf gestellt.
* Anders als bei Stufe-I ist in der Stufe-II keine Feinabstimmung nötig oder möglich. 
 



***
### Information
Informationen bekommt man über Info -> Solar-Surplus

<img width="600" height="155" alt="grafik" src="https://github.com/user-attachments/assets/8613b12b-c30b-46ef-85f8-714880729060" />

<br>
<br>

**Status:** Aktiviert oder Nicht aktiviert.<br>
**Zustand:** Aktiv oder Nicht aktiv.<br>
**Qualität der Regelung:** Gibt Auskunft wie gut die Stufenregelung auf dem System funktioniert.<br>
**Zuletzt aktiv:** Zeigt den Zeitbereich als Stage-II zu letzten mal aktiv war.<br>


