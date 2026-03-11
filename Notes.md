# Link Collection

https://confluence.ecmwf.int/display/CKB/ERA5-Land%3A+data+documentation

## Sounding 
ERA5-„Sounding“-Daten beziehen sich in der Regel auf vertikale Profile von atmosphärischen Parametern (wie Temperatur, Feuchtigkeit und Wind), die aus dem [ERA5-Reanalysedatensatz](https://www.google.com/goto?url=CAESdgE7q4yl6SH7wlVooLNmCG-YA5X4hRynQ5V-6MUW2srYLQl67h10PQKpIq1Tb8_UyV8nOBKmshnDdb8Fxh6yZMTSPo2YQPYuApk8ZFTNPpbHl7Fmm0_hGT9XlCl19q9D86fse5doU2ymeZyIo5TcVBiCmI-qVpg=) des [ECMWF](https://www.google.com/goto?url=CAESQgE7q4ylnsPFuqSeU0xZP7Vs7NzP396Wh_BNL1CaX663rPk__7wqZzX5zAV5rErqfod7x4jSWDTwTphY8ab39buGQw==) extrahiert werden. Während echte „Soundings“ von Radiosonden gemessen werden, bietet ERA5 eine synthetische, räumlich und zeitlich lückenlose Alternative durch die Kombination von Modellvorhersagen mit historischen Beobachtungen. 
MDPI
MDPI
 +4
Wichtige Merkmale der ERA5-Profile
Vertikale Auflösung: Daten sind auf 37 Druckniveaus (von 1000 hPa bis 1 hPa) oder auf den ursprünglichen 137 Modell-Leveln verfügbar.
Zeitliche Auflösung: Stündliche Daten ermöglichen die Erstellung von Soundings zu jedem beliebigen Zeitpunkt, nicht nur zu den Standard-Startzeiten von Radiosonden (meist 00:00 und 12:00 UTC).
Parameter: Typische Werte umfassen Geopotenzial, Temperatur, spezifische Feuchtigkeit sowie die U- und V-Komponenten des Windes.
Abdeckung: Globaler Datensatz mit einer horizontalen Auflösung von etwa 31 km (
), verfügbar von 1940 bis heute. 
ECMWF
ECMWF
 +4
Vergleich mit echten Radiosonden (Soundings)
Obwohl ERA5-Daten hochgradig korreliert mit echten Messungen sind, gibt es spezifische Unterschiede: 
Genauigkeit: ERA5 bildet die freie Troposphäre sehr gut ab, kann aber in komplexem Gelände oder bei extremen Werten (z. B. CAPE für schwere Gewitter) Abweichungen gegenüber Radiosonden aufweisen.
Grenzschicht: In der untersten atmosphärischen Schicht (Boundary Layer) können Reanalysedaten lokale Effekte teilweise glätten, die eine Radiosonde präziser erfasst. 
Nature
Nature
 +3
Zugriff und Tools
Sie können diese Daten über das [Copernicus Climate Data Store (CDS)](https://www.google.com/goto?url=CAESTgE7q4ylCahhLa3o4MZSr_8xRTXO28wrJ6QOAqGXLKvMYbyNjWn_p7EJLRutr7GRYMhMV_63QHlmybiv40MfFilADAJUs-iMT4pe5pGkMA==) beziehen. Zur Visualisierung und Analyse der Profile werden häufig Python-Bibliotheken wie cdsapi zum Herunterladen und MetPy zur Erstellung von Skew-T Log-P Diagrammen (dem Standardformat für Soundings) verwendet. 
MDPI
MDPI
 +2
Möchten Sie wissen, wie man ein Skew-T Diagramm speziell aus ERA5-Daten mit Python erstellt?

### Meteoschweiz
https://www.meteoschweiz.admin.ch/service-und-publikationen/applikationen/radiosondierungen.html#tab=radio-soundings-emagram
https://opendatadocs.meteoswiss.ch/b-data-atmosphere/b1-radio-sounding

4. Nachbarstationen (Grenzregionen)
Für Grenzregionen sind oft die Sonden der Nachbarländer repräsentativer als Payerne:
Tessin: Radiosonde Mailand (Milano Linate, Italien).
Nordostschweiz: Radiosonde Stuttgart oder München (Deutschland).
Südwestschweiz: Radiosonde Lyon (Frankreich).
