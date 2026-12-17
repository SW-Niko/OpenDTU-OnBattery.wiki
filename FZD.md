***
### Funktionsweise

Die 'Flicker Zone Detection' erkennt automatisch den Übergangsbereich der Inverter PWM-Steuerungsmethode und verhindert eine Ansteuerung des Inverters in diesem Bereich. Weitere Informationen zu der 'Flicker Zone' findet man unter [Leistungssprünge im unterem Limit-Bereich](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Linearit%C3%A4t#problem-2-leistungsspr%C3%BCnge-im-unterem-limit-bereich).

**Im Betrieb bringt FZD folgende Vorteile bei der DPL-Regelung:**

* Verhindert periodisches Schwingen, wenn ein Limit in der 'Flicker Zone' liegt


***
### Konfiguration

Wenn 'ATF' über die Einstellungen -> Dynamic Power Limiter aktiviert wurde ist 'FZD' auch aktiv.


***
### Web-UI

Keine Anzeige über die Web-UI.

***
### Protokoll

Um weitere Informationen zu erhalten, kann man unter Protokoll den 'Hoymiles ATF' Level auf 'Info' stellen. Man bekommt dann einmal in der Minute einen Report. Stellt man den Level auf 'Verbose', werden zusätzlich noch die aufgezeichneten Daten der 'Flicker Zone' ausgegeben.

_ATF: [HM-300] ------------------------- ATF Report --------------------------<br>_
_ATF: [HM-300] Inverter name: HM-300, Nominal power: 300W<br>_
_...<br>_
_ATF: [HM-300] Flicker zone detected: Yes (14.6% - 14.9%)<br>_
_ATF: [HM-300] Flicker zone minimum power difference: 6.0W<br>_
_...<br>_
_ATF: [HM-300] Flicker zone details<br>_
_ATF: [HM-300]  14.0% 14.1% 14.2% 14.3% 14.4% 14.5% 14.6% 14.7% 14.8% 14.9% 15.0%<br>_
_ATF: [HM-300]    0.0   0.0   0.0   0.0   0.0   0.0  45.9  45.8  45.9  45.9  47.2<br>_
_ATF: [HM-300]    0.0   0.0   0.0  35.1   0.0  35.9  35.9  35.9  35.9  37.6   0.0<br>_
_ATF: [HM-300]  15.1% 15.2% 15.3% 15.4% 15.5% 15.6% 15.7% 15.8% 15.9% 16.0%<br>_
_ATF: [HM-300]    0.0   0.0  46.7  46.3  48.0   0.0   0.0   0.0  48.2  48.7<br>_
_ATF: [HM-300]    0.0   0.0   0.0   0.0   0.0   0.0   0.0   0.0   0.0   0.0<br>_
_ATF: [HM-300] ---------------------------------------------------------------<br>_

<br>

| Element | Beschreibung |
| --      | --           |
| Flicker zone detected: | No = Es wurde keine 'Flicker Zone' erkannt.<br> Yes = 'Flicker Zone' erkannt, zusätzlich werden noch die Zonengrenzen angezeigt. |
| Flicker zone minimum power difference: | Gibt das Kriterium für die 'Flicker Zone' an. Der Wert wird aus der Nominalen Inverterleistung abgeleitet. |


***
### Weitere Hinweise

Die plötzlichen Leistungssprünge in der 'Flicker Zone' kann FZD nicht verhindern. Aber FZD kann dafür sorgen das Limit Werte, die in der 'Flicker Zone' liegen, nicht angewendet werden. Dadurch verliert man einen kleinen Teil des Steuerbereiches, aber man verhindert unnötige Limitänderungen.


Beispiel:<br> 
In der 'Flicker Zone' springt die Leistung bei einem Limit von 14.6% - 14.9% zwischen 33W und 45W hin und her. Wenn der DPL jetzt 14.8% möchte, dann verbiegt die FZD das Limit auf den nächsten Wert außerhalb der 'Flicker Zone', also auf 15.0% und man erhält eine stabile Leistung aus dem Inverter. Wenn der DPL jetzt 14.6% möchte, dann verbiegt die FZD das Limit auf 14.5%. Leistungswerte zwischen 33W und 45W sind nicht möglich.

Die 'Flicker Zone' ist nicht statisch sondern wandert in einem begrenzten Limit Bereich. Um das zu erkennen, wird ab und zu ein Limit innerhalb der 'Flicker Zone' erlaubt.

Wie ATF funktioniert auch FZD nur mit richtigen Messwerten.
Falsche Messwerte werden unter anderem durch eine teilweise zu geringe Einschwingzeit für die Inverter AC-Messung erzeugt.
Mit der brandneuen [DPL Regelschleife](https://github.com/SW-Niko/OpenDTU-OnBattery/wiki/%C3%9Cbersicht-Regelschleife) wird das Problem behoben. 
