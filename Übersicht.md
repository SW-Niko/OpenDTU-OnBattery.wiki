***
### Merkmale
Der **Battery Guard** überwacht und unterstützt die Batterie. Folgende Funktionen werden angeboten:

[[Batteriestrom-Kompensation:|Batteriestrom Kompensation]]
Kompensation von Entlade- und Ladeströmen, über eine kontinuierliche Berechnung der Leerlaufspannung der Batterie.
Ein zu frühes Ausschalten des Inverters bei Annäherung an die Stop-Schwelle und ein zu frühes Einschalten bei Annäherung an die Start-Schwelle wird verhindert.   

[[Stop-Spannungs Limiter:|Stop Spannungs Limiter]]
Limiter für die Stop-Schwelle. Kommt die Batteriespannung in die Nähe der Stop-Schwellwerte, dann greift der Limiter ein und begrenzt die Inverter Leistung. Der Inverter wird erst abgeschaltet wenn das minimale Leistungslimit erreicht wurde und die Stop-Schwelle unterschritten wird. 

[[Auflade Helfer:|Auflade Helfer]]
Der Auflade Helfer unterstützt die Batterie beim Kalibrieren des SoC. Die Batterie wird in definierbaren Zeitabständen auf 100% SoC aufgeladen wird. Eine übermäßige Abweichung des SoC wird verhindert. 

[[DC-Puls Widerstand:|DC Puls Widerstand]]
Kontinuierliche automatische Ermittelung des DC-Pulse-Innenwiderstands der Batterie. Dieser Wert wird für die Batteriestrom-Kompensation und für den Stop-Spannungs Limiter benötigt.   
 
***

### Test-Status
Bis jetzt wurde der **Battery Guard** mit folgenden Komponenten und Konfigurationen getestet.


|Tester|Batterie| Inverter Batterie | Inverter Solar | Inverter Smart |Auflade Helfer| SoC |Spannung|Kompensation|Limiter|DC-Puls Widerstand berechnet|
|------|--------|-------------------| ---------------|----------------|   :------:   |:---:|:------:|:----------:|:-----:|:----------------:|
|SW-Nico|SmartShunt|HM-300|-|-|X|X|X|X|X|14 mOhm|
|Manos1966|Pylontech|?|-|-|X|X|-|-|-|?|