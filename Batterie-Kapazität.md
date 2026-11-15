
***
### Beschreibung

Die Nennkapazität und die Nennspannung sind wichtige Batterieparameter. Wenn sie bekannt sind können interessante Werte berechnet werden.<br>

Aktuell werden die beiden Parameter für folgende Funktionen benötigt:
* Der Battery-Guard verwendet die Nennspannung für die DC-Pulse Widerstands Berechnung. Als Fallback, wenn kein SoC-Wert zur Verfügung steht.
* Solar-Surplus benötigt in Stage-I die Nennkapazität für die Berechnung der Energie, die noch fehlt um die Batterie auf 100% SoC zu laden.


Noch in Entwicklung ist ein "Energie Optimierer, der die beiden Werte ebenfalls benötigt:
* Wie lange dauert es noch bis die Batterie vollgeladen ist. 
* Wie viel Energie ist in der Batterie gespeichert.
* Reicht die in der Batterie gespeicherte Energie bis zum Sonnenaufgang.

***
### Konfiguration
Die Konfiguration der Nennkapazität und der Nennspannung findet man unter Einstellungen --> Batterie.
<br>

<img width="600" height="125" alt="grafik" src="https://github.com/user-attachments/assets/9c0f30f2-c89a-4068-b9fe-1b9970b79c65" />

<br>
<br>

**Hinweis:**<br>
Wenn die Daten vom BMS bereitgestellt werden und das Auslesen vom Batterie Datenanbieter unterstützt wird, dann ist eine manuelle Konfiguration nicht notwendig. (Aktuell: Pytes, JK-BMS und JBD-BMS)
Die entsprechenden Eingabefelder werden dann automatisch ausgeblendet.


***
### Information

Wenn gültige Werte vorhanden sind, werden sie im Live-View bei den Batteriedaten angezeigt.

<img width="310" height="300" alt="grafik" src="https://github.com/user-attachments/assets/0829013e-6b73-4263-801d-2b507ec011d7" />

