
***
### Beschreibung

Die Nennkapazität und die Nennspannung sind wichtige Batterieparameter. Wenn sie bekannt sind können interessante Werte daraus berechnet werden.<br>

<br>

Aktuell werden beide Werte in folgenden Funktionen verwendet:
* Der Battery-Guard verwendet die Nennspannung für die DC-Pulse Widerstands Berechnung. Als Fallback wenn kein SoC-Wert zur Verfügung steht.
* Solar-Surplus verwendet die Nennkapazität um in Stage-I die Batterie Kapazitätsberechnungen zu machen.

<br>

Noch in Entwicklung ist ein "Energie Optimierer, der die beiden Werte für folgende Berechnungen verwendet und daraus den angestrebten Netzbezug optimiert:
* Wie lange dauert es noch bis die Batterie vollgeladen ist. 
* Wie viel Energie ist in der Batterie gespeichert.
* Reicht die in der Batterie gespeicherte Energie bis zum Sonnenaufgang.

<br>

***

### Konfiguration
Die Konfiguration der Nennkapazität und der Nennspannung findet man unter Einstellungen --> Batterie.
<br>

<img width="600" height="125" alt="grafik" src="https://github.com/user-attachments/assets/9c0f30f2-c89a-4068-b9fe-1b9970b79c65" />

