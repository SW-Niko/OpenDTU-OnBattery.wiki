
***
### In Arbeit...


***
### Funktionsweise

Solar-Surplus Stage-I (Bulk) wird beim Erreichen eines konfigurierbaren Schwellenwertes (SoC oder Spannung) gestartet und spätestens beim Erreichen vom Absorption-Mode gestoppt. In Stage-I wird ein Teil der Solar-Energie, die normalerweise für das Laden der Batterie bestimmt ist, für Surplus abgezweigt. Der andere Teil wird für eine „Batterie Reserve Leistung“ reserviert.

Für die Berechnung, der „Batterie Reserve Leistung“ wird der aktuelle SoC, die aktuelle Uhrzeit und die verbleibende Zeit bis zum Sonnenuntergang verwendet. Das Vollladen der Batterie dauert damit länger und der Absorption Mode wird erst später erreicht. Trotzdem wird versucht die Batterie vor Sonnenuntergang auf 100% SoC zu laden.
Die Berechnung der „Batterie Reserve Leistung“ ist mehr eine Art Prognose in die Zukunft und diese Prognose wird nicht immer zutreffen. Wenn sich die Wetterlage dramatisch ändert oder wenn der Verbrauch sich erheblich erhöht, dann wird höchstwahrscheinlich die Prognose der „Batterie Reserve Leistung“ falsch sein.
Bei Verwendung von Stage-I geht man anders als in Stage-II ein Risiko ein, dass die Batterie nicht vollgeladen wird. Wer das nicht will, muss den Start-SoC auf 100% stellen.
Für Stage-I gibt es verschiedene Optionen und Feinabstimmungen. Ich würde empfehlen erst mal alles auf Default zu lassen und erst nach und nach an der Feinabstimmung zu drehen. 

**Normal-Mode:**

<img width="600" height="230" alt="grafik" src="https://github.com/user-attachments/assets/05a0c23c-1b0f-4b68-995c-9fe3e5c24f37" />

<img width="600" height="230" alt="grafik" src="https://github.com/user-attachments/assets/5433bc4d-3f9f-4065-a59d-b3007e9a497f" />


**Slope-Mode:**

<img width="1000" height="230" alt="grafik" src="https://github.com/user-attachments/assets/5996f2a8-721d-4d02-8774-c4a7207691f5" />


***
### Konfiguration
Konfiguriert wird "Solar-Surplus" über Einstellungen -> Dynamic Power Limiter

<img width="600" height="355" alt="grafik" src="https://github.com/user-attachments/assets/0dacc3fb-1468-4e9a-ae9f-90eba7c8136f" />

<br>
<br>

**Aktiviere Solar-Surplus:** Aktiviert Solar-Surplus<br>
**Solar-Surplus Leistungslimit:** Legt die maximale Leistung für Surplus fest. Bei einem Wert von 0W wird automatisch die Gesamtleistung aller batteriebetriebenen Inverter verwendet.<br>
**Solar-Surplus Feinabstimmung:** Ermöglicht den Zugang zu weiteren Konfigurationsdaten.<br>
**Solar-Surplus Sicherheits Zeit:** Für die Berechnung, der für die Batterie zu reservierenden Leistung, wird die Zeit bis zum Sonnenuntergang verwendet. Die „Sicherheits Zeit' wird zusätzlich von der verbleibenden Zeit abgezogen. Richtwert = 60min.<br>
**Solar-Surplus Sicherheits Faktor:** Die für die Batterie reservierte Leistung wird zusätzlich um einen Sicherheitsfaktor erhöht. Richtwert = 30%.<br>
**Surplus Slope:** Aktiviert den Slope-Mode.<br>
**Slope Netzbezug:** Netzbezug für den Slope Mode. Richtwert = -30W<br>
**Slope Fall-Geschwindigkeit:** Geschwindigkeit mit der die Slope Leistung einem fallenden Verbrauch folgt. Richtwert = - Surplusl Leistungslimit / 100.<br>
**Solar-Surplus Start-Schwellenwert:** Legt den Start-Schwellenwert fest. Es können wahlweise SoC oder Spannungswerte verwendet werden.

***
### Infos