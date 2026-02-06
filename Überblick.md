
***
Der **Battery Guard** überwacht und unterstützt die Batterie von batteriebetriebenen Invertern mit folgenden Funktionen.

### Batteriestrom-Kompensation: [[Link|Batteriestrom Kompensation]]
Kompensation von Entlade- und Ladeströmen über die Berechnung der Leerlaufspannung der Batterie.  

### Stop-Spannungs Limiter: [[Link|Stop Spannungs Limiter]]
Sinkt die Batteriespannung in die Nähe des Stop-Schwellwertes ab greift der Limiter ein und begrenzt die Inverter Leistung

### Auflade Helfer: [[Link|Auflade Helfer]]
Der Auflade Helfer unterstützt beim Kalibrieren des SoC, indem die Batterie in definierbaren Zeitabständen auf 100% SoC aufgeladen wird.

### DC-Puls Widerstand: [[Link|DC Pulse Widerstand]]
Automatische Ermittelung des DC-Pulse-Innenwiderstands der Batterie.  
 

***

### Test-Status
Bis jetzt wurde der **Battery Guard** mit folgenden Komponenten und Konfigurationen getestet.


|Tester|Batterie| Inverter Batterie | Inverter Solar | Inverter Smart |Auflade Helfer| SoC |Spannung|Kompensation|Limiter|Resistor berechnet|
|------|--------|-------------------| ---------------|----------------|   :------:   |:---:|:------:|:----------:|:-----:|:----------------:|
|SW-Nico|SmartShunt|HM-300|-|-|X|X|X|X|X|14 mOhm|
|Manos1966|Pylontech|?|-|-|X|X|-|-|-|?|