***
### Ursachen für Übertragungsfehler auf der VE.Direct Schnittstelle

Auf der VE.Direct Schnittstelle werden die Daten zusammen mit einer Checksumme übertragen. Dadurch ist es möglich Übertragungsfehler zu erkennen. Einige Übertragungsfehler sind kein Problem aber wenn zu viele auftreten kann es zu Problemen führen.

Übertragungsfehler können durch folgende Ursachen produziert werden:

* Zu lange Verbindungsleitung zwischen dem Gerät und dem ESP32.
* Verbindungsleitung ungenügend geschirmt.
* Störquellen in der Nähe der Verbindungsleitung.
* Keine galvanische Trennung (parallele Massen)

Die Schnittstelle ist nun mit einer Fehlerprotokollierung erweitert worden, damit die Übertragungsqualität der Schnittstelle überprüft werden kann.

<br>

**Beispiel:**<br>
Auf meinem System habe ich drei VE.Direct Verbindungen (2xSolarregler, 1xSmartShunt). Im Durchschnitt komme bei den Verbindungen auf 2-3 Übertragungsfehler am Tag. Das ist ein guter Wert und zeigt das hier prinzipiell kein Hardwareproblem existiert.

Ausführung der Verbindungen:
* Leitungslänge ca. 1m.
* Die Leitung ist nicht geschirmt aber hat verdrillte Adern.
* Galvanische Trennung über Isolator-IC ADuM 1201.
* Leitungen nicht zusammen mit Leitungen verlegt die ein hohes Störpotential aufweisen.

<br>

<img width="300" height="80" alt="Kabel" src="https://github.com/user-attachments/assets/ba10fdd8-fbde-4715-a24e-faae3be1edb8" />

<br>


***

### Konfiguration

Eine Konfiguration ist nicht erforderlich.

***
### Informationen

Die durchschnittlichen Übertragungsfehler pro Tag werden in der Live-Ansicht bei den Geräten mit VE.Direct Schnittstelle angezeigt.

<img width="300" height="350" alt="grafik" src="https://github.com/user-attachments/assets/fca32290-627f-4a84-9e8f-8994ef7b4c72" />

<br>
<br>
 
**Hinweis:**<br> 
Ein Zurücksetzen des Fehlerzählers auf 0 ist nur über einen Software Neustart oder über das erneute Aktivieren der Schnittstelle möglich. Dazu muss man die Schnittstelle deaktivieren/speichern und nach ein paar Sekunden wieder aktivieren/speichern.

 
***
### Protokollierung

Über die Protokollierung werden noch genauere Informationen ausgegeben. Dazu muss die Protokollierung von "VE.Direct" auf "Info" oder höher eingestellt werden.

**Beispiel:**<br>
veDirect: [MPPT 10/9] Average transmission errors per day: 3.0 1/d<br>
veDirect: [MPPT 10/9] Total Sum: 3, Frame Timeout: 0, Text Checksum: 1<br>
veDirect: [MPPT 10/9] Hex Checksum: 0, Hex Buffer: 0, Nested Hex: 0<br>
veDirect: [MPPT 10/9] Debug Buffer: 0, Unknown Data: 0, Invalid Char: 2<br>