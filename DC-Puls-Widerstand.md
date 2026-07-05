
***
### Funktionsweise
Der "DC-Pulse Widerstand" ist der Innenwiderstand einer Batterie bei einer sprunghaften Leistungsänderung. Dieser Widerstand wird für die Berechnung der Leerlaufspannung, der "Batteriestrom-Kompensation" und für den "Stop-Spannungs Limiter" benötigt. Er ist sehr dynamisch und wird deshalb automatisch und kontinuierlich im normalen Betrieb aus Laständerungen berechnet. Allerdings nimmt die Berechnung einige Zeit in Anspruch und ist auch nicht für jede Batterie möglich. Für diese Fälle kann als Ersatz ein Startwert konfiguriert werden.

Falls der Innenwiderstand der Batterie nicht bekannt ist, dann einfach den Startwert auf 0 mOhm lassen und nach einigen Stunden / Tagen überprüfen, ob eine Berechnung möglich war.

Damit eine automatische Berechnung möglich ist müssen folgende Bedingungen von der Batterie erfüllt werden:

* Über die Messeinheit (z.B. Smart Shunt oder BMS) muss der gesamte Batteriestrom fließen.
* Die Messeinheit muss folgende vier Grenzwerte erfüllen: Spannungsauflösung ≤ 20mV, Stromauflösung ≤ 200mA, Messperiode ≤ 4s und Zeitversatz Strom- zu Spannungsmessung ≤ 1s.
* Der Strom in oder aus der Batterie muss sich ausreichend ändern. 
* Erst wenn mindestens 5 Widerstandsberechnungen gemacht wurden, wird der Wert als gültig angesehen.
* Die SoC-Werte der Batterie müssen zwischen 15% - 90% liegen.
* Wenn keine SoC-Werte verfügbar sind müssen die Spannungs-Werte zwischen dem Stop-Threshold und der Nennspannung liegen. 

Ist eine der Bedingungen nicht erfüllt, dann ist eine automatische Berechnung nicht möglich. Ist eine Berechnung möglich, dann wird der Wert auch im Laufzeitdaten File gespeichert und steht nach einem Systemstart sofort zur Verfügung.

Vorneweg muss ich nochmal deutlich darauf hinweisen, dass der Innenwiderstand einer LiFePo4 Batterie etwas komplex ist. Neben Faktoren wie Temperatur, Ladezustand, Lastwechsel, Chemie usw. gibt es eine sehr starke Zeitabhängigkeit. Es ist völlig normal das der DC-Puls Widerstand sich verändert.
An meiner Batterie sehe ich das am Besten am Ladezustand. Bei kleinen SoC Werten bekomme ich ~15mOhm angezeigt und bei hohen SoC Werten ~12mOhm.

***
### Konfiguration
Konfiguriert wird der "DC-Pulse Widerstand" über Einstellungen -> Battery Guard 
<br>
<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/d5508308-fc58-41bc-ac65-ef7c350e3a11" />
<br>
<br>
**DC-Pulse Widerstand:** Der DC-Pulse Widerstand der Batterie. Nicht zwingend erforderlich, da er auch automatisch berechnet wird.
<br>


***
### Achtung
* Wenn ein konfigurierter Widerstand und ein berechneter Widerstand vorhanden sind, dann wird der berechnete Widerstand für die Berechnung der Leerlaufspannung und für den "Stop-Spannungs Limiter" verwendet.

***
### Information
Informationen über die Widerstandsberechnung bekommt man über Info -> Battery Guard.<br>
<br>
<img width="600" height="350" alt="grafik" src="https://github.com/user-attachments/assets/114552e7-cc7f-41fa-a2ee-6bee3eb19e00" />

