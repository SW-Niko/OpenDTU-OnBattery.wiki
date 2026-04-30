
***
### Ein sonniger Tag

Ich habe den Verlauf von Solar-Surplus an einem sonnigen Tag aufgezeichnet um die Vorteile demonstrieren.

* Automatische Anpassung des Netzbezugs von +8W auf -20W
* Verhalten bei Intervall-Last: Waschmaschine
* Vorteile des Slope-Mode
* Surplus funktioniert auch, wenn die Solar-Charger im Absorption/Float-Mode sind.


***
### Konfiguration von DPL und Solar-Surplus

Solar-Surplus bietet ja einige Optionen. Ich starte bei 60% SoC und verwende in Stage-I (Bulk) den Slope-Mode.

<br>

Konfiguration DPL:<br>

<img width="600" height="160" alt="image" src="https://github.com/user-attachments/assets/57010415-9526-421a-bdc9-71a8891ad188" />

<br>
<br>
<br>

Konfiguration Solar-Surplus:<br>

<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/7a1602ed-7612-4896-8304-d28e9a69a3c4" />

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/f8b77a39-8e11-4900-b115-4466be49c2a3" />


***
### Uhrzeit: 09:53, SoC: 59.2%, Solar-Surplus: Nicht aktiv, Netzbezug: 8W

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/5e1c0ff0-b9ed-4095-94bb-f635c7842257" />


***
### Uhrzeit: 09:59, SoC: 60.0%, Solar-Surplus: Bulk, Netzbezug: -20W, Max Surplus-Power(Slope): 56W

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/d336cd84-2486-4b83-858f-1694323c533b" />

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/f107bccb-aa25-4363-b8e5-47e1dc4d82c4" />


***
### Uhrzeit: 10:21, SoC: 78.0%, Solar-Surplus: Bulk, Netzbezug: -20W, Max Surplus-Power(Slope): 189W

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/c1deeb24-5077-4124-be8d-5a3032730b62" />

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/334c182b-42fa-4af0-9a3e-880df5be2992" />

***
### Uhrzeit: 13:21, SoC: 91.8%, Solar-Surplus: Bulk, Netzbezug: -20W, Max Surplus-Power(Slope): 300W

<img width="400" height="200" alt="grafik" src="https://github.com/user-attachments/assets/759766bc-f46d-4579-bd32-6d1698ac7e46" />

<img width="400" height="200" alt="grafik" src="https://github.com/user-attachments/assets/b7961b2c-0576-478a-af49-dc679172c18d" />

***
### Uhrzeit: 14:58, SoC: 100.0%, Solar-Surplus: Absorption, Netzbezug: egal, Max Surplus-Power: 300W

<img width="400" height="200" alt="grafik" src="https://github.com/user-attachments/assets/c8c37df1-fcea-4ac7-acbe-04f4fb575856" />

<img width="400" height="150" alt="grafik" src="https://github.com/user-attachments/assets/31f4aba8-81b8-492b-9bd5-13c69b2fb89d" />

***
### Uhrzeit: 19:12, SoC: 100.0%, Solar-Surplus: Float, Netzbezug: egal, Max Surplus-Power: 300W

<img width="400" height="400" alt="grafik" src="https://github.com/user-attachments/assets/6a10203a-ae24-44ff-a603-14614346bfb2" />


***
### Fazit

* Solar-Surplus war von 09:59 - 19:32 aktiv.
* Ab 13:12 stand die maximale Surplus Leistung im Slope-Mode von 300W zur Verfügung.
* Von 14:01 - 15:34 lief die Waschmaschine (Intervall-Last). Surplus lieferte konstant 300W.
* Die Batterie wurde im Laufe des Tages auf 100% SoC aufgeladen.
* Energieimport aus dem 230V Netz erst, wenn die maximale Leistung der Solaranlage überschritten wurde.
* Problemloser Übergang der Regelung von Bulk auf Absorption und von Absorption auf Float. 
