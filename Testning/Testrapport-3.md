**Datum:** 2023-05-13  
**Testmiljö:** macOS Ventura 13.6.6, Safari v17.4.1, Firefox v125.0.3, Chrome v121.0.6167.160, Node.js v20.9.0, React v18.2.0

| Test    | I2   | I3   | I5   | I6   | I8   | I9   | I15  | I16  | I22  | I24  |
|---------|------|------|------|------|------|------|------|------|------|------|
| TC1.1.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |

# TC1.1.0 Skapa ett nytt användarkonto  
Issue #3 - Användaren kan skapa ett nytt konto

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan skapa ett nytt konto genom att ange önskat användarnamn och önskat lösenord. Användarnamnet måste bestå av minst 1 och max 50 tecken. Lösenordet måste bestå av minst 10 och max 2 000 tecken.

**Förutsättningar:**

- Användaren har öppnat webbapplikationen som är i det ursprungliga läget där ingen användare är inloggad. I det ursprungliga läget visas startsidan där användaren har möjlighet att logga in. Inloggningsformuläret består av ett fält för att ange användarnamn, ett fält för att ange lösenord samt en knapp med texten “Logga in”. På sidan finns även en knapp där det står "Skapa nytt konto".  

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange önskat användarnamn och önskat lösenord i de angivna fälten. 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.  

**Förväntat resultat:**

- Användaren dirigeras till webbapplikationens startsida och ges möjlighet att logga in. På startsidan visas texten "Ditt konto har skapats! Logga in för att använda applikationen.".  
- I samlingen "users" adderas användarens uppgifter i form av:
  - id: MongoDBs ID för dokumentet
  - username: Användarens användarnamn  
  - password: Användarens krypterade och hashade lösenord
  - firends: En tom array där den vän/de vänner som användaren lägger till kommer att adderas

**Testresultat:**

- ✅ Test lyckat.

**Kommentar:**

- Testet genomfört med angivet användarnamn “a” och angivet lösenord “losenord10”.  
   
---  
&nbsp; 

