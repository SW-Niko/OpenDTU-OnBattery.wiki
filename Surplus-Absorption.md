
***
### Funktionsweise

Solar-Surplus Stage-II wird nur aktiv, wenn der Solarladeregler sich im Absorption/Float-Mode befindet. Hier ist die Batterie bereits/nahezu vollgeladen. Für die Batterie muss keine Leistung reserviert werden. Anders als bei Stage-I geht man in Stage-II kein Risiko ein und kann problemlos die gesamte verfügbare Solar-Leistung für Surplus nutzen.


Hier wird der Inverter nach folgenden Regeln gesteuert:
* Wenn die Solar-Leistung höher als das Surplus-Leistungslimit ist, dann wird die Inverter-Leistung auf das Leistungslimit begrenzt.
* Wenn die Solar-Leistung kleiner als das Surplus-Leistungslimit ist, dann wird die Inverter-Leistung auf die Solar-Leistung begrenzt.
* Wenn die Verbrauchs-Leistung höher als die aktuelle Surplus-Leistung ist, dann wird die Inverter-Leistung auf die Verbrauchs-Leistung geregelt. Die fehlende Leistung wird aus der Batterie bezogen.

<br>

**Beispiel:**<br>
In der Grafik kann man alle oben aufgeführten Regeln erkennen.

<img width="600" height="230" alt="grafik" src="https://github.com/user-attachments/assets/6553ed6c-61c9-4e8c-aa7f-356354072dee" />


<br>

***
### Hinweise: 
* Die Solar-Leistung ist immer etwas höher als die Surplus-Leistung um die Verluste zu decken.
* Die Surplus-Leistung folgt der Solar-Leistung mit einer spürbaren Verzögerungszeit. Das hat zu einen damit zu tun, das der Solarladeregler im Absorption/Float-Mode der Solar-Leistung und der Energieentnahme durch die Inverter nur langsam folgt. Und zu anderen weil die Solar-Leistung über einen langsamen Filter läuft damit nicht jede Wolke oder jede Wolkenlücke die Regelung stört.
* Beim Wechsel von Absorption-Mode in den Float-Mode wird vom Solarladeregler keine Energie geliefert bis die Spannung der Batterie bis zur Float-Spannung abgesunken ist. In dieser Zeit (wenige Minuten) steht auch keine Solar-Surplus Leistung zur Verfügung.
* Anders als bei Stufe-I ist hier keine Feinabstimmung nötig und auch nicht möglich.
* Per Default wird das Surplus Leistungslimit auf die Summe aller batteriebetriebenen Inverter festgelegt. Ein individueller Wert kann aber konfiguriert werden.
* Wenn Solar-Surplus aktiviert ist wird Full Solar-Passthrough automatisch deaktiviert.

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
| **Aktiviere Solar-Surplus:** | Aktiviert/Deaktiviert Solar-Surplus. |
| **Solar-Surplus Leistungslimit:** | Legt die maximale Leistung für Surplus fest. Bei einem Wert von 0W wird automatisch die Gesamtleistung aller batteriebetriebenen Inverter verwendet. |
| **Solar-Surplus Start-Schwellenwert.** | Legt den Start-Schwellenwert fest. Es können wahlweise SoC- oder Spannungswerte verwendet werden. |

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
| **Zustand:** | Stage-II ist gerade aktiv oder nicht aktiv. |
| **Qualität der Regelung:** | Gibt Auskunft wie gut die Stufenregelung auf dem System funktioniert. |
| **Zuletzt aktiv:** | Zeitbereich wann Stage-II zu letzten mal aktiv war. |

<br>


***
### Logging

Um weitere Informationen zu erhalten kann man den DPL Logging Level auf Debug stellen. Man bekommt dann einmal in der Minute einen Report.
<br>

[18:13:32.021] D (721220) dynamicPowerLimiter: [Surplus]<br> 