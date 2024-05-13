**Datum:** 2023-05-13  
**Testmiljö:** macOS Ventura 13.6.6, Safari v17.4.1, Firefox v125.0.3, Chrome v121.0.6167.160, Node.js v20.9.0, React v18.2.0

| Test    | I2   | I3   | I5   | I6   | I8   | I9   | I15  | I16  | I22  | I24  |
|---------|------|------|------|------|------|------|------|------|------|------|
| TC1.1.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.2.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.3.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.4.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.5.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.6.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.7.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.8.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |

# TC1.1.0 Skapa ett nytt användarkonto  
Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan skapa ett nytt konto genom att ange önskat användarnamn och önskat lösenord. Användarnamnet måste bestå av minst 1 och max 50 tecken. Lösenordet måste bestå av minst 10 och max 2 000 tecken.

**Förutsättningar:**

- Användaren har öppnat webbapplikationen som är i det ursprungliga läget där ingen användare är inloggad. I det ursprungliga läget visas startsidan där användaren har möjlighet att logga in. Inloggningsformuläret består av ett fält för att ange användarnamn, ett fält för att ange lösenord samt en knapp med texten "Logga in". På sidan finns även en knapp där det står "Skapa nytt konto".  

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

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".  
   
---  
&nbsp; 

# TC1.2.0 Skapa ett nytt användarkonto med för kort användarnamn ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto genom att ange ett användarnamn kortare än 1 tecken.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange inget användarnamn och lösenord "losenord10". 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet Användarnamnet måste innehålla mellan 1-50 tecken och får endast innehålla bokstäver och siffror." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;  
# TC1.3.0 Skapa ett nytt användarkonto med för långt användarnamn ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto genom att ange ett användarnamn längre än 50 tecken.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange användarnamn "användarnamnanvändarnamnanvändarnamnanvändarnamnanvändarnamn" och lösenord "losenord10". 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Användarnamnet måste innehålla mellan 1-50 tecken och får endast innehålla bokstäver och siffror." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;  
# TC1.4.0 Skapa ett nytt användarkonto med för kort lösenord ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto genom att ange ett lösenord kortare än 10 tecken.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange användarnamn "a" och lösenord "losenord9". 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Lösenordet måste innehålla mellan 10-2 000 tecken." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.
---

&nbsp;  
# TC1.5.0 Skapa ett nytt användarkonto med för långt lösenord ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto genom att ange ett lösenord längre än 2 000 tecken.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange användarnamn "a" och lösenordet som anges i kommentaren nedan.
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Lösenordet måste innehålla mellan 10-2 000 tecken." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.

**Kommentar:**

- Lösenord med 2 001 tecken:

*aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa*

---
&nbsp;  
# TC1.6.0 Skapa ett nytt användarkonto utan användarnamn och lösenord ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto utan att ange ett användarnamn och ett lösenord.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange inget användarnamn och inget lösenord. 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Användarnamnet måste innehålla mellan 1-50 tecken och får endast innehålla bokstäver och siffror." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;  
# TC1.7.0 Skapa ett nytt användarkonto med upptaget användarnamn ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto med att användarnamn som redan är upptaget.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange användarnamn "admin" och lösenord "losenord10". 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Användarnamnet är inte tillgängligt." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;

# TC1.8.0 Skapa ett nytt användarkonto med missmatchande lösenord ger felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte kan skapa ett nytt konto när de två angivna lösenorden inte är identiska.

**Förutsättningar:**

- Se förutsättningar i TC1.1.0.

**Steg:**

1. Klicka på "Skapa nytt konto"-knappen.
2. En ny sida för att skapa ett konto visas. På sidan finns ett fält där användaren kan ange användarnamn, ett fält där användaren kan ange önskat lösenord och ett fält där användaren måste upprepa lösenordet igen. Under dessa fält finns två knappar; en med texten "Skapa" och en med texten "Tillbaka till startsidan".
3. Ange användarnamn "a" och lösenord "losenord10" i fältet "Lösenord" och "losenordet" i fältet "Upprepa lösenord". 
4. Klicka på "Skapa"-knappen för att slutföra registreringen.

**Förväntat resultat:**

- Meddelandet "Lösenorden stämmer inte överens. Vänligen försök igen." visas under formuläret.

**Testresultat:**

- ✅ Test lyckat.