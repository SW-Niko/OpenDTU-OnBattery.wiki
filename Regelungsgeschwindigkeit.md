***
### Problem

Die DPL-Regelschleife läuft schon ziemlich schnell, aber an einigen Stellen gibt es noch Luft nach oben.

<img width="450" height="750" alt="grafik" src="https://github.com/user-attachments/assets/d9b56f09-8cd2-4e31-8d67-c0484801e211" />


***
### Stable-Time
Die Stable-Time verhindert ein unnötiges hochfrequentes Durchlaufen der DPL-Regelschleife, wenn kein Verstärker Limit verändert wurde. Aber … es gibt einen Fall bei dem die „Stable time“ eher stört und das ist bei einer plötzlichen Leistungsänderung.

Die Idee ist, die Stable-Time zu überspringen, wenn eine ausreichende Leistungsänderung festgestellt wird.
Damit verkürzt sich die Reaktionszeit zwischen einer Leistungsänderung und einem neuem Inverter Limit um 0-1 Sekunden.
* Bei einem Anstieg des Verbrauchs wird die Inverter-Leistung schneller erhöht und man reduziert die importierte Energie aus dem öffentlichen Netz.
* Bei einem Abfall des Verbrauchs wird die Inverter-Leistung schneller verringert und man reduziert die exportierte Energie in das öffentlichen Netz. 

<br>

Eine Konfiguration ist nicht notwendig. Testweise habe ich zusätzlich eine Messung der eingesparten Zeit und der Energie eingebaut. Die Informationen werden alle 30 Sekunden im Logging angezeigt. Dazu muss die DPL Protokollierung auf Info oder höher gestellt werden.

_dynamicPowerLimiter: [Controller] Stable-Time: save time total: 232s, less export energy: 0.678Wh, less import energy: 1.037Wh<br>_
_dynamicPowerLimiter: [Controller] Stable-Time: power range: 22W - 300W, minimum power change: 16W"<br>_

Auf meinem System wird eine Leistungsänderung aus ausreichend bewertet, wenn die Änderung mindestens 16W beträgt und wenn die Änderung innerhalb 22W-300W bleibt, beginnt oder endet. Zum Beispiel: Ein Sprung von 50W auf 2000W beginnt im Regelbereich und ist damit ausreichend. Ein Sprung von 500W auf 2000W ist nicht im Regelbereich und deshalb auch nicht ausreichend. 

***
In Arbeit...
### Powermeter-Intervall-Time

Die Intervall-Time legt fest wie schnell Daten ausgelesen werden. Generell gilt "Je schneller desto besser", aber zu schnell kann auch zu Problemen führen.

Ich habe an meinem Shelly 3PM (Http+Json) einige Untersuchungen durchgeführt.

Soweit ich das beurteilen kann misst das 3PM über ein Zeitfenster von 1 Sekunde die Energie und berechnet daraus die Leistung. Man erhält also einen Leistungswert der über 1 Sekunde gemittelt wurde. Dieser Wert wird gespeichert und kann ausgelesen werden bis nach 1 Sekunde der nächste Wert gemessen wurde. Es macht also keinen Sinn, die Messwerte mehrmals in einer Sekunde zu lesen, weil man immer den gleichen Wert erhalten würde.

 


***
In Arbeit...
### Settling-Time
***
