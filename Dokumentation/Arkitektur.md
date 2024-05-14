[[/Bilder/Arkitektur.png]]
  
# Arkitektur och Design

Under projektets genomförande har flera tekniker och program använts för att bygga och implementera "Bit För Bit"-applikationen. Här är en översikt över den övergripande arkitekturen och designbeslut som har tagits.

## Backend

### MongoDB och Mongoose
"Bit För Bit" använder MongoDB för att lagra och hantera pusseldatan i applikationen. För att interagera med MongoDB används Mongoose. Mongoose fungerar som ett mellanlager mellan applikationen och databasen, vilket möjliggör enklare och mer strukturerad åtkomst och manipulation av datan.

### Express och Node.js
Applikationens backend byggs med hjälp av Express. Express används för att skapa API-rutter och hantera dataflödet mellan klienten och servern. Node.js möjliggör körning av JavaScript-kod på serversidan och används för att bygga applikationens server. Express och Node.js ger en effektiv och skalbar arkitektur för backend-delen av applikationen.

### Docker och Nginx
För att underlätta distribution och köra applikationen i en containeriserad miljö används Docker. Nginx används som en webbserver och reverse proxy för att hantera inkommande anrop till applikationen och vidarebefordra dem till rätt resurser.

## Frontend

### React
För att bygga applikationens frontend används React. Med React har en interaktiv användarupplevelse utvecklats genom att dela upp gränssnittet i återanvändbara och självständiga komponenter. Reacts virtuella DOM (Document Object Model) möjliggör snabba uppdateringar av användargränssnittet och ger en effektiv och dynamisk frontend-arkitektur. Applikationens frontend har driftsatts via Netlify.

