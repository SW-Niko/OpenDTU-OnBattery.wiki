***
### Funktionsweise
Der "Stop-Spannungs Limiter" begrenzt nahe der Batterie-Stopschwelle die maximal entnehmbare Leistung. Diese Grenze wird vorausschauend und dynamisch aus der aktuellen Batteriespannung berechnet.

* Dynamisch: Die Leistungsgrenze folgt der Batteriespannung. Je näher man der  Batterie-Stopschwelle kommt desto kleiner wird die entnehmbare Leistung.
* Vorausschauend: Es werden nur Leistungen zugelassen die nicht zu einer Unterschreitung des Batterie-Stop-Schwellenwertes führen würden.

Erst wenn die Leistung bis zum minimalen Leistungslimit reduziert wurde und der Batterie-Stop-Schwellenwert unterschritten ist wird die Energieentnahme aus der Batterie gestoppt.

Der Limiter Ansatz bietet noch weitere Vorteile:

Er arbeitet auch in die andere Richtung. Er ermöglicht ein sanftes Anfahren der Leistungsentnahme bei Spannungen nahe der Batterie-Stop-Schwelle. Zum Beispiel: morgens, wenn die Batterie sehr entladen ist und die Sonne langsam wieder Energie liefert.
Damit kann man auch die Start- und Stop-Schwellen sehr nahe zusammenlegen.

Und weil der Limiter in beide Richtungen arbeitet, ergibt sich auch noch ein sehr schöner Nebeneffekt.
Tagsüber wenn wenig Energie von der Sonne kommt wird der Inverter quasi auf die Sonnenenergie geregelt. Eine Art „Solar-Passthrough“ an der Batterie-Abschalt-Schwelle. Dabei ist es egal ob die Sonnen Energie über einen Solar-Laderegler oder über einen AC-Laderegler eingespeist wird.

***
### Konfiguration
Konfiguriert wird der „Stop-Spannungs Limiter“ über Einstellungen -> Battery Guard.
