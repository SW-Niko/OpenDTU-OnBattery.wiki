***
### Problem

Die DPL-Regelschleife läuft schon ziemlich schnell, aber an einigen Stellen gibt es noch Luft nach oben.

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/19ef35f6-3bcc-42e2-9257-253eb3afc1c0" />


***
### Stable-Time
Die Stable-Time verhindert ein unnötiges hochfrequentes Durchlaufen der DPL-Regelschleife, wenn kein Verstärker Limit verändert wurde. Aber … es gibt einen Fall ... bei dem die „Stable time“ eher stört und das ist, wenn das Powermeter eine "hohe" Leistungsänderung meldet aber die DPL-Regelschleife noch die Stable-Time abwartet.

Die Idee ist, die Stable-Time zu überspringen, wenn eine ausreichende Leistungsänderung festgestellt wird.
Damit verkürzt sich die Reaktionszeit zwischen einer Leistungsänderung und einem neuem Inverter Limit um 0-1 Sekunden.
* Bei einem Anstieg des Verbrauchs wird die Inverter-Leistung schneller erhöht und man reduziert die importierte Energie aus dem öffentlichen Netz.
* Bei einem Abfall des Verbrauchs wird die Inverter-Leistung schneller verringert und man reduziert die exportierte Energie in das öffentlichen Netz. 

Eine Leitungsänderung wird als "relevant" betrachtet wenn:
* Die Änderung mindestens dem doppelten Target entspricht.
* Die Änderung innerhalb des Inverter Regelbereichs liegt oder zu mindestens dort startet oder endet.
 
<br>

Testweise habe ich zusätzlich eine Messung der eingesparten Zeit und der Energie eingebaut. Die Informationen werden alle 30 Sekunden im Logging angezeigt. Dazu muss die DPL Protokollierung auf Info oder höher gestellt werden.

_dynamicPowerLimiter: [Controller] Stable-Time: save time total: 232s, less export energy: 0.678Wh, less import energy: 1.037Wh<br>_
_dynamicPowerLimiter: [Controller] Stable-Time: power range: 22W - 300W, minimum power change: 16W"<br>_

Zum Beispiel wird auf meinem System eine Leistungsänderung als "relevant" bewertet, wenn die Änderung im Regelbereich 22W-300W mindestens 16W beträgt.
Ein Sprung von 50W auf 2000W bewirkt im Regelbereich des Inverters eine Änderung von 250W und ist damit "relevant". 
Ein Sprung von 500W auf 2000W ist außerhalb des Regelbereichs und deshalb auch nicht "relevant".

***
### Intervall-Time

Die Intervall-Time des Powermeters legt fest, in welchen Zeitabständen, die Messwerte ausgelesen werden. Generell gilt "Je schneller desto besser", aber zu schnell kann auch Nachteile haben.

Ich habe an meinem Shelly-3EM (Http+Json) einige Untersuchungen durchgeführt.

Soweit ich das beurteilen kann, misst das 3EM über ein Zeitfenster von 1 Sekunde die Energie und berechnet daraus die Leistung. Man erhält also einen Leistungswert der über 1 Sekunde gemittelt wurde. Dieser Wert wird dann für 1 Sekunde gespeichert und kann in diesem Zeitraum ausgelesen werden. 
Nach einer weiteren Sekunde steht der nächste Wert bereit. Es macht beim 3EM also keinen Sinn, die Messwerte mehrmals in einer Sekunde zu lesen, weil man immer den gleichen Wert erhalten würde. Und je nach dem ob das Auslesen am Anfang oder am Ende der Haltezeit erfolgt ist der Wert 0s oder 1s alt.

Aktuell habe ich 2 Powermeter im Einsatz. Ein Shelly-3EM (Gen1) und ein Shelly MiniPM (Gen3) und beide zeigen bezüglich Datenabfrage ein identisches Verhalten.
Deshalb vermute ich das alle Shelly Gen1 - Gen3 Geräte betroffen sind.

Trotzdem würde ich beim 3EM nicht empfehlen eine Intervall-Zeit von 1 Sekunde zu verwenden. Warum? Nun, das 3EM und die DTU sind nicht synchronisiert. Wenn beide annähernd mit dem gleichen Intervall arbeiten, dann kommt es zu einer langsamen fortlaufenden Verschiebung des Lesezeitpunkts. Besser ist es, wenn man die Intervall-Zeiten leicht unterschiedlich macht. 10% mehr oder weniger ist ein in der Technik üblicher Versatz. Im Mittel ist der Messwert trotzdem 0.5s alt, aber man bleibt nicht ewig lange bei einem nahezu gleichbleibenden Zeitversatz stehen. Ich empfehle 1.1 oder 0.9 Sekunden.

