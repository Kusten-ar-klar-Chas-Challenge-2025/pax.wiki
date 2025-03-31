## Mötesprotokoll 
2025-03-31 
Närvaro: Johan, Erik, Jennifer, Oscar, Sabina 

### Komponenter
* PIR sensor för att känna av passage eller närvaro. Jennifer och Erik har testat sensorn och den verkar uppfylla kraven för projektet.
* Johan ansvarar för ritning (och skapande av) konsoler, samt eventuellt ett yttre skal? 

### Hur är vår bild av projektet utifrån projektplanen?
Ingen skärm i rummet. All administration sker i en app.  
Endast sensor finns i rummet.  
En server kontrollerar rumsstatus genom sensordata och visar detta i en lista via intranätets webapp.  
Räcker det här för kursmålen?

###Andra funktioner? 
Hur länge ska ett rum kunna vara tomt innan det markeras som ledigt?  
Vad är viktigast att mäta för att bedöma rumsstatus?  
- Ska vi göra många mätningar över tid, och kolla största antalet lågläsningar?  
- Ska vi starta en timer när sensor är låg, med reset vid (tröskelvärde) höga mätningar?  
Ska luftkvalitetsmätare integreras, är den användbar?  
- [SGP30, för luftkvalitet](https://www.electrokit.com/luftkvalitetssensor-sgp30-monterad-pa-kort)  

### Styrning av ljus?
- Rummet i Scandic har en Halvar 134W ljusdimmer. Kan man beställa en sån och styra den med Arduinon?
- Integration i olika ljussystem?


(Klippt) Rapportmall:
Veckorapport Chas Challenge
Boiler room-uppgifter ersätts med Chas Challenge-projektet. Skriv en veckorapport
och lämna in en pdf-version på kurshemsidan för ert team. Denna rapport bildar
underlag för betygsbedömning och Checkpoint-diskussioner.
Rapportmall:
Grupparbetet
1. Skriv dagens datum och vilka som närvarade under denna session från ert
team?
2. Beskriv kort hur ni disponerade arbetet.
3. Har ni gjort några justeringar i er arbetsstruktur?
4. Följer ni er plan eller har den behövts justeras och i så fall vad har det skett för
förändring?
5. Hur fungerar arbetet gentemot de andra subteamen i ert projekt?
Projektuppgiften
1. Beskriv kort vilka framsteg ni gjort under sedan förra projektsessionen.
2. Beskriv kort vilka utmaningar eller motgångar som uppstått under arbetets
gång.
3. Beskriv kortfattat vad ni producerat sedan förra sessionen:  
A. Hårdvarurelaterat  
  Vi har testat PIR-sensorn och i princip har vi med den redan funktionaliteten som krävs för Frontend och Fullstack att implementera produkten.  
B. Mjukvarurelaterat  
  Vi behöver paketera och skicka sensordata till Fullstacks API när det finns en sådan.  
4. Skriv en kort reflektion baserad på veckans erfarenheter med Chas Challenge-
arbetet.

