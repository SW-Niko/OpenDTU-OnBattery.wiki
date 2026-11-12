
***
### Problem
Einige Batterie-Datenanbieter liefern keine Zeitinformation, wann die Batterie zuletzt vollständig geladen war.<br>
Diese Information wird aber vom 'Battery Guard' für den [Auflade Helfer](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Auflade-Helfer) benötigt.

***
### Funktion
Um diesen Mangel zu beheben, wurden alle Batterie-Datenanbieter mit einer allgemeinen Erkennung ausgestattet. Werden 100% SoC erreicht, dann wird der Zeitpunkt festgehalten und persistent im Laufzeitdaten File gespeichert.

Bei einer Erstinbetriebnahme oder nach dem Löschen der Laufzeitdaten ist dieser Zeitpunkt nicht bekannt. Als Fallback wird dann die aktuelle Zeit verwendet.
Der 'Victron SmartShunt' und 'Zendure' sind von diesem Fallback nicht betroffen, weil sie von sich aus diese Information liefern.

Nach einem Startup kann es abhängig vom Datenanbieter einige Sekunden dauern bis die Zeitinformation verfügbar ist.
Erst dann wird sie in der Live-Ansicht (Tage seit Vollladung) angezeigt und steht dem [Auflade Helfer](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/Auflade-Helfer) und weiteren Abnehmern zur Verfügung.

***
### Konfiguration
Eine Konfiguration ist nicht erforderlich.

***
### Web-UI
Wenn der Wert verfügbar ist wird er im Life-View bei der Batterie angezeigt.

<img width="300" height="130" alt="grafik" src="https://github.com/user-attachments/assets/3d179a59-7c6a-43da-adfd-be7933f8b969" />

***
### Weitere Informationen
Der Zeitpunkt wird persistent gespeichert und steht nach einem Neustart wieder zur Verfügung. Auch bei einem deaktivieren des Batterie-Datenanbieters bleibt der Wert erhalten, damit er beim erneutem aktivieren, nicht automatisch der Fallback verwendet wird.

Leider sind die Bedingungen, um eine Vollladung zu erreichen und den SoC Wert auf 100% zu kalibrieren, von BMS zu BMS unterschiedlich. 
Ich kann nicht garantieren das diese allgemeine Lösung bei allen Datenanbietern funktionieren wird.



 