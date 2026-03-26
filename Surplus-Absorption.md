
***
### Funktionsweise

Solar-Surplus Stage-II wird nur aktiv, wenn der Solar-Charger sich im Absorption/Float-Mode befindet. Hier ist die Batterie bereits/nahezu vollgeladen. Für die Batterie muss keine Leistung reserviert werden. Anders als bei Stage-I geht man in Stage-II kein Risiko ein und kann problemlos die gesamte verfügbare Solar-Leistung für Surplus nutzen.


Die Inverter AC-Leistung wird nach folgenden Regeln gebildet:
* Wenn die Solar-Leistung höher als das Solar-Surplus Leistungslimit ist, dann wird die Inverter-Leistung auf das Leistungslimit begrenzt.
* Wenn die Solar-Leistung kleiner als das Solar-Surplus Leistungslimit ist, dann wird die Inverter-Leistung auf die Solar-Leistung begrenzt.
* Wenn die Verbrauchs-Leistung höher als die Surplus-Leistung ist, dann wird die fehlende Leistung aus der Batterie bezogen.

<br>

**Beispiel:**<br>
Die Solar-Leistung = 1000W. Das Solar-Surplus Leistungslimit = 800W. Der Inverter wird auf 800W geregelt.
Der Verbrauch wird durch Solar-Surplus gedeckt. Intervall-Lasten verursachen keine Regelverluste. 

<img width="600" height="230" alt="grafik" src="https://github.com/user-attachments/assets/05d3defb-7048-42c9-9cfe-d5053735c21c" />

<br>

***
### Hinweise: 
* Die Solar-Leistung ist immer etwas höher als die Surplus-Leistung um die Verluste zu decken.
* Die Regelgeschwindigkeit in Stage-II ist langsam. Das hat damit zu tun das die Solarladeregler im Absorption- Float-Mode die maximal verfügbare Solarleistung nicht automatisch zur Verfügung stellen und wir nur langsam und schrittweise uns dieser Grenze nähern können.
* Beim Wechsel von Absorption-Mode in den Float-Mode wird vom Solar-Charger keine Energie geliefert bis die Spannung der Batterie bis zu Float-Spannung abgesunken ist. In dieser Zeit ruht Solar-Surplus auch.
* Anders als bei Stufe-I ist in der Stufe-II keine Feinabstimmung nötig.
* Per Default wird das Solar-Surplus Leistungslimit auf die Summe aller batteriebetriebenen Inverter festgelegt. Kleinere Werte können konfiguriert werden.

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


| Element | Beschreibung |
| --      | --           |
| **Aktiviere Solar-Surplus:** | Aktiviert/Deaktiviert Solar-Surplus |
| **Solar-Surplus Leistungslimit:** | Legt die maximale Leistung für Surplus fest. Bei einem Wert von 0W wird automatisch die Gesamtleistung aller batteriebetriebenen Inverter verwendet |
| **Solar-Surplus Start-Schwellenwert.** | Legt den Start-Schwellenwert fest. Es können wahlweise SoC- oder Spannungswerte verwendet werden |

<br>

***
### Information
Informationen bekommt man über Info -> Solar-Surplus

<img width="600" height="155" alt="grafik" src="https://github.com/user-attachments/assets/8613b12b-c30b-46ef-85f8-714880729060" />

<br>
<br>

| Element | Beschreibung |
| --      | --           |
| **Status:** | Zeigt an ob Stage-II aktiviert oder nicht aktiviert ist. |
| **Zustand:** | Stage-II ist Aktiv oder nicht Aktiv. |
| **Qualität der Regelung:** | Gibt Auskunft wie gut die Stufenregelung auf dem System funktioniert. |
| **Zuletzt aktiv:** | Zeitbereich wann Stage-II zu letzten mal aktiv war |

<br>


***
### Logging

Um weitere Informationen zu erhalten kann man den DPL Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>

[18:13:32.021] D (721220) battery: [Guard]<br> 