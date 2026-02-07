
***
### Funktionsweise
Für die Berechnung der Leerlaufspannung wird der Innenwiderstand der Batterie benötigt. Dieser Innenwiderstand ist sehr dynamisch und wird deshalb automatisch und kontinuierlich im normalen Betrieb aus Laständerungen berechnet. Allerdings dauert das nach dem Systemstart eine Zeit und ist auch nicht auf jedem System möglich. Für diese Fälle kann ein Startwert konfiguriert werden.

Falls der Innenwiderstand der Batterie nicht bekannt ist, dann einfach den Startwert auf 0 Ohm lassen und nach einigen Stunden / Tagen überprüfen, ob eine Berechnung möglich war. Diesen Wert kann man dann als Startwert eintragen.

Der "DC-Pulse Widerstand" wird im laufenden Betrieb automatisch aus den Daten vom Batterie Datenanbieter berechnet.
Damit das möglich ist müssen folgende Bedingungen erfüllt sein:

* Über die Messeinheit (z.B. Smart Shunt oder BMS) muss der gesamte Batteriestrom fließen.
* Die Messeinheit muss folgende 4 Bedingungen erfüllen: Spannungsauflösung ≤ 20mV, Stromauflösung ≤ 200mA, Messperiode ≤ 4s und Zeitversatz Strom- zu Spannungsmessung ≤ 1s.
* Der Strom in oder aus der Batterie muss sich um mindestens 4A ändern.
* Erst wenn mindestens 5 Berechnungen gemacht wurden, wird der Wert als gültig angesehen. Es wird ein gleitender Mittelwert gebildet.

Sind die Bedingungen nicht erfüllt, dann ist eine Berechnung nicht möglich.


***
### Konfiguration


***
### Information
Informationen bekommt man über Info -> Battery Guard

