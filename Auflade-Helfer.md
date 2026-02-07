
***
### Funktionsweise

Bitte PDF öffnen: 
[RechargeHelper.pdf](https://github.com/user-attachments/files/25111491/RechargeHelper.pdf)


***
### Funktionsweise
Der „Recharge Helper“ unterstützt die Batterie mit folgenden Funktionen:
* Kalibrieren des SoC, indem die Batterie in definierbaren Zeitabständen auf 100% SoC aufgeladen wird.
* Verhindert das die Batterie bei reduzierter Sonnenenergie (Winter), die meiste Zeit in der Nähe der Stop-Schwelle festhängt.

Es handelt sich dabei strenggenommen um eine Art indirekter Unterstützung, weil die Batterie nicht aktiv z.B. über einen AC-Charger geladen wird. Sondern eher passiv, weil die verfügbare Sonnenenergie verstärkt in die Batterie geleitet wird. Bei entsprechender Konfigurierung kann man z.B erreichen, das der „Recharge Helper“ im Sommer gar nicht eingreift und im Winter alle 4 Wochen die Batterie auf 100% SoC auflädt.
<br>
Das Prinzip funktioniert folgendermaßen:

* Von der Batterie benutzen wir die Zeitinformation, wann die Batterie zuletzt 100% SoC hatte.
* Vom DPL verwenden wir die beiden Start/Stop-Schwellenwerte und die Maximale Gesamtausgangsleistung als Anfangs-Werte.
* Im „Recharge Helper“ definieren wir zusätzlich noch Start/Stop-Schwellenwerte und eine Maximale Gesamtausgangsleistung als Ziel-Werte.
* Und dann werden zuerst die Schwellenwerte täglich um 12:00 Uhr prozentual vom Anfangs-Wert auf den Ziel-Wert angehoben.
* Nachdem die Ziel-Werte bei den Schwellen erreicht wurden wird die Maximale Gesamtausgangsleistung täglich um 12:00 abgesenkt.
* Nachdem auch die Maximale Gesamtausgangsleistung auf den Ziel-Wert abgesenkt wurde sind alle drei Ziel-Werte erreicht und bleiben in diesem Zustand.
* Auf diese Weise durchlaufen wir 4 unterschiedliche konfigurierbare Stufen.
* Wenn zu irgendeinem Zeitpunkt, die Batterie wieder 100% SoC erreicht, startet der Zyklus wieder vom Anfang (Idle).
<br>
<img width="1059" height="564" alt="grafik" src="https://github.com/user-attachments/assets/c67032fe-f756-429f-95fa-c22856eb5538" />
<br>

***
### Konfiguration
Konfiguriert wird der „Recharge Helper“ über Einstellungen > Battery Guard.
<img width="1186" height="750" alt="grafik" src="https://github.com/user-attachments/assets/a8c4a8aa-8add-44b9-b734-5c8b78d8c2c7" />
<br>
