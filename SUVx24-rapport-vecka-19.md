Närvarande: Jennifer, Oscar, Erik, Johan				Checkpoint: 15.00
Rapport inskickad av: Erik
Sabina vabbar

## Arbetsdisposition
- Efter undersökning av test-frameworken unity och googletest valde vi att jobba vidare med unity
- Justeringar i arbetsstruktur
  - Jennifer har gjort abstrakta interface av alla saker som ligger mot hårdvara för att kunna göra native-tester i PlatformIO
  - Nästa steg är att göra:
    - test cases för interface med mock
    - abstrakt interface för nätverkande
    - tester för nätverksklasserna
  - Erik jobbar vidare med sensor_manager, arduino_sensor_manager och mock_sensor med målet att flytta in funktionaliteten från measurement_state i det nya abstrakta interfacet
  - Oscar lägger till konkret funktionalitet för sensorer
  - Johan jobbar med dokumentationen

## Uppföljning av plan
Färdigställa plan för resterande Boiler rooms
Projektuppgiften
### Framsteg:
- Skickat sensordata via wifi till en lokal webserver
- Rensat upp repot
- Gjort en grov plan för vidare utveckling
### Utmaningar
- Hårdvara:
  - Vi fick veta att komponenten vi har väntat på i några veckor inte finns i lager och har nu beställt en ny. 
- Mjukvara:
  - Förstå och implementera konkreta klasser utifrån abstraka interface.
  - Göra test case



### Reflektion: 
	Vi har försökt göra ännu tydligare uppdelning av vilka filer vi jobbar med då vi märkt hur lätt det blir överlappningar och merge conflicts. 




