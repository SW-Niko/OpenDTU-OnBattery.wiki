In Arbeit ....

***
### Problem

Die DPL-Regelschleife läuft schon ziemlich schnell, aber an einigen Stellen gibt es noch Luft nach oben.
Allerdings ist das auch eine gefährliche Stellschraube, wenn zu schnell geregelt wird, dann wird die Regelschleife instabil und es kommt zum Schwingen.

<img width="450" height="750" alt="grafik" src="https://github.com/user-attachments/assets/d9b56f09-8cd2-4e31-8d67-c0484801e211" />


***
### Stable-Time
Die Stable-Time verhindert ein unnötiges hochfrequentes Durchlaufen der DPL-Regelschleife, wenn kein Verstärker Limit verändert wurde. Aber … es gibt einen Fall bei dem die „Stable time“ eher stört und das ist bei einer plötzlichen Leistungsänderung.

Die Idee ist, die Stable-Time zu überspringen, wenn eine ausreichende Leistungsänderung festgestellt wird.
Damit verkürzt sich die Reaktionszeit zwischen einer Leistungsänderung und einem neuem Inverter Limit um 0-1 Sekunden.
* Bei einem Anstieg des Verbrauchs wird die Inverter-Leistung schneller erhöht und man reduziert importierte Energie aus dem öffentlichen Netz.
* Bei einem Abfall des Verbrauchs wird die Inverter-Leistung schneller verringert und man reduziert exportierte Energie in das öffentlichen Netz. 

<br>

Zum Testen gibt es eine kleine Information, die alle 30 Sekunden angezeigt wird. Dazu muss die DPL Protokollierung auf Info oder höher gestellt werden.

dynamicPowerLimiter: [Controller] Stable-Time: save time total: 232s, less export energy: 0.678Wh, less import energy: 1.037Wh<br>
dynamicPowerLimiter: [Controller] Stable-Time: max power of all active inverters: 300W, min power of one active inverter: 22W<br>



***
### Powermeter-Intervall-Time



***
### Settling-Time
***
