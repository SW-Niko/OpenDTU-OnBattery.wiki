
***
### Grundprinzip "Solar-Surplus"
Surplus regelt die Inverter-Leistung auf Basis einer überschüssigen Solar-Leistung. Überschüssige Solar-Leistung ist dann vorhanden, wenn folgende Bedingungen erfüllt sind:
* Die verfügbare Solar-Leistung muss höher sein als die durchschnittliche Leistung, die noch benötigt wird, um die Batterie bis zum Sonnenuntergang voll zu laden.
* Die verfügbare Surplus Leistung muss höher sein, als die Leistung, die gerade im Haushalt verbraucht wird.

<img width="600" height="260" alt="grafik" src="https://github.com/user-attachments/assets/5b7128bc-3dca-41b6-b047-e447a76bff71" />

***
### Vorteile
Im Prinzip wird mehr Leistung ins AC-Netz eingespeist als im Haushalt gerade verbraucht wird.
Jetzt stellt sich vermutlich die Frage: „Warum soll ich Energie verschenken?“
Nun, da hat jeder seine eigene Philosophie. Man sollte aber auch bedenken, dass Solar-Surplus nicht nur Energie verschenkt, sondern auch die Rentabilität der Anlage erhöht.

Vorteile:
* Verringerung von Energiebezug aus dem Netz, um Regelverluste auszugleichen. Immer dann, wenn der Verbrauch ansteigt, benötigt die Verbrauchs-Regelung etwas Zeit, um den Inverter nachzustellen. Dieser Energieanteil wird dann vom Netz bezogen.
* Optimiertes Verhalten bei stark schwankenden Lasten. Wenn die maximal mögliche Leistung eingespeist wird, dann ist es egal ob ein Verbraucher Intervall-Leistung zieht. Stichwort: Waschmaschine/Intervall-Last.
* Aktive Verwendung des Überschusses. Z.B kann man in dieser Zeit Geräte mit internem Akku laden. (Staubsauger, Akkubohrer usw.)

***
### Regelungsbereich

"Solar-Surplus" kann angewendet werden, wenn die Batterie vollgeladen ist bzw. wenn der Solar-Charger sich im Absorption/Float-Mode befindet, aber auch wenn die Batterie noch nicht vollgeladen ist und der Solar-Charger sich im Bulk-Mode befindet.

<img width="600" height="215" alt="grafik" src="https://github.com/user-attachments/assets/9633ec75-09dc-468c-a582-e1d0831f6363" />
<br>
<br>
Weil die Solar-Charger sich in den beiden Bereichen unterschiedlich verhalten gibt es intern auch zwei unterschiedliche Regelungen.
<br>
<br>

**Stage-I (Bulk-Mode)**
* Ein Teil der verfügbaren Solarenergie wird für das weitere Aufladen der Batterie reserviert, der Rest wird für Surplus verwendet.
* Die reservierte Leistung für die Batterie wird laufend angepasst.
* Man geht ein Risiko ein, das die Batterie im Laufe des Tages nicht vollgeladen wird.

**Stage-II (Absorption/Float-Mode)**
* Die Batterie ist bereits vollgeladen, es muss keine Leistung reserviert werden.
* Die gesamte verfügbare Solarenergie kann für Surplus verwendet werden.


***
### Vergleich von Solar-Surplus mit Full Solar-Passthrough

Beide Methoden nutzen zwar die überschüssige Solarleistung, aber sie haben unterschiedliche Regelungen, haben unterschiedliche Ziele und unterschiedliche Voraussetzungen. Welche Methode für die eigene Anlage die Günstigere ist kann ich nicht sagen. Vielleicht hilft eine Gegenüberstellung.

 text |  Solar-Passthrough  | Full Solar-Passthrough | Solar-Surplus
 --   | :--:             | :--:                     |  :--: 
Ziel / Absicht | Die Batterie nicht entladen aber versuchen den Bedarf zu decken | Die Batterie nicht über einen definierten SoC Wert laden | Ein vollladen der Batterie nicht verhindern. Nur die überschüssige Energie verwenden.
Einhaltung der Nulleinspeisung | Ja | Nein | Nein
Entladen der Batterie zur Deckung des Bedarfs erlaubt | Nein | Ja | Ja
Batterie auf 100% laden | Ja | Bedingt | Ja
Funktioniert im Bulk-Mode | Ja | Ja | Ja
Funktioniert im Absorption/Float-Mode | Ja | Bedingt | Ja
Eigenes Powerlimit | Nein | Nein | Ja