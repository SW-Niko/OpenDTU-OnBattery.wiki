In Arbeit....

***
### Performance Optimierungen der DPL-Regelschleife

Die Regelgeschwindigkeit der DPL-Regelschleife kann optimiert werden. Vor allem bei mehreren Invertern ist noch viel Spielraum.
Das sind im Einzelnen:

* Synchronisierung der Inverter Daten (Stats)
* Reduzierung der Default-Wartezeiten von Inverter Befehlen (Dazu gibt es schon einen PR im Upstream Projekt)
* Individuelle Einschwingzeiten oder Wartezeiten für die Geräte (Inverter, Powermeter, Batterie)
* Sequentielle Wartezeiten in der DPL-Regelschleife bündeln und Ablauf optimieren


***
### Synchronisierung der Inverter Daten

Aktuell gibt ein konstantes Interval, in dem verschiedene Daten von den Invertern abgefragt werden. Dazu gehört auch die AC-Ausgangsleistung, die für die DPL-Regelschleife sehr wichtig ist. Dieses konstante Interval wird nur durch vom DPL verursachte Limit-Befehle unterbrochen.
Mit anderen Worten, die Limit-Befehle sind nicht synchron zum normalen Interval. Ja nach dem wie sie zeitlich mit dem Interval zusammenkommen dauert es manchmal länger bis die neue AC-Ausgangsleitung zur Verfügung steht.

<Bild einfügen>

 

 