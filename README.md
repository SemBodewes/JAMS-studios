# JAMS Studio — Cellular Legends

> **Kies je klasse, red de cel en leer terwijl je speelt.**  
> Een browsergebaseerde co-op RPG (1–4 spelers) waarin je complexe biologische processen op celniveau ontdekt en speelt.

### 🔗 Belangrijke Links
* 🎮 **Speel direct in je browser:** [Cellular Legends via Render](https://cellular-legends.onrender.com/) *(Zie stappenplan hieronder)*
* 🌐 **Onze studiowebsite:** [JAMS Studio Website](https://sembodewes.github.io/JAMS-studios/)
* 📁 **Game Repository (Code):** [Michael-fioretti/cellular-legends](https://github.com/Michael-fioretti/cellular-legends)

---

## 📋 Over het project
**JAMS Studio** is ontstaan vanuit het idee dat leren niet saai hoeft te zijn. Wij creëren interactieve en educatieve ervaringen waarmee spelers spelenderwijs de wetenschap ontdekken. 

In onze game **Cellular Legends** verweven we lesstof uit de biologie met echte RPG-mechanieken zoals co-op, unieke klassen, d20-gevechten en crafting. Zo maken we complexe processen op celniveau tastbaar en leuk om samen met tot wel 4 spelers te ontdekken.

### 💰 Verdienmodel
Om de onderzoeksvraag *"Hoe verdien je geld met informatica?"* te beantwoorden, kiest JAMS Studio voor een **advertentiemodel (reclames)**:
* **Gratis toegankelijk voor iedereen:** Door inkomsten te halen uit advertenties blijft *Cellular Legends* helemaal gratis te spelen voor leerlingen en docenten.
* **In-game & website-reclames:** We genereren inkomsten via advertentiebanners op de studiowebsite en korte reclames op natuurlijke rustmomenten in de game (zoals na het voltooien van een stage of bij de ATP-bron), zonder dat dit het gevecht onderbreekt.
* **Educatieve sponsoring:** Daarnaast kunnen educatieve uitgeverijen of studieplatforms tegen betaling hun leermateriaal promoten binnen onze omgeving.

---

## 🚀 Game starten & Samen spelen (Multiplayer)

Voor de **Squad Multiplayer** draait er een Node.js-server met SQLite-database op de achtergrond. Omdat we de gratis versie van Render gebruiken, kan deze server in slaapstand staan. Zodra de host de link opent, wordt de server automatisch wakker. **Let op:** hierdoor kan het de allereerste keer 30 tot 60 seconden duren voordat de game laadt.

**Hoe speel je samen?**
1. **Host een game:** Eén speler (de host) gaat naar [https://cellular-legends.onrender.com/](https://cellular-legends.onrender.com/) en klikt op **Maak een squad**.
2. **Deel de invite-link:** De host kopieert de gegenereerde **invite-link** en stuurt deze door naar de rest van het team (max. 3 andere spelers). *(Let op: gebruik direct de link om mee te doen; losse lobby-codes werken op dit moment niet).*
3. **Join de squad:** De andere spelers openen de invite-link in hun browser, vullen hun naam in en klikken op **Deelnemen**.
4. **Kies je klasse:** Zorg dat iedere speler een unieke rol kiest voordat de host het gevecht in de cel start!

---

## 🧬 De 4 Cel-Klassen
In **Cellular Legends** kiest elke speler een unieke biologische rol. In een multiplayer-squad mag elke klasse maar één keer gekozen worden:

| Klasse | Rol | Celvitaalheid | ATP (Mana) | Specialiteit & Functie |
| :--- | :--- | :---: | :---: | :--- |
| **De Macrofaag** | Tank | 160 | 80 | Witte bloedcel. Trekt aanvallen aan en vangt minder schade op. |
| **Het Enzym** | Mage | 90 | 120 | Katalyseert reacties. Zeer hoge schade en sterke AOE-spells. |
| **Het Ribosoom** | Healer | 110 | 140 | De eiwitfabriek. Genereert ATP en healt teamleden. |
| **Het Chromosoom** | DPS | 100 | 100 | Drager van DNA. Krachtige basisaanvallen en hoge schade. |

---

## 🎮 Spelmechanieken
* **Solo & Squad Multiplayer (1–4 spelers):** Speel alleen of samen op een gedeeld slagveld door 24 stages en boss-gevechten.
* **Combat, Targeting & Revive:** Turn-based gevechten met **d20-initiative**, duidelijke HP- en ATP/Mana-balken voor zowel spelers als vijanden, automatische doelwitselectie als er maar één vijand is, AOE-aanvallen die meerdere vijanden raken, en de mogelijkheid om teamgenoten te **reviven voor 30 coins** (met servervalidatie).
* **Biologie-vragen & Combat-instructies:** Versterk je aanvallen door vragen te beantwoorden over cellen en enzymen, ondersteund door duidelijke combat-instructies in het spel.
* **Inventory, Shop, Quests & Crafting:** Verzamel coins, voltooi quests, kies je route en bezoek het ATP-rustgebied. In de vernieuwde **Shop** en **Stofwisseling Inventaris** vind je overzichtelijke categorieën en een live **character- en equipment-preview**.
* **Instellingen & Toegankelijkheid:** Via het **Settings-menu** schakel je tussen **Dark mode en Light mode**, stel je het volume in (0–100% of audio aan/uit) en kun je kiezen voor **Minder animaties**. Alle voorkeuren worden automatisch opgeslagen in de browser (`localStorage`).

---

## 👥 Het Team — J.A.M.S.

| Naam                   | Rol            | GitHub-gebruikersnaam | Verantwoordelijkheden (SE 2) |
| :--------------------- | :------------- | :-------------------- | :--------------------------- |
| Sem Bodewes            | Manager        | @SemBodewes           | Knelpunt, integratie (faseverantwoordelijke), eindcontrole, planning & `README.md` |
| Adam Mul               | Chef Marketing | @Kaksoie              | Klantvraag & ontwerp (faseverantwoordelijke), gebruikersproef, klantwaarde & `index.html` |
| Michael van der Leeden | Chef Product   | @Michael-fioretti     | Functieontwerp, eerste versie, verbetering (faseverantwoordelijke), `app.js` & Render-repo |
| Jurre Stoop            | Chef Kwaliteit | @Ukkepuk20000         | Testplan, eerste tests, hertests, uitleg (faseverantwoordelijke) & `tests.js` |

---

## 📅 SE 2 Planning & Huidige Status

> 📍 **Huidige stap:** Uitvoering **Fase 4 (Mondeling)** *(10 t/m 17 december)* & afronding laatste openstaande marketing-onderdelen uit **Fase 2 & 3**.  
> * **Afgerond:** ✅ Volledige Fase 1 (**A**, **B**, **C**, **D**), uit Fase 2: ✅ **E (Integratie)**, ✅ **F (Eerste versie)**, ✅ **H (Eerste tests)**, en uit Fase 3: ✅ **I (Verbetering)**, ✅ **K (Hertests)** en ✅ **L (Eindcontrole)**.  
> * **Actieve issues (Fase 4 — Mondeling):** 🔄 **M (Test uitleggen)** door Kwaliteit (`@Ukkepuk20000`, faseverantwoordelijke & hoofdissue), 🔄 **N (Regel uitleggen)** door Product (`@Michael-fioretti`), 🔄 **O (Klantkeuze)** door Marketing (`@Kaksoie`) en 🔄 **P (Samenwerking)** door Manager (`@SemBodewes`).  
> * **Nog openstaand van Marketing:** 🔄 **G (Gebruikersproef)** en 🔄 **J (Klantwaarde)** door Marketing (`@Kaksoie`).

| Fase | Status | Deadline | Manager (@SemBodewes) | Product (@Michael-fioretti) | Kwaliteit (@Ukkepuk20000) | Marketing (@Kaksoie) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1. Kies en ontwerp** | ✅ **Afgerond** | **1 december** | ✅ A: Knelpunt | ✅ B: Functieontwerp | ✅ C: Testplan | ✅ **D: Klantvraag & ontwerp** *(faseverantw.)* |
| **2. Bouw en test** | 🟡 **Afronding** | **4 december** | ✅ **E: Integratie** *(faseverantw.)* | ✅ F: Eerste versie | ✅ H: Eerste tests | 🔄 G: Gebruikersproef |
| **3. Leg het werk vast** | 🟡 **Afronding** | **9 december (16:00)** | ✅ L: Eindcontrole | ✅ **I: Verbetering** *(faseverantw.)* | ✅ K: Hertests | 🔄 J: Klantwaarde |
| **4. Mondeling** | 🟡 **Bezig** | **10 t/m 17 december** | 🔄 P: Samenwerking | 🔄 N: Regel uitleggen | 🔄 **M: Test uitleggen** *(faseverantw.)* | 🔄 O: Klantkeuze |

---

## 🛠️ Bestandsstructuur & Werkwijze
Het project is verdeeld over twee repositories om de documentatie/website en de live game-servers overzichtelijk te scheiden. Wijzigingen op de `main`-branch van de game-repository worden automatisch gedeployed naar Render, waar een **Node.js-server met SQLite** de multiplayer-squads en spelvalidatie afhandelt. Alle voortgang en fase-opdrachten worden bijgehouden via **GitHub Issues** in deze hoofd-repository.

**Belangrijke bestanden in deze repository:**
* `README.md` *(Manager — `@SemBodewes`)* — Projectoverzicht, klantwens, speluitleg, verdienmodel en SE 2 planning.
* `index.html` *(Chef Marketing — `@Kaksoie`)* — De live studiowebsite en landingspagina.
* `app.js` *(Chef Product — `@Michael-fioretti`)* — De interactieve JavaScript-functionaliteiten.
* `tests.js` *(Chef Kwaliteit — `@Ukkepuk20000`)* — Testscripts en kwaliteitscontroles.

---

# Cellular Legends

## Klantwens
Onze klant is een **biologiedocent op de middelbare school (havo/vwo)** die merkt dat leerlingen celbiologie en de werking van celorganellen (zoals macrofagen, enzymen, ribosomen en chromosomen) uit een tekstboek vaak abstract en saai vinden.

**Wat wil de klant kunnen doen?**
* **Gratis en direct in de browser spelen:** Leerlingen en docenten willen de game zonder installatie of betaalmuur kunnen opstarten op hun laptop tijdens de les of thuis *(mogelijk gemaakt door ons advertentiemodel)*.
* **Actief lesstof oefenen tijdens het gamen:** De klant wil dat leerlingen spelenderwijs biologievragen beantwoorden om hun aanvallen in het spel te versterken, zodat kennis direct beloond wordt.
* **Samenwerken in groepjes (co-op):** De docent wil dat leerlingen in kleine squads (1–4 spelers) kunnen samenwerken waarbij elke leerling een eigen biologische rol/klasse kiest om samen stages en eindbazen te verslaan.

## Hoofdissues
- [D) Klantvraag en ontwerp](https://github.com/SemBodewes/JAMS-studios/issues/8)
- [E) Bouw en eerste tests](https://github.com/SemBodewes/JAMS-studios/issues/9)
- [I) Verbetering en hertests](https://github.com/SemBodewes/JAMS-studios/issues/11)
- [M) Uitleg en samenwerking](https://github.com/SemBodewes/JAMS-studios/issues/12)

## Zo gebruik je het
1. **Start de game:** Open [https://cellular-legends.onrender.com/](https://cellular-legends.onrender.com/) in je browser *(de allereerste keer laden kan 30–60 seconden duren omdat de gratis Render-server dan opstart)*.
2. **Pas je instellingen aan (optioneel):** Open het **Settings-menu** voor Dark/Light mode, geluidsniveau of minder animaties.
3. **Solo of Multiplayer:** Kies om alleen te spelen, of klik op **Maak een squad** en deel de gegenereerde **invite-link** met maximaal 3 teamgenoten.
4. **Kies je cel-klasse & speel:** Kies elk een unieke klasse (Macrofaag, Enzym, Ribosoom of Chromosoom), gooi een d20 voor de beurtvolgorde, beantwoord biologievragen voor sterkere aanvallen en gebruik je coins in de shop of om teamgenoten te reviven.

## Code en demo
- [Broncode (Project, Website & Issues)](https://github.com/SemBodewes/JAMS-studios)
- [Broncode (Game Backend & Server)](https://github.com/Michael-fioretti/cellular-legends)
- [Open de demo (Live Game via Render)](https://cellular-legends.onrender.com/)
- [Open de studiowebsite (GitHub Pages)](https://sembodewes.github.io/JAMS-studios/)
