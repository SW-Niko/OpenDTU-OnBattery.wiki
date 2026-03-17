
***
### In Arbeit...


***
### Funktionsweise

Stage-I wird beim Erreichen eines konfigurierbaren Schwellenwertes (SoC oder Spannung) gestartet und spätestens beim Erreichen vom Absorption-Mode gestoppt. In Stage-I wird ein Teil der Sonnen-Energie, die normalerweise für das Laden der Batterie bestimmt ist, für Surplus abgezweigt. Der andere Teil wird für die „Batterie Reserve Leistung“ reserviert.

Für die Berechnung, der „Batterie Reserve Leistung“ wird der aktuelle SoC, die aktuelle Uhrzeit und die verbleibende Zeit bis zum Sonnenuntergang verwendet. Das Vollladen der Batterie dauert damit länger und der Absorption Mode wird erst später erreicht. Trotzdem wird versucht die Batterie vor Sonnenuntergang auf 100% SoC zu laden.
Die Berechnung der „Batterie Reserve Leistung“ ist mehr eine Art Prognose in die Zukunft und diese Prognose wird nicht immer zutreffen. Wenn sich die Wetterlage dramatisch ändert oder wenn der Verbrauch sich erheblich erhöht, dann wird höchstwahrscheinlich die Prognose der „Batterie Reserve Leistung“ falsch sein.
Bei Verwendung von Stage-I geht man anders als in Stage-II ein Risiko ein, dass die Batterie nicht vollgeladen wird. Wer das nicht will, muss den Start-SoC auf 100% stellen.

n Stage-I gibt es 2 unterschiedliche Modi:
* Normal-Mode
* Slope-Mode

Per Default ist der Slope-Mode bis zu einem SoC von 95% aktiv danach wird in den Normal-Mode gewechselt.

<img width="900" height="200" alt="grafik" src="https://github.com/user-attachments/assets/8bfc4f29-62b9-45ce-8f74-5dbca88716e3" />
