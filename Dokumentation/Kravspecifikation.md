## 1. Funktionella krav

Alla funktionella krav finns angivna som [issues](https://github.com/users/aw22hs/projects/2/views/1).

## 2. Ickefunktionella produktkrav (non-functional product requirements)

**Användarvänlighet:** Kunden har inte gett några specifika krav för användarvänlighet, men har efterfrågat en design som är "lättsam och lekfull" med "klara färger".

**Responsiv design:** Applikationen bör fungera smidigt på enheter med olika skärmstorlekar och upplösningar. Applikationen ska designas ur perspektivet "mobile first".

## 3. Organisationskrav (non-functional organizational requirements)

* React och CSS används via utvecklandet av frontend.
* Node.js och Express används vid utvecklandet av backend. 
* MongoDB och Mongoose används som databas.
* NGINX och CSCloud används vid driftsättning.
* Utveckling sker i Visual Studio Code.

### 3.1 Versionshantering

Verionshanteringen av projektet kommer att ske i Github. Arbetsflödet bör bestå av "branches" vid utveckling av koden.

### 3.2 Kodstandard

Applikationen ska följa en kodstandard för JavaScript enligt LNU:s konfiguration av ESLint med undantag för specifika behov.

### 3.3 Koddokumentation

* Varje funktion i koden ska kommentereras med JSDoc. Ytterligare förtydligande radkommentarer bör läggas till där koden är komplicerad eller kan uppfattas som otydlig.  
* Ingen extern dokumentation kommer att upprättas.	

## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

* Applikationen ska respektera användarens rätt till integritet och skyddar deras personliga data. Användaren behöver endast ange användarnamn och lösenord för att skapa ett konto vilket gör att inga personliga uppgifter lagras. Insamlad data är begränsad till inloggningsuppgifter samt användarens egna noteringar i applikationen.
* Alla användare behandlas lika, oavsett etniskt urpsrung, kön, religion, sexuell läggning eller någon annan faktor som kan leda till diskriminering eller förtryck.

### 4.2 Lagar & Standarder

* Applikationen ska inte användas för att främja eller stödja olagliga eller skadliga aktiviteter.  
* Användardata som samlas in av applikationen ska användas på ett etiskt korrekt sätt och inte delas med tredje part utan användarens samtycke.
