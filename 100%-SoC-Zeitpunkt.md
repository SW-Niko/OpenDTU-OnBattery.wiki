
***
### Problem
Einige Batterien liefern nativ keine Zeitinformation, wann zuletzt 100% SoC erreicht wurden.<br>
Diese Information wird aber vom Battery Guard für den Auflade Helfer benötigt.  

***
### Lösung
Um diesen Mangel zu beheben, wurden alle Batterie Datenanbieter mit einer allgemeinen Erkennung ausgestattet. Werden 100% SoC erreicht, dann wird der Zeitpunkt festgehalten und persistent im Laufzeitdaten File gespeichert.

Nach einer Erstinbetriebnahme oder nach einem Löschen der Laufzeitdaten müssen zuerst die 100% SoC erreicht werden. Erst danach steht der Zeitpunkt zur Verfügung. 
Eine Ausnahme bildet der Victron SmartShunt, der von sich aus diesen Wert speichert.

Wenn der Zeitpunkt zur Verfügung steht, dann wird er in der Live-Ansicht (Tage seit Vollladung) angezeigt. Wenn er nicht zur Verfügung steht wird er auch nicht angezeigt.

<img width="320" height="120" alt="grafik" src="https://github.com/user-attachments/assets/549299e5-121a-4323-b954-61537a105f2b" />


***
### Konfiguration
Eine Konfiguration ist nicht erforderlich.

***
### Anmerkung
Leider sind die Bedingungen, um 100% SoC zu erreichen, von BMS zu BMS unterschiedlich. Und ich kann auch nicht garantieren, das bei 100% immer eine SoC Kalibrierung stattfindet. Aber ... beim SmartShunt und bei den Pylontech wissen wir das es funktioniert.



 