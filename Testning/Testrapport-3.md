**Datum:** 2023-05-13  

## **Tester i Postman**
Då applikationens backend har utvecklats i takt med att frontenden har utvecklats har det skett en del ändringar i Postman-testerna. Vissa tester har tillkommit och andra har fallit bort. Även vissa av de befintliga testerna har uppdaterats, t ex i form av nya förväntade svarsmeddelanden.  
En ny fil med Postman-tester finns tillgänglig [här](https://github.com/aw22hs/bit-for-bit-backend/blob/main/tests/iteration-7.postman_collection.json).  
Dessa testsviter finns dokumenterade i Postman (antal tester per testsvit anges inom parantes):  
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

| Test     | I2   | I3   | I5   | I6   | I8   | I9   | I15  | I16  | I22  | I24  |
|----------|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| TC1.1.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.2.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.3.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.4.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.5.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.6.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.7.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC1.8.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC2.1.0  | 1/OK | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    |
| TC2.2.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC2.3.0  | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    |
| TC3.1.0  | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK |
| TC4.1.0  | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.2.0  | 0    | 1/OK | 1/OK | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.3.0  | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.4.0  | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.5.0  | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.6.0  | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.7.0  | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.8.0  | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.9.0  | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.10.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.11.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.12.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.13.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.14.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.15.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.16.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.17.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.18.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.19.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.20.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.21.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.22.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.23.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.24.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.25.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.26.0 | 0    | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.27.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.28.0 | 0    | 1/OK | 0    | 1/OK | 0    | 1/OK | 0    | 0    | 1/OK | 0    |
| TC4.29.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC4.30.0 | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    |
| TC5.1.0  | 0    | 0    | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    |
| TC6.1.0  | 0    | 0    | 1/OK | 1/OK | 0    | 0    | 0    | 1/OK | 0    | 0    |
| TC7.1.0  | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    |
| TC7.2.0  | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    |
| TC7.3.0  | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    |
| TC7.4.0  | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    |
| TC7.5.0  | 0    | 0    | 0    | 0    | 1/OK | 0    | 0    | 0    | 0    | 0    |
| COVERAGE & SUCCESS | 11/OK | 30/OK | 2/OK | 2/OK | 4/OK | 12/OK | 1/OK | 1/OK | 30/OK | 1/OK |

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
  - friends: En tom array där den vän/de vänner som användaren lägger till kommer att adderas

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

1. Ange användarnamn och lösenord.
2. Klicka på "Login"-knappen.

**Förväntade resultat:**

- Användaren dirigeras till sin profilsida.
- En header med titlen "Bit För Bit" visas längst upp i applikationen tillsammans med en ikon för att logga ut.
- Under headern visas två knappar; en för att lägga till ett nytt pussel och en för att visa filter.
- Om användaren inte har lagt upp några pussel tidigare visas texten "Inga pussel att visa" under headern.
- Om användaren har lagt upp pussel tidigare visas detta/dessa i en lista.

**Testresultat:**

- ✅ Test lyckade.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".  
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

1. Ange ett felaktigt användarnamn och lösenord.
2. Klicka på "Logga in"-knappen.

**Förväntade resultat:**

- Felmeddelandet "Felaktiga uppgifter. Vänligen testa igen." visas under inloggningsformuläret.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "aa" och angivet lösenord "losenord10".  

---
&nbsp;  
# TC2.3.0 Logga in med fel lösenord genererar felmeddelande

Issue #2 - Användaren ska kunna skapa ett användarkonto och logga in

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren inte loggas in om fel lösenord anges.

**Förutsättningar:**

- Se förutsättningar i TC2.1.0.

**Steg:**

1. Ange användarnamn och felaktigt lösenord.
2. Klicka på "Logga in"-knappen.

**Förväntade resultat:**

- Felmeddelandet "Felaktiga uppgifter. Vänligen testa igen." visas under inloggningsformuläret.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord1".  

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

---
&nbsp;  
# TC4.1.0 Lägga till pussel med endast titel

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan lägga till ett pussel genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren tillbaka till sin profilsida.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 1"

---
&nbsp;  
# TC4.2.0 Lägga till pussel med bild

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #5 - Användaren ska kunna lägga upp egna bilder på pusslet  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan lägga till ett pussel med bild (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Klicka på knappen "Välj fil" (Safari)/ "Bläddra..." (Firefox)/ "Choose file" (Chrome) och välj en bild att lägga till alternativt ta en ny bild med kameran i telefonen
3. Ange en titel med 1-50 tecken i fältet "Titel*"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren tillbaka till sin profilsida.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Bilden som lades till visas i listan. Under bilden på pusslet visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 2"

---
&nbsp;  
# TC4.3.0 Lägga till pussel utan titel genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till ett pussel utan titel.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Klicka på knappen "Välj fil" (Safari)/ "Bläddra..." (Firefox)/ "Choose file" (Chrome) och välj en bild att lägga till alternativt ta en ny bild med kameran i telefonen
3. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Pusslets titel måste anges." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".

---
&nbsp;  
# TC4.4.0 Lägga till pussel med för lång titel genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till ett pussel med en titel längre än 50 tecken.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Klicka på knappen "Välj fil" (Safari)/ "Bläddra..." (Firefox)/ "Choose file" (Chrome) och välj en bild att lägga till alternativt ta en ny bild med kameran i telefonen
4. Ange en titel längre än 50 tecken i fältet "Titel*"
3. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Pusslets titel måste anges." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.5.0 Lägga till pussel med antal bitar

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan lägga till ett pussel med antal bitar angivna (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 2-20 000 i fältet "Antal bitar"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren tillbaka till sin profilsida.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden på pusslet visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas "1000" i grönt, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 3"
- Testet genomfört med angivet antal bitar: 1000

---
&nbsp;  
# TC4.6.0 Lägga till pussel med saknade bitar

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren framgångsrikt kan lägga till ett pussel med antal bitar angivna samt antal saknade bitar (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 2-20 000 i fältet "Antal bitar"
4. Bocka ur checkboxen "Komplett"
5. Ange ett tal som är mindre än antal bitar i fältet "Antal saknade bitar"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren bockar ut checkboxen "Komplett" visas fältet "Antal saknade bitar"
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren tillbaka till sin profilsida.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden på pusslet visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas antalet bitar i grönt, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.


**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 4"
- Testet genomfört med angivet antal bitar: 1000
- Testet genomfört med angivet antal saknade bitar: 1

---
&nbsp;  
# TC4.7.0 Lägga till pussel med fler antal saknade bitar än antal bitar i pusslet genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om antal bitar som saknas är fler än antal bitar i pusslet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 2-20 000 i fältet "Antal bitar"
4. Bocka ur checkboxen "Komplett"
5. Ange ett tal som är större än antalet angivna bitar (punkt 3) i fältet "Antal saknade bitar"
6. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren bockar ut checkboxen "Komplett" visas fältet "Antal saknade bitar"
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Antal saknade bitar kan inte vara fler än antalet bitar." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"
- Testet genomfört med angivet antal bitar: 2
- Testet genomfört med angivet antal saknade bitar: 3

---
&nbsp;  
# TC4.8.0 Lägga till pussel med en pusselbit genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om antal bitar i pusslet är 1.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange "1" i fältet "Antal bitar"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Antal bitar måste vara ett heltal mellan 2 och 20 000." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"
- Testet genomfört med angivet antal bitar: 1

---
&nbsp;  
# TC4.9.0 Lägga till pussel markerat som inkomplett utan saknade bitar genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om antal bitar i pusslet är 1.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 2-20 000 i fältet "Antal bitar"
4. Bocka ur checkboxen "Komplett"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Om pusslet inte är komplett måste antalet saknad bitar anges." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"
- Testet genomfört med angivet antal bitar: 1000

---
&nbsp;  
# TC4.10.0 Lägga till pussel med icke-nummer i "Antal bitar" genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om fältet "Antal bitar" innehåller något annat tecken än siffror.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange 1000a i fältet "Antal bitar"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Det angivna värdet för 'Antal bitar' är inte ett giltigt nummer" ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"

---
&nbsp;  
# TC4.11.0 Lägga till pussel med icke-nummer i "Antal saknade bitar" genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om fältet "Antal saknade bitar" innehåller något annat tecken än siffror.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 2-20 000 i fältet "Antal bitar"
4. Bocka ur checkboxen "Komplett"
5. Ange "1a" i fältet "Antal saknade bitar"
6. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren fyller i fältet "Antal bitar" visas "Komplett" med tillhörande checkbox
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Det angivna värdet för 'Antal saknade bitar' är inte ett giltigt nummer" ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"
- Testet genomfört med angivet antal bitar: 1000

---
&nbsp;  
# TC4.12.0 Lägga till pussel med bredd och höjd

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel med bred och höjd (och titel) genom att utföra relevanta åtgärder i gränssnittet.


**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 1-100 000 i fältet "Bredd"
4. Ange ett tal mellan 1-100 000 i fältet "Höjd"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren tillbaka till sin profilsida.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden på pusslet visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 5"
- Testet genomfört med angiven bredd: 40
- Testet genomfört med angiven höjd: 50

---
&nbsp;  
# TC4.13.0 Lägga till pussel med bredd (utan höjd) genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren endast anger bredd utan höjd.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 1-100 000 i fältet "Bredd"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Om bredd anges måste även höjd anges. Bredden får inte vara större än 100 000." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven bredd: 40

---
&nbsp;  
# TC4.14.0 Lägga till pussel med höjd (utan bredd) genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren endast anger höjd utan bredd.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 1-100 000 i fältet "Höjd"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Om höjd anges måste även bredd anges. Höjden får inte vara större än 100 000." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven höjd: 50

---
&nbsp;  
# TC4.15.0 Lägga till pussel med för stor bredd genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren anger en bredd som är större än 100 000.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange talet "100001" i fältet "Bredd"
4. Ange ett tal mellan 1-100 000 i fältet "Höjd"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Om bredd anges måste även höjd anges. Bredden får inte vara större än 100 000." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven höjd: 50

---
&nbsp;  
# TC4.16.0 Lägga till pussel med för stor höjd genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren anger en höjd som är större än 100 000.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 1-100 000 i fältet "Bredd"
4. Ange talet "100001" i fältet "Höjd"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Om höjd anges måste även bredd anges. Höjden får inte vara större än 100 000." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven bredd: 40

---
&nbsp;  
# TC4.17.0 Lägga till pussel med bredd som innehåller icke-nummer genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren anger en bredd som innehåller icke-nummer.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange "1a" i fältet "Bredd"
4. Ange ett tal mellan 1-100 000 i fältet "Höjd"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Det angivna värdet för 'Bredd' är inte ett giltigt nummer." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven höjd: 50

---
&nbsp;  
# TC4.18.0 Lägga till pussel med höjd som innehåller icke-nummer genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren anger en höjd som innehåller icke-nummer.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett tal mellan 1-100 000 i fältet "Bredd"
4. Ange "1a" i fältet "Höjd"
5. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Det angivna värdet för 'Höjd' är inte ett giltigt nummer." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven bredd: 40

---
&nbsp;  
# TC4.19.0 Lägga till pussel med tillverkare

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel med tillverkare (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en tillverkare med 1-50 tecken i fältet "Tillverkare"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och namnet på tillverkaren i gult.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 6"
- Testet genomfört med angiven tillverkare: "Ravensburger"


---
&nbsp;  
# TC4.20.0 Lägga till pussel med tillverkare med för långt namn genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till en tillverkare med fler än 50 tecken.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en tillverkare med fler än 50 tecken i fältet "Tillverkare"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Tillverkarens namn får inte innehålla fler än 50 tecken." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 7"
- Testet genomfört med angiven tillverkare: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.21.0 Lägga till pussel med "Senast lagt"-datum

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att användaren kan lägga till ett pussel med "Senast lagt"-datum (och titel) genom att utföra relevanta åtgärder i gränssnittet.


**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange ett datum i formatet, antingen via kalendern eller genom att skriva i fältet
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och ett gult streck.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 7"
- Testet genomfört med angivet datum: 2024-05-01
- Fältet korrigerar automatiskt till rätt datumformat, går ej att ange fel format via frontend

---
&nbsp;  
# TC4.22.0 Lägga till pussel med förvaringsplats

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel med angiven tillverkare (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en förvaringsplats med 1-100 tecken i fältet "Förvaras i/på"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och namnet på tillverkaren i gult.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 8"
- Testet genomfört med angiven förvaringsplats: "Kontoret"


---
&nbsp;  
# TC4.23.0 Lägga till pussel med förvaringsplats med för många tecken genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till en förvaringsplats med fler än 100 tecken.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en tillverkare med fler än 100 tecken i fältet "Förvaras i/på"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Namnet på platsen där pusslet förvaras får inte innehålla fler än 100 tecken." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 9"
- Testet genomfört med angiven förvaringsplats: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.24.0 Lägga till pussel med privat anteckning

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel med en privat anteckning (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en privat anteckning med 1-1 000 tecken i fältet "Privat anteckning"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och namnet på tillverkaren i gult.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 9"
- Testet genomfört med angiven privat anteckning: "Min privata anteckning"

---
&nbsp;  
# TC4.25.0 Lägga till pussel med för lång privat anteckning genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till en privat anteckning med fler än 1 000 tecken.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en privat anteckning med fler än 1 000 tecken i fältet "Privat anteckning"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Den privata anteckningen får inte innehålla fler än 1 000 tecken." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 10"
- Testet genomfört med angiven privat anteckning: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.26.0 Lägga till pussel med delad anteckning

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel med en delad anteckning (och titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en delad anteckning med 1-1 000 tecken i fältet "Delad anteckning"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och namnet på tillverkaren i gult.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 10"
- Testet genomfört med angiven delad anteckning: "Min delade anteckning"

---
&nbsp;  
# TC4.27.0 Lägga till pussel med för lång delad anteckning genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till en delad anteckning med fler än 1 000 tecken.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en delad anteckning med fler än 1 000 tecken i fältet "Delad anteckning"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Den delade anteckningen får inte innehålla fler än 1 000 tecken." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 11"
- Testet genomfört med angiven tillverkare: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.28.0 Lägga till pussel som är utlånat

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #6 - Användaren ska kunna ange att ett pussel är utlånat  
Issue #9 - Användaren ska ha en egen profil där den kan se alla sina egna pussel  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan lägga till ett pussel som är utlånat (och har en titel) genom att utföra relevanta åtgärder i gränssnittet.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Bocka i checkboxen "Är utlånat".
4. Ange ett namn på 1-50 tecken i fältet "Utlånat till"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" omdirigeras användaren till profilsidan.
- På profilsidan visas pusslet som det senast tillagda pusslet längst ner i listan med pussel eller ensamt om det inte finns fler pussel. Eftersom ingen bild lades till när pusslet registrerades visas ersättningsbilden som består av vita pusselbitar. Under bilden visas en rad med pusslets titel i blått, med tre blå prickar före titeln och tre blå prickar efter titeln. På raden under titeln visas ett grönt streck, en blå punkt och namnet på tillverkaren i gult. Att pusslet är utlånat syns genom att bilden har ett transparent vitt lager över sig.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 11"
- Testet genomfört med angiven utlånad till: "Jane Doe"

---
&nbsp;  
# TC4.29.0 Lägga till pussel med för många tecken i "Utlånat till" genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till en sträng med fler än 50 tecken i fältet "Utlånat till".

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Ange en sträng med fler än 50 tecken i fältet "Utlånat till"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Namnet på personen som pusslet är utlånat till får inte innehålla fler än 50 tecken." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 12"
- Testet genomfört med angiven utlånat till: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"

---
&nbsp;  
# TC4.30.0 Lägga till pussel utan att ange "Utlånat till" genererar felmeddelande

Issue #3 - I applikationen ska användare kunna spara information om sina pussel som en typ av lagerföring/register över de pussel användaren äger  
Issue #22 - Användaren ska själv kunna lägga till ett nytt pussel i sin profil

**Beskrivning:**
Detta testfall syftar till att verifiera att ett felmeddelande genereras om användaren försöker lägga till ett pussel och har bockat i "Är utlånat", men lämnat fältet "Utlånat till" tomt.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida.

**Steg:**

1. Klicka på ikonen för att lägga till ett pussel, ett plustecken i högra hörnet under headern.
2. Ange en titel med 1-50 tecken i fältet "Titel*"
3. Bocka i checkboxen "Är utlånat"
4. Klicka på knappen "Lägg till pussel"

**Förväntade resultat:**

- När användaren klickar på ikonen för att lägga till pussel omdirigeras användaren till sidan för att lägga till pussel.
- När användaren klickar på knappen "Lägg till pussel" visas felmeddelandet "Namnet på personen som har lånat pusslet måste anges." ovanför knappen.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Testet genomfört med angiven titel: "Pussel 12"

---
&nbsp;  
# TC5.1.0 Ta bort pussel

Issue #15 - Användaren ska kunna ta bort pussel från sina ägda pussel  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan ta bort ett registrerat pussel.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel som syns i listan med pussel.

**Steg:**

1. Klicka på det pussel som ska raderas.
2. Klicka på knappen "Ändra".
3. Klicka på knappen "Radera pussel".

**Förväntade resultat:**

- När användaren klickar på pusslet som ska tas bort omdirigeras användaren till vyn som visar mer information om det enskilda pusslet samt två knappar; "Visa alla pussel" och "Ändra".
- När användaren klickar på knappen "Ändra" omdirigeras användaren till pusselformuläret där det är möjligt att ändra uppgifter om pusslet. Längst ner visas tre knappar; "Spara", "Radera pussel" och "Tillbaka".
- När användaren klickar på knappen "Radera pussel" omdirigeras användaren till sin profilsida och det raderade pusslet är borttaget ur listan med pussel.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på raderat pussel: "Pussel 5"

---
&nbsp;  
# TC6.1.0 Ändra information om pussel

Issue #5 - Användaren ska kunna lägga upp egna bilder på pusslet  
Issue #6 - Användaren ska kunna ange att ett pussel är utlånat  
Issue #16 - Användare ska kunna ändra information om pusslet efter att det har sparats på användarens profil  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan uppdatera information om ett pussel som redan har registrerats.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel som syns i listan med pussel.

**Steg:**

1. Klicka på det pussel där information ska uppdateras.
2. Klicka på knappen "Ändra".
3. Fyll i de fält som ska ändras med ny information.
4. Klicka på "Spara"

**Förväntade resultat:**

- När användaren klickar på pusslet som ska uppdateras omdirigeras användaren till vyn som visar mer information om det enskilda pusslet samt två knappar; "Visa alla pussel" och "Ändra".
- När användaren klickar på knappen "Ändra" omdirigeras användaren till pusselformuläret där det är möjligt att ändra uppgifter om pusslet. Längst ner visas tre knappar; "Spara", "Radera pussel" och "Tillbaka".
- När användaren har fyllt i all önskad information om pusslet och klickar på knappen "Spara" omdirigeras användaren åter till vyn som visar mer information om det enskilda pusslet.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på uppdaterat pussel: "Pussel 7"
- Uppdaterade uppgifter:
  - Tillagd bild
  - Titel: Skidåkning
  - Antal bitar: 1000
  - Antal saknade bitar: 2
  - Bredd: 40
  - Höjd: 30
  - Tillverkare: Schmidt Puzzle
  - Senast lagt: 2024-05-12
  - Förvaras i/på: Garderoben
  - Privat anteckning: Lite dålig kvalitet på bitarna.
  - Delad anteckning: Jättefint motiv!
  - Utlånat till: Ellen

---
&nbsp;  
# TC7.1.0 Filtrera fram utlånade pussel

Issue #8 - Användaren ska kunna sortera och filtrera sina pussel enligt olika egenskaper  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan filtrera fram endast de pussel som är utlånade.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel som syns i listan med pussel.

**Steg:**

1. Klicka på filterikonen, den vänstra av de två ikonerna under headern.
2. Inuti den rödprickiga ramen, klicka på alternativet "Utlånade".
3. Klicka på filterikonen
4. Klicka på filterikonen igen
5. Inuti den rödprickiga ramen, klicka på alternativet "Alla".

**Förväntade resultat:**

- När användaren klickar på filterikonen ska filterfältet visas i form av två filtertyper. Det ena filtret har en rödprickig ram och har tre alternativ; "Alla", "Utlånade" och "Inte utlånade". Det andra filtret har en grönprickig ram med alternativ baserat på de olika antal pusselbitar som sparats i respektive pussel.
- När användaren klickar på "Utlånade" visas endast de utlånade pusslen i listan.
- När användaren klickar på filterikonen försvinner filterfältet, men filtreringen finns kvar.
- När användaren klickar på filterikonen igen visas filterfältet igen.
- När användaren klickar på "Alla" visas alla pussel i listan.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på utlånade pussel: "Skidåkning" och "Pussel 11"

---
&nbsp;  
# TC7.2.0 Filtrera fram icke-utlånade pussel

Issue #8 - Användaren ska kunna sortera och filtrera sina pussel enligt olika egenskaper  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan filtrera fram endast de pussel som inte är utlånade.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel som syns i listan med pussel.

**Steg:**

1. Klicka på filterikonen, den vänstra av de två ikonerna under headern.
2. Inuti den rödprickiga ramen, klicka på alternativet "Inte utlånade".
3. Klicka på filterikonen
4. Klicka på filterikonen igen
5. Inuti den rödprickiga ramen, klicka på alternativet "Alla".

**Förväntade resultat:**

- När användaren klickar på filterikonen ska filterfältet visas i form av två filtertyper. Det ena filtret har en rödprickig ram och har tre alternativ; "Alla", "Utlånade" och "Inte utlånade". Det andra filtret har en grönprickig ram med alternativ baserat på de olika antal pusselbitar som sparats i respektive pussel.
- När användaren klickar på "Inte utlånade" visas endast de pussel som inte är utlånade i listan.
- När användaren klickar på filterikonen försvinner filterfältet, men filtreringen finns kvar.
- När användaren klickar på filterikonen igen visas filterfältet igen.
- När användaren klickar på "Alla" visas alla pussel i listan.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på icke-utlånade pussel:
  - Pussel 1
  - Pussel 2
  - Pussel 3
  - Pussel 4
  - Pussel 6
  - Pussel 8
  - Pussel 9
  - Pussel 10

---
&nbsp;  
# TC7.3.0 Filtrera fram pussel på antal bitar

Issue #8 - Användaren ska kunna sortera och filtrera sina pussel enligt olika egenskaper  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan filtrera fram endast de pussel som har ett visst antal bitar.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel med angivet antal bitar som syns i listan med pussel.

**Steg:**

1. Klicka på filterikonen, den vänstra av de två ikonerna under headern.
2. Inuti den grönprickiga ramen, bocka i ett av de alternativ som visas.
3. Klicka på filterikonen
4. Klicka på filterikonen igen
5. Inuti den grönprickiga ramen, bocka ur det valda alternativet.

**Förväntade resultat:**

- När användaren klickar på filterikonen ska filterfältet visas i form av två filtertyper. Det ena filtret har en rödprickig ram och har tre alternativ; "Alla", "Utlånade" och "Inte utlånade". Det andra filtret har en grönprickig ram med alternativ baserat på de olika antal pusselbitar som sparats i respektive pussel.
- När användaren bockar i ett av alternativen med antal pusselbitar visas endast de pussel som har det antalet pusselbitar registrerat.
- När användaren klickar på filterikonen försvinner filterfältet, men filtreringen finns kvar.
- När användaren klickar på filterikonen igen visas filterfältet igen.
- När användaren bockar ur alternativet visas alla pussel i listan.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på pussel med 1 000 bitar (förbockat alternativ): "Pussel 3" och "Pussel 4"

---
&nbsp;  
# TC7.4.0 Filtrera fram pussel på antal bitar med flera alternativ

Issue #8 - Användaren ska kunna sortera och filtrera sina pussel enligt olika egenskaper  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan filtrera fram endast de pussel som har ett visst antal bitar och ange flera alternativ.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel med angivet antal bitar som syns i listan med pussel. Det måste vara minst två olika antal bitar registrerade hos pusslen som finns i listan.

**Steg:**

1. Klicka på filterikonen, den vänstra av de två ikonerna under headern.
2. Inuti den grönprickiga ramen, bocka i flera av de alternativ som visas.
3. Klicka på filterikonen
4. Klicka på filterikonen igen
5. Inuti den grönprickiga ramen, bocka ur de valda alternativen.

**Förväntade resultat:**

- När användaren klickar på filterikonen ska filterfältet visas i form av två filtertyper. Det ena filtret har en rödprickig ram och har tre alternativ; "Alla", "Utlånade" och "Inte utlånade". Det andra filtret har en grönprickig ram med alternativ baserat på de olika antal pusselbitar som sparats i respektive pussel.
- När användaren bockar i ett av alternativen med antal pusselbitar visas endast de pussel som har det antalet pusselbitar registrerat. När användaren bockar i ytterligare ett alternativ visas även de pussel som har det andra alternativet av antalet pusselbitar registrerat i listan.
- När användaren klickar på filterikonen försvinner filterfältet, men filtreringen finns kvar.
- När användaren klickar på filterikonen igen visas filterfältet igen.
- När användaren bockar ur alternativen visas alla pussel i listan.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på pussel med 500 och 1 000 bitar (förbockade alternativ): "Pussel 3", "Pussel 4" och "Skidåkning"

---
&nbsp;  
# TC7.5.0 Filtrera fram utlånade pussel på antal bitar med flera alternativ

Issue #8 - Användaren ska kunna sortera och filtrera sina pussel enligt olika egenskaper  

**Beskrivning:**
Detta testfall syftar till att verifiera att användaren kan filtrera fram endast de pussel som har ett visst antal bitar och ange flera alternativ samt filtrera fram vilka av dessa som är utlånade samtidigt.

**Förutsättningar:**

- Användaren är inloggad och ser sin profilsida. Användaren har registrerat ett eller flera pussel med angivet antal bitar som syns i listan med pussel. Det måste vara minst två olika antal bitar registrerade hos pusslen som finns i listan samt minst ett av dessa vara utlånat.

**Steg:**

1. Klicka på filterikonen, den vänstra av de två ikonerna under headern.
2. Inuti den grönprickiga ramen, bocka i flera av de alternativ som visas.
3. Inuti den rödprickiga ramen, klicka på alternativet "Utlånade".
4. Klicka på filterikonen
5. Klicka på filterikonen igen
6. Inuti den grönprickiga ramen, bocka ur de valda alternativen.
7. Inuti den rödprickiga ramen, klicka på alternativet "Alla".

**Förväntade resultat:**

- När användaren klickar på filterikonen ska filterfältet visas i form av två filtertyper. Det ena filtret har en rödprickig ram och har tre alternativ; "Alla", "Utlånade" och "Inte utlånade". Det andra filtret har en grönprickig ram med alternativ baserat på de olika antal pusselbitar som sparats i respektive pussel.
- När användaren bockar i ett av alternativen med antal pusselbitar visas endast de pussel som har det antalet pusselbitar registrerat. När användaren bockar i ytterligare ett alternativ visas även de pussel som har det andra alternativet av antalet pusselbitar registrerat i listan.
- När användaren klickar på "Utlånade" visas endast de pussel som är utlånade med det antal pusselbitar som har valts i steget innan.
- När användaren klickar på filterikonen försvinner filterfältet, men filtreringen finns kvar.
- När användaren klickar på filterikonen igen visas filterfältet igen.
- När användaren bockar ur alternativen och klickar på "Alla" visas alla pussel i listan.

**Testresultat:**

- ✅ Test lyckat.

**Kommentarer:**

- Testet genomfört med angivet användarnamn "a" och angivet lösenord "losenord10".
- Titel på pussel med 500 och 1 000 bitar (förbockade alternativ) som är utlånade: "Skidåkning"
