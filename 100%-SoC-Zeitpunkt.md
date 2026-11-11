
***
### Problem
Einige Batterie-Datenanbieter liefern keine Zeitinformation, die Auskunft darüber gibt, wann die Batterie das letzte mal voll aufgeladen war.<br>
Diese Information wird aber vom 'Battery Guard' für den [Auflade Helfer](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Auflade-Helfer) benötigt.

***
### Funktion
Um diesen Mangel zu beheben, wurden alle Batterie-Datenanbieter mit einer allgemeinen Erkennung ausgestattet. Werden 100% SoC erreicht, dann wird der Zeitpunkt festgehalten und persistent im Laufzeitdaten File gespeichert.

Bei einer Erstinbetriebnahme oder nach dem Löschen der Laufzeitdaten ist dieser Zeitpunkt nicht bekannt. Als Fallback wird dann die aktuelle Zeit verwendet.
Der 'Victron SmartShunt' und 'Zendure' sind von diesem Fallback nicht betroffen, weil sie von sich aus diese Information liefern.

Nach einem Startup kann es abhängig vom Datenanbieter einige Sekunden dauern bis die Zeitinformation verfügbar ist.
Erst dann wird sie in der Live-Ansicht (Tage seit Vollladung) angezeigt und steht dem 'Auflade Helfer' und weiteren Abnehmern zur Verfügung.

***
### Konfiguration
Eine Konfiguration ist nicht erforderlich.

***
### Web-UI
Wenn der Wert verfügbar ist wird er im Life-View bei der Batterie angezeigt.

<img width="320" height="120" alt="grafik" src="https://github.com/user-attachments/assets/549299e5-121a-4323-b954-61537a105f2b" />

***
### Informationen
Leider sind die Bedingungen, um eine Vollladung zu erreichen und den SoC Wert auf 100% zu kalibrieren, von BMS zu BMS unterschiedlich. 
Ich kann nicht garantieren das diese allgemeine Lösung bei allen Datenanbietern funktionieren wird.



 