<br>

<img width="600" height="210" alt="grafik" src="https://github.com/user-attachments/assets/3ee07aff-696e-411d-b664-53aa3085122c" />

<br>
<br>

Das Abfrageintervall für HTTP(s) + JSON Powermeter kann man jetzt von 0.5s - 15s mit einer Schrittweite von 0.1s einstellen.

<img width="600" height="90" alt="grafik" src="https://github.com/user-attachments/assets/b37cb329-d242-4a64-b01a-0cae6df5041e" /> 

<br>
<br>

Für alle die kein Shelly-3EM verwenden, habe ich die Powermeter Protokollierung (Http+Json) etwas erweitert. Alle 30 Sekunden werden zusätzliche Informationen ausgegeben. Damit ist es etwas einfacher, die Verbindungsqualität zum Powermeter einzuschätzen. Um belastbare Daten zu erhalten sollte das Powermeter ca, 1-2 Stunden aktiv sein.

_powerMeter: [HTTP/JSON] Average interval time: 1100ms, [Min: 1100, Max: 3877]<br>_
_powerMeter: [HTTP/JSON] Average poll time: 53ms, [Min: 39, Max: 2638]<br>_
_powerMeter: [HTTP/JSON] Poll/Http errors: 0.1% [6 of 5844 polls]<br>_
_powerMeter: [HTTP/JSON] Identical data: 0.3% [18 of 5844 polls]<br>_

| Element | Beschreibung |
| --      | --           |
| **Average interval time:** | Die durchschnittliche Intervall-Zeit. Sollte nahezu identisch zum konfigurierten Wert sein. |
| **Average poll time:** | Die durchschnittliche Zeit von der Anfrage bis zur Ankunft der Daten. |
| **Http/Poll errors:**| Die Summe aller Http-Fehler. |
| **Identical data:**| Wenn zwei aufeinander folgende Daten gleich sind, dann wird der Identical-Data-Zähler um 1 erhöht. |

<br>
<br>

ACHTUNG:
Bei einem Update wird die alte Intervall-Zeit aus den Konfigurations-Daten automatisch übernommen. Bei einem Downgrade ist das nicht möglich und es wird der Default-Wert von 10s verwendet.  

***
### Settling-Time

Die Settling-Time wird angewendet, nachdem der Inverter ein neues Limit eingestellt hat. 
Es ist die Zeit, die wir dem Powermeter geben, um nach einer Änderung des Limits einen aktuellen Leistungswert zu ermitteln.

Wie lange das dauert hängt stark von drei Faktoren ab:
* Der Messmethode. (Mindestens 20ms, Ansonsten wäre auch die Blindleistung enthalten)
* Synchronität (Die Messung ist nicht synchron zum Inverter)
* Der Schnelligkeit der Datenweitergabe. (Meistens in 1 Sekunden Intervallen)

Die Settling-Time ist aktuell im DPL auf 2 Sekunden festgelegt und nicht konfigurierbar. 
Wenn wir die Settling-Time in die Powermeter-Konfiguration verschieben und dort, wenn erforderlich, konfigurierbar machen, dann kann man die Regelzeit weiter optimieren.

Wie schaut das jetzt beim Shelly-3EM aus? Aus dem vorherigen Abschnitt wissen wir ja wie es misst und das es nicht synchron zur DTU arbeitet. 
Im idealen Fall fängt das 3EM mit einem neuen Messzyklus an wenn der Inverter gerade ein neues Limit eingestellt hat. Dann landen wir bei einer Settling-Time von 1 Sekunde. 
Im schlechtesten Fall fängt das 3EM mit einem neuen Messzyklus an kurz bevor der Inverter ein neues Limit bekommt. Dann landen wir bei einer Settling-Time von 2 Sekunden. 
Mit anderen Worten, das 3EM benötigt 1 Sekunde um den Messwert zu bilden und die fehlende Synchronisierung kostet eine weitere Sekunde.

Mit 2 Sekunden ist man also immer auf der sicheren Seite und mit 1 Sekunde ist das Risiko hoch das eine Änderung des Limits nur teilweise erfasst wird. 
Ich verwende den Mittelwert bei 1.5 Sekunden.

Wer jetzt ein Powermeter über HTTP/JSON verwendet, kann die Settling-Time passend zum Powermeter in einem Bereich von 1 - 15 Sekunden konfigurieren. 
Alle anderen Powermeter-Provider sind momentan noch fest auf 2 Sekunden eingestellt und benötigen noch ein passendes Update.

