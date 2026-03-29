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

<br>

**Beispiel:**<br>
Auf meinem System habe ich drei VE.Direct Verbindungen (2xSolarregler, 1xSmartShunt). Im Durchschnitt komme ich auf 2-3 Übertragungsfehler am Tag.
* Leitungslänge ca. 1m.
* Keine Schirmung aber verdrillte Adern.
* Galvanische Trennung über Isolator-IC ADuM 1201.

<br>

<img width="300" height="80" alt="Kabel" src="https://github.com/user-attachments/assets/ba10fdd8-fbde-4715-a24e-faae3be1edb8" />

<br>


***

### Konfiguration

Eine Konfiguration ist nicht erforderlich.

***
### Informationen

Informationen werden im LiveView bei den Geräten mit VE.Direct angezeigt.
 

***
### Logging