
***
### Beschreibung
Einige Batterien liefern nativ keine Zeitinformation, wann zuletzt 100% SoC erreicht wurden. Um diesen Mangel zu beheben, wurden alle Batterie Datenanbieter mit einer allgemeinen Erkennung ausgestattet. Werden 100% SoC erreicht, dann wird der Zeitpunkt festgehalten und persistent im [[Runtime File|Runtime File]] gespeichert.

Eine Ausnahme bildet der Victron SmartShunt, der selbständig diesen Wert speichert. Darum stehen hier die Information sofort zur Verfügung, während bei den anderen Batterien zuerst einmal die 100% SoC erreicht werden müssen.

Der 100% SoC Zeitpunkt wird im "Battery Guard" für die Steuerung des "Auflade Helfers" benötigt. 

Wenn der Zeitpunkt zur Verfügung steht wird er in der Live-Ansicht (Tage seit Volladung) angezeigt.

<img width="320" height="120" alt="grafik" src="https://github.com/user-attachments/assets/549299e5-121a-4323-b954-61537a105f2b" />


***
### Konfiguration
Eine Konfiguration ist nicht nötig.




 