<img width="600" height="150" alt="grafik" src="https://github.com/user-attachments/assets/251c2f54-7b99-4874-b8a6-cf0cbeb6f33e" />

<br>

***

### DataPoint-Time

Die DataPoint-Time ist der Zeitpunkt an dem die Leistungsmessung stattgefunden hat.

Am besten wäre es, wenn die Powermeter eigenständig die Messdaten mit einem Zeitstempel versehen würden.
Aber momentan erhalten die Powermeter-Daten einen Zeitstempel, wenn die Daten ankommen.
Wir arbeiten also mit einer gewissen Unsicherheit, weil wir nicht wissen, wann die Daten wirklich gemessen wurden und wie lange sie über das Netzwerk unterwegs waren.
Die Daten können älter sein aber nicht jünger und älter ist problematisch, weil die Settling-Time ansonsten unterschritten wird.

Im Falle von HTTP/JSON können wir die zusätzliche Netzwerkzeit vermeiden, indem wir einfach den Zeitpunkt der Abfrage für die Daten verwenden.
Die Daten können dann jünger sein aber nicht älter.
Zwar ergibt das auch eine Unsicherheit, aber diesmal geht es in die Richtung, die uns nicht weh tut

Bei einer guten Netzwerkverbindung spielt es eigentlich keine Rolle, ob wir die Abfragezeit oder die Ankunftszeit verwenden. 
Mein 3EM benötigt für eine Abfrage im Durchschnitt ca 60ms, aber wenn die WLAN-Verbindung nicht optimal ist dann werden daraus schnell einige hundert Millisekunden.
Mit dem Zeitstempel der Abfrage ist man also immer auf der sicheren Seite.

***

### Synchronisation, Powermeter - Inverter

**ACHTUNG: Das Feature ist noch in der Testphase.**

Die Inverter und das Powermeter laufen auf unterschiedlichen Intervalzeiten und sind nicht synchronisiert.
Das führt in der DPL-Regelschleife zu unnötigen Wartezeiten, die zufallsbedingt zwischen 0ms und der Powermeter-Intervalzeit liegen.
Im statistischen Mittel landen wir damit bei einer vermeidbaren Verzögerung von einer halben Powermeter-Intervalzeit.

Bei Powermetern, die in einem festgelegten Interval, die Daten ohne Aufforderung liefern, ist das leider fix und kann nicht optimiert werden.<br>
Bei allen anderen Powermetern, die aktiv von der DTU gepollt werden, wie z.B. ein HTTP/Json Powermeter, ist eine Synchronisation möglich.<br>

Mein Lösungsweg um die unnötigen Wartezeiten zu vermeiden sieht folgendermaßen aus.
* Für das HTTP/Json wird eine Pausenfunktion, zum Aussetzen der Datenabfragen, eingebaut.
* Wenn die Inverter ein neues Limit bekommen, wird die Pause aktiviert.
* Wenn die Inverter das neue Limit eingestellt haben, wird noch die Powermeter Settling-Time abgewartet.
* Dann wird die Pause gestoppt und das Powermeter abgefragt.
* Die Daten vom Powermeter kommen dann ein paar Millisekunden später. Je nach Netzwerk dauert das ca. 5ms bis 80ms.

<br>

<img width="600" height="350" alt="grafik" src="https://github.com/user-attachments/assets/01453cd1-e1fd-4e8a-a31b-fe268a88cb10" />

<br>
<br>

Dadurch synchronisiere ich das Powermeter auf den Inverter und vermeide die zusätzliche Wartezeit.
Im Anschluss läuft das Powermeter wieder mit seiner normalen Intervalzeit weiter.

Das Feature benötigt keine Konfiguration. Wenn das Powermeter, die Pausenfunktion unterstützt wird automatisch synchronisiert.<br>
Im Protokoll ("Stromzähler", "Info") gibt es eine zusätzliche Info, die alle 30s ausgegeben wird:<br>

_powerMeter: [HTTP/JSON] Average pause time: 2833ms, [Min: 2520, Max: 3059]_ 

**Hinweis:**
Ich sollte vielleicht noch erwähnen das sich im System noch weitere Powermeter befinden. Genau ... jeder Inverter muss ebenfalls rechtzeitig seine AC-Leistung übermitteln. Die DPL-Regelschleife benötigt alle neuen Leistungswerte damit sie weiter fortfahren kann.  
