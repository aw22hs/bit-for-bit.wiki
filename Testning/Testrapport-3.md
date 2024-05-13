**Datum:** 2023-05-13  

## **Tester i Postman**
Då applikationens backend har utvecklats i takt med att frontenden har utvecklats har det skett en del ändringar i Postman-testerna. Vissa tester har tillkommit och andra har fallit bort. Även vissa av de befintliga testerna har uppdaterats, t ex i form av nya förväntade svarsmeddelanden.  
En ny fil med Postman-tester finns tillgänglig [här](https://github.com/aw22hs/bit-for-bit-backend/blob/main/tests/iteration-7.postman_collection.json). Dessa testsviter finns dokumenterade i Postman (antal tester per testsvit anges inom parantes):  
- Create user (2)
- Create user with existing username (2)
- Create user without username (2)
- Create user with too long username (2)
- Create user with username that has non-allowed characters (2)
- Create user without password (2)
- **Create user with mismatching passwords (2)** (NY!)
- Create user with too short password (2)
- Create user with too long password (2)
- Login user (2)
- Login without username (2)
- Login without password (2)
- Login with wrong password (2)
- Login with non-existing username (2)
- ~~Delete user~~ (Borttaget)
- Add puzzle (3)
- Add puzzle - title missing (3)
- Add puzzle - title too long (3)
- Add puzzle - too few pieces (3)
- Add puzzle - too many pieces (3)
- Add puzzle - pieces contain non-numbers (3)
- Add puzzle - sizeWidth missing (3)
- Add puzzle - sizeWidth too large (3)
- Add puzzle - sizeWidth too small (3)
- Add puzzle - sizeHeight missing (3)
- Add puzzle - sizeHeight too large (3)
- Add puzzle - sizeHeight too small (3)
- Add puzzle - manufacturer missing (3)
- Add puzzle - manufacturer too long (3)
- ~~Add puzzle - manufacturer contains forbidden characters~~(Borttaget)
- Add puzzle - lastPlayed includes letters (3)
- Add puzzle - location missing (3)
- Add puzzle - location too long (3)
- ~~Add puzzle - location contains forbidden characters~~(Borttaget)
- ~~Add puzzle - piecesNumber missing, complete false, no missing pieces~~(Borttaget)
- **Get all puzzles (5)** (NY!)
- **Get all puzzles - missing token (2)** (NY!)
- **Get one puzzle (3)** (NY!)
- **Get one puzzle - invalid puzzle ID (2)** (NY!)
- **Update puzzle (2)** (NY!)
- **Delete puzzle (1)** (NY!)

## Manuella tester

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
| TC2.1.0 | 1/OK | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    |
| TC2.2.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC2.3.0 | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC3.1.0 | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK |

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

---
&nbsp;  
# TC2.1.0 Logga in på konto

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan logga in på sitt konto genom att ange korrekta inloggningsuppgifter och utföra relevanta åtgärder i gränssnittet samt se sin egen profil med eventuella pussel.

**Förutsättningar:**

- Användaren har tidigare utfört TC1.1.0 och befinner sig på applikationens startsida.

**Steg:**

1. Ange användarnamn "a" och lösenord "losenord10".
2. Klicka på "Login"-knappen.

**Förväntade resultat:**

- Användaren dirigeras till sin profilsida.
- En header med titlen "Bit För Bit" visas längst upp i applikationen tillsammans med en ikon för att logga ut.
- Under headern visas två knappar; en för att lägga till ett nytt pussel och en för att visa filter.
- Om användaren inte har lagt upp några pussel tidigare visas texten "Inga pussel att visa" under headern.
- Om användaren har lagt upp pussel tidigare visas detta/dessa i en rullista.

**Testresultat:**

- ✅ Test lyckade.

**Kommentarer:**

- Ibland behöver sidan laddas om för att användaren ska dirigeras till sidan för att välja grupp efter att användaren har klickat på "Logga in" trots att loggen visar att användaren är inloggad. Ibland måste användare manuellt lägga till "/my-puzzles" i URL-adressen då token finns sparad i webbläsaren, men användaren inte omdirigeras. Detta behöver undersökas mer.

---
&nbsp;  
# TC2.2.0 Logga in med fel användarnamn genererar felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte loggas in om fel användarnamn anges.

**Förutsättningar:**

- Se förutsättningar i TC2.1.0.

**Steg:**

1. Ange användarnamn "aa" och lösenord "losenord10".
2. Klicka på "Logga in"-knappen.

**Förväntade resultat:**

- Felmeddelandet "Felaktiga uppgifter. Vänligen testa igen." visas under inloggningsformuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;  
# TC2.3.0 Logga in med fel lösenord genererar felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte loggas in om fel lösenord anges.

**Förutsättningar:**

- Se förutsättningar i TC2.1.0.

**Steg:**

1. Ange användarnamn "admin" och lösenord "losenord1".
2. Klicka på "Logga in"-knappen.

**Förväntade resultat:**

- Felmeddelandet "Felaktiga uppgifter. Vänligen testa igen." visas under inloggningsformuläret.

**Testresultat:**

- ✅ Test lyckat.

---
&nbsp;  
# TC3.1.0 Logga ut från konto

Issue #24 - Användaren ska kunna logga ut

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan logga ut från sitt konto genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad, TC2.1.0.

**Steg:**

1. Klicka på ikonen för utloggning uppe i det högra hörnet i headern.

**Förväntade resultat:**

- Användaren dirigeras till applikationens startsida.

**Testresultat:**

- ✅ Test lyckat.

