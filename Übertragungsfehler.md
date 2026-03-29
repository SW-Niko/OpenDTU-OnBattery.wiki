***
### Ursachen für Übertragungsfehler auf der VE.Direct Schnittstelle

Die VE.Direct Schnittstelle zu den Victron Ladereglern und zum Smart Shunt kann durch verschiedene Ursachen gestört werden. 

* Zu lange Verbindungsleitung zwischen dem Gerät und dem ESP32.
* Verbindungsleitung ungenügend geschirmt.
* Störquellen in der Nähe der Verbindungsleitung.
* Keine galvanische Trennung (parallele Massen)

Über die VE.Direct Schnittstelle erhalten wir, im Abstand von einer Sekunde, Daten von den Geräten. Es spielt also keine Rolle wenn einige Übertragungen am Tag nicht funktionieren. 
Die Schnittstelle ist nun mit einer Fehlerprotokollierung erweitert worden. Damit kann die Übertragungsqualität der Schnittstelle einfach überprüft werden.

<br>

**Beispiel:**<br>
Auf meinem System habe ich drei VE.Direct Verbindungen (2xSolarregler, 1xSmartShunt). Im Durchschnitt komme bei meiner Verdrahtung auf 2-3 Übertragungsfehler am Tag.
* Leitungslänge ca. 1m.
* Die Leitung ist nicht geschirmt aber hat verdrillte Adern.
* Galvanische Trennung über Isolator-IC ADuM 1201.

<br>

<img width="300" height="80" alt="Kabel" src="https://github.com/user-attachments/assets/ba10fdd8-fbde-4715-a24e-faae3be1edb8" />

<br>


***

### Konfiguration

Eine Konfiguration ist nicht erforderlich.

***
### Informationen

Die durchschnittlichen Übertragungsfehler pro Tag werden in der Live-Ansicht bei den Geräten mit VE.Direct Schnittstelle angezeigt.

<img width="300" height="350" alt="grafik" src="https://github.com/user-attachments/assets/0f21c13c-cf57-4299-9eef-ca333063abd7" />

<br>
<br>
 
**Hinweis:**<br> 
Ein zurücksetzen des Fehlerzählers ist nur über einen Neustart oder über die Konfiguration möglich. (deaktivieren/aktivieren des Gerätes)

 
***
### Protokollierung

Über die Protokollierung werden noch zusätzliche Informationen ausgegeben. Dazu muss die Protokollierung von "VE.Direct" auf "Info" oder höher eingestellt werden.

**Beispiel:**<br>
23:13:09.079 > [VE.Direct MPPT 10/9] Average transmission errors per day: 0.0<br>
23:13:09.079 > [VE.Direct MPPT 10/9] Total Sum: 0, Frame Timeout: 0, Text Checksum: 0<br>
23:13:09.133 > [VE.Direct MPPT 10/9] Hex Checksum: 0, Hex Buffer: 0, Nested Hex: 0<br>
23:13:09.133 > [VE.Direct MPPT 10/9] Debug Buffer: 0, Unknown Data: 0, Invalid Char: 0<br>