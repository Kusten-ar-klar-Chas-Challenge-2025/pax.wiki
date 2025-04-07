2025-04-07
Närvaro: Jennifer, Oscar, Erik och Sabina.  
Rapport inskickad av Sabina.  
Checkpoint kl 15:00.  

Under dagens boilerroom gick vi igenom avstämningsmötet med Chas Challange-gruppen från fredagen.
- Ett JSON-objekt med aktuell status ska skapas för att lagras i databasen.
- Ett Rest API ska sättas upp, när backend gör en förfrågan ska ett svar med senaste mätdata returneras.
- Vi har beslutat att använda ArduinoHttpServer: https://github.com/QuickSander/ArduinoHttpServer.

Vi har skapat issues i projektets backlog: https://github.com/orgs/Kusten-ar-klar-Chas-Challenge-2025/projects/2

Vi diskuterade hur bokning av rum går till. Implementation av detta faller inte inom SUVX24 område, eller rättare sagt funktionaliteten på IoT-enheterna påverkas inte av hur bokningen går till. Men det är bra att ha koll på för helhetsbilden, och för att vara säkra på att jobba mot samma mål stämmer vi av med de andra grupperna på morgondagens möte.

Fundering på komma ifrån Wifi och istället använda PoE? Skapa en egen klass för nätverksuppkopplingen.

Vi har tagit varsina tasks, har avstämningsmöte imorgon med övriga team. 
- Jennifer: Nätverksbasklass
- Oscar: HTTP Svar
- Sabina: Implement WiFi subclass #22
- Erik: Feature: Measurement state

Reflektion: 
Denna vecka har projektet blivit tydligare, som krav från övriga team samt backloggen. 
Samarbetet med övriga team har fungerat bra. 
