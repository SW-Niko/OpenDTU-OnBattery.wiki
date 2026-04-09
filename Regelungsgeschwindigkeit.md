In Arbeit ....


***
### Stable-Time
Die Stable-Time verhindert ein unnötiges hochfrequentes Durchlaufen der DPL-Regelschleife. Aber … es gibt einen Fall bei dem die „Stable time“ eher stört und das ist bei einer plötzlichen Leistungsänderung wie z.B. bei Intervall-Lasten.

Die Idee ist: Die Stable-Time zu überspringen, wenn eine ausreichende Leistungsänderung über das Powermeter festgestellt wird.
Damit verkürzt sich die Reaktionszeit zwischen Leistungsänderung und neuem Inverter Limit um ca. 1 Sekunde.

**Protokoll**

Zum Testen gibt es eine kleine Information die alle 30 Sekunden angezeigt wird.

dynamicPowerLimiter: [Controller] Stable-Time: save time total: 232s, less export energy: 0.678Wh, less import energy: 1.037Wh<br>
dynamicPowerLimiter: [Controller] Stable-Time: max power of all active inverters: 300W, min power of one active inverter: 22W<br>



***
### Intervall-Time (Powermeter)



***
### Settle-Time