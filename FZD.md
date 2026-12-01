***
### Funktionsweise

Die 'Flicker Zone Detection' erkennt automatisch den Übergangsbereich und verhindert eine Ansteuerung des Inverters in diesem Bereich.<br>
Weitere Informationen zu der 'Flicker Zone' findet man hier: [Link](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Linearit%C3%A4t#problem-2-leistungsspr%C3%BCnge-im-unterem-limit-bereich)

**Im Betrieb bringt FZD folgende Vorteile bei der DPL-Regelung:**

* Unterdrückt periodisches Schwingen, wenn ein Limit in der 'Flicker Zone' liegt
* Verhindert Warnungen wie: "expected limit of 14.5 % and actual limit of 16.8 % mismatch by more than 2 %, is the DPL in exclusive control over the inverter?"

***
### Konfiguration

Wenn 'ATF' über die Einstellungen -> Dynamic Power Limiter aktiviert wurde ist 'FZD' automatisch auch aktiv.


***
### Web-UI

Keine Anzeige über die Web-UI.

***
### Protokoll

Um weitere Informationen zu erhalten, kann man den 'Hoymiles ATF' Logging Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report. Stellt man den Level auf 'Verbose', dann werden zusätzlich noch die Daten der 'Flicker Zone' ausgegeben.

_ATF: [HM-300] ------------------------- ATF Report --------------------------<br>_
_ATF: [HM-300] Inverter name: HM-300, Nominal power: 300W<br>_
_...<br>_
_ATF: [HM-300] Flicker zone detected: Yes (14.6% - 14.9%)<br>_
_ATF: [HM-300] Flicker zone minimum power difference: 6.0W<br>_
_ATF: [HM-300] ---------------------------------------------------------------<br>_

Falls eine 'Flicker Zone' erkannt wurde, dann wird der Bereich angezeigt. In diesem Beispiel liegt die 'Flicker Zone' zwischen 14.6% - 14.9%

***
### Informationen

Die plötzlichen Änderungen der Inverter Leistung in der 'Flicker Zone' kann FZD nicht verhindern. Aber FZD kann dafür sorgen das Limit Werte, die in der 'Flicker Zone' liegen nicht angewendet werden. Dadurch verliert man einen kleinen Teil des Steuerbereiches.


Beispiel: 
In der 'Flicker Zone' springt die Leistung bei einem Limit von 14.6% - 14.9% zwischen 33W und 45W hin und her. Wenn der DPL jetzt 14.8% möchte, dann verbiegt die FZD das Limit auf den nächsten Wert außerhalb der 'Flicker Zone', also auf 15.0% und man erhält eine stabile Leistung aus dem Inverter. Wenn der DPL jetzt 14.6% möchte, dann verbiegt die FZD das Limit auf 14.5%. Leistungswerte zwischen 33W und 45W sind nicht möglich.

Die 'Flicker Zone' ist nicht statisch sondern wandert in einem begrenzten Limit Bereich. Um das zu erkennen, wird ab und zu ein Limit innhalb der 'Flicker Zone' erlaubt.

Wie ATF funktioniert auch FZD nur mit richtigen Messwerten.
Falsche Messwerte werden unter anderem durch eine teilweise zu geringe Einschwingzeit für die Inverter AC-Messung erzeugt.
Mit der brandneuen [DPL Regelschleife](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Regelschleife) wird das Problem behoben. 
