***
### Kern-Problem
Bei den Schwellwerten muss man sich entscheiden, ob man SoC oder Spannung verwendet. Allerdings haben beide Optionen unterschiedliche spezifische Nachteile.

**SoC - Problem**<br>
Der vom BMS berechnete SoC-Wert driftet vom realen Wert weg. Mit der Zeit wird der Unterschied immer größer und das verursacht Fehler bei allen Vergleichen mit irgendwelchen SoC-Schwellwerten. Im schlimmsten Fall wird der Inverter beim unterschreiten der Stop-Schwelle nicht abgeschaltet, was zur Folge hat, das die Notabschaltung des BMS eingreift und die Batterie abschaltet.<br>
Das Driften kann begrenzt werden, wenn der SoC in regelmäßigen Abständen kalibriert wird. Und das funktioniert über eine Vollladung der Batterie auf 100% SoC. <br>
<br>
**Spannung - Problem**<br>
Die Ausgangsspannung der Batterie wird stark vom Innenwiderstand und von der Entnahmeleistung oder Ladeleistung beeinflusst. Und das verursacht Fehler bei allen Vergleichen mit irgendwelchen Spannungs-Schwellwerten. Bei der Stop-Schwelle wird meistens zu früh ausgeschaltet und man lässt einen Teil der Energie ungenutzt in der Batterie und bei der Start-Schwelle wird zu früh eingeschaltet. Man ist also gezwungen, den Abstand zwischen den Schwellwerten unnötig groß zu machen, um mehrfache kurzzeitige Zustandswechsel zu vermeiden.<br>
Auch das kann verhindert werden, wenn für die Vergleiche die Leerlaufspannung der Batterie verwendet wird. Und die Leerlaufspannung kann man berechnen.<br>
<br>
Jetzt kommt der "Battery Guard" ins Spiel, weil er für beide Probleme individuelle Lösungen anbietet.<br>
<br>

***
### Funktionen
Der "Battery Guard" überwacht und unterstützt die Batterie mit mehreren optional aktivierbaren Funktionen:

[[Batteriestrom-Kompensation:|Batteriestrom Kompensation]]<br>
Kompensation von Entlade- und Ladeströmen, über eine kontinuierliche Berechnung der Batterie-Leerlaufspannung.<br>
Ein zu frühes Ausschalten des Inverters bei Annäherung an die Stop-Schwelle und ein zu frühes Einschalten bei Annäherung an die Start-Schwelle wird verhindert.   

[[Stop-Spannungs Limiter:|Stop Spannungs Limiter]]<br>
Limiter für die Stop-Schwelle. Kommt die Batteriespannung in die Nähe des Stop-Schwellwertes, dann greift der Limiter ein und begrenzt die Inverter Leistung soweit das die Stop-Schwelle nicht mehr unterschritten wird. Der Inverter wird erst abgeschaltet wenn das minimale Leistungslimit erreicht wurde und die Stop-Schwelle unterschritten wird. 

[[Auflade Helfer:|Auflade Helfer]]<br>
Der Auflade Helfer unterstützt die Batterie beim Kalibrieren des SoC. Die Batterie wird in definierbaren Zeitabständen auf 100% SoC aufgeladen. Eine übermäßige Abweichung des SoC wird verhindert. 

[[DC-Puls Widerstand:|DC Puls Widerstand]]<br>
Kontinuierliche automatische Ermittelung des DC-Pulse Widerstands der Batterie. Dieser Wert wird für die Batteriestrom-Kompensation und für den Stop-Spannungs Limiter benötigt.   

<br>

**Wichtig, Bitte beachten!**<br>
Der "Batterie Guard" ist keine eigenständige Inverter-Steuerung neben dem DPL. Vielmehr liefert er für den DPL zusätzliche Informationen wie die Leerlaufspannung oder angepasste Schwellenwerte.
Ob für die Inverter-Steuerung, Spannungs-Werte oder SoC-Werte verwendet werden, ist einzig und allein von der DPL Konfiguration abhängig. 
Es gibt nur eine Ausnahme. Der "Stop-Spannungs Limiter" verwendet wie der Name schon sagt die DPL Stop-Spannungs-Schwelle für die Batterie und damit wird die DPL Stop-SoC-Schwelle für die Batterie ignoriert. Hier verliert der DPL seine Entscheidungsfreiheit ob Spannung oder SoC verwendet wird.

Um es noch mal deutlich in vier einfachen Regeln zu sagen: 
1. Wenn der "DPL" mit SoC-Schwellen arbeitet, dann muss auch der "Battery Guard" mit SoC-Schwellen arbeiten.
2. Wenn der "DPL" mit Spannungs-Schwellen arbeitet, dann muss auch der "Battery Guard" mit Spannungs-Schwellen arbeiten.
3. Wenn der "Auflade Helfer" mit SoC-Schwellen arbeitet, dann kann der "Stop-Voltage Limiter" nicht verwendet werden.
4. Wenn der "Stop-Voltage Limiter" aktiviert ist, dann wird die Stop-SoC-Schwelle nicht beachtet.

<br> 

***

### Test-Status
Bis jetzt wurde der "Battery Guard" mit folgenden Komponenten und Konfigurationen getestet.


|Tester|Batterie| Inverter Batterie | Inverter Solar | Inverter Smart |Auflade Helfer| SoC |Spannung|Kompensation|Limiter|DC-Puls Widerstand berechnet|
|------|--------|-------------------| ---------------|----------------|   :------:   |:---:|:------:|:----------:|:-----:|:----------------:|
|SW-Nico|SmartShunt|HM-300|-|-|X|-|X|X|X|12-15 mOhm|
|Snusme83|3 x Pylontech US3000C|HM-1500, TSun-M800DE, TSun-M800DE2|-|-|X|X|-|X|-|11-13 mOhm|
|Manos1966 Huawei-R4850|2 x Pylontech US5000|HM-1200|-|-|X|X|-|-|-|?|
|Manos1966 Victron|2 x Pylontech US5000|HM-1500 HM-800|Victron 250/60 150/45|-|-|-|-|-|-|?|
|Manos1966 Felicity|Felicity 15kWh|3 x HM-1200|Victron 250/85|-|-|-|-|-|-|?|

<br>
Falls jemand neue Testergebnisse hat, dann bitte eintragen oder mich informieren. -- Danke --