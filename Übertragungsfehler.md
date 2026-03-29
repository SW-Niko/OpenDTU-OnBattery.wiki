### In Arbeit


***
### Ursachen für Übertragungsfehler

Die VE.Direct Schnittstelle zu den Victron Ladereglern und zum Smart Shunt kann durch verschiedene Ursachen gestört werden. 

* Zu lange Verbindungsleitung zwischen dem Gerät und dem ESP32.
* Verbindungsleitung ungenügend geschirmt.
* Störquellen in der Nähe der Verbindungsleitung.
* Keine galvanische Trennung (parallele Massen)

Über die VE.Direct Schnittstelle erhalten wir, im Abstand von einer Sekunde, Daten von den Geräten. Es spielt also keine Rolle wenn einige Übertragungen am Tag nicht funktionieren. 
Die Schnittstelle ist nun mit einer Fehlerprotokollierung erweitert worden. Damit kann die Übertragungsqualität der Schnittstelle einfach überprüft werden.

Beispiel:
Auf meinem System habe ich drei VE.Direct Verbindungen (2xSolarregler, 1xSmartShunt).
* Leitungslänge ca. 1m.
* Keine Schirmung aber verdrillte Adern.
* Galvanische Trennung über Isolator-IC ADuM 1201.

Foto

Im Durchschnitt habe ich 2-3 Übertragungsfehler am Tag.


***
### Informationen


***
### Logging