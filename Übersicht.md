***
### Problem
Bei den Schwellwerten kann muss man sich entscheiden ob man SoC oder Spannung verwendet. Allerdings haben beide Optionen Nachteile.

**SoC - Problem**<br>
Der von den BMS berechnete SoC-Wert driftet mit der Zeit vom realen Wert weg. Mit der Zeit wird der Unterschied immer größer und das verursacht Fehler bei allen Vergleichen mit irgendwelchen SoC-Schwellwerten.<br>

s
***
### Merkmale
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
 
***

### Test-Status
Bis jetzt wurde der "Battery Guard" mit folgenden Komponenten und Konfigurationen getestet.


|Tester|Batterie| Inverter Batterie | Inverter Solar | Inverter Smart |Auflade Helfer| SoC |Spannung|Kompensation|Limiter|DC-Puls Widerstand berechnet|
|------|--------|-------------------| ---------------|----------------|   :------:   |:---:|:------:|:----------:|:-----:|:----------------:|
|SW-Nico|SmartShunt|HM-300|-|-|X|X|X|X|X|14 mOhm|
|Manos1966|Pylontech|?|-|-|X|X|-|-|-|?|
<br>
Falls jemand neue Testergebnisse hat, dann bitte eintragen oder mich informieren. -- Danke --