# JAMS Studio — Cellular Legends (Team G021)

> **Kies je klasse, red de cel en leer terwijl je speelt.**  
> Een browsergebaseerde educatieve co-op RPG (1–4 spelers) waarin leerlingen complexe biologische processen op celniveau ontdekken en oefenen.

### 🔗 Belangrijke Links
* 🎮 **Speel direct in je browser (Verbeterde versie):** [Cellular Legends via Render](https://cellular-legends.onrender.com/) *(Let op: eerste keer laden duurt 30–60 sec i.v.m. Render Free)*
* 🌐 **Onze studiowebsite (geüpdatet):** [JAMS Studio Website](https://sembodewes.github.io/JAMS-studios/) *(bijgewerkt met directe Render-demolink, opstarttijd-uitleg en zonder volledige achternamen)*
* 📁 **Game Repository (Backend & Gamecode):** [Michael-fioretti/cellular-legends](https://github.com/Michael-fioretti/cellular-legends)

---

## 📋 Over het project
**JAMS Studio** is ontstaan vanuit het idee dat leren niet saai hoeft te zijn. Wij creëren interactieve en educatieve ervaringen waarmee spelers spelenderwijs de wetenschap ontdekken.

In onze game **Cellular Legends** verweven we lesstof uit de biologie (havo/vwo) met echte RPG-mechanieken zoals co-op, unieke klassen, d20-gevechten, een ingebouwde **Biologiecodex** en crafting. Zo maken we complexe processen op celniveau tastbaar en leuk om samen met 1 tot 4 spelers te ontdekken.

### 💰 Verdienmodel
Om de onderzoeksvraag *"Hoe verdien je geld met informatica?"* te beantwoorden, kiest JAMS Studio voor een **advertentie- en sponsormodel**:
* **Gratis toegankelijk voor leerlingen en docenten:** Door inkomsten te halen uit advertenties blijft *Cellular Legends* zonder installatie of betaalmuur speelbaar in de klas.
* **In-game & website-reclames:** Advertentiebanners op de studiowebsite en korte sponsorberichten op natuurlijke rustmomenten in de game (na een stage of bij het ATP-rustgebied), zonder dat dit gevechten onderbreekt.
* **Educatieve sponsoring & klaslicenties:** Educatieve uitgeverijen of onderwijsplatforms kunnen hun leermateriaal promoten binnen onze omgeving, en scholen kunnen kiezen voor een advertentievrije licentie.

---

## 🚀 Game starten & Samen spelen (Multiplayer)

Voor de **Squad Multiplayer** draait een Node.js-server (`server.cjs`) met SQLite-database op de achtergrond. Omdat wij de gratis versie van Render gebruiken, gaat deze server bij inactiviteit in slaapstand. Zodra de host de link opent, wordt de server automatisch wakker (**dit duurt de eerste keer 30 tot 60 seconden**).

**Hoe speel je samen?**
1. **Host een game:** Eén speler (de host) opent [https://cellular-legends.onrender.com/](https://cellular-legends.onrender.com/) en klikt op **Maak een squad**.
2. **Deel de invite-link:** De host kopieert de gegenereerde **invite-link** en stuurt deze door naar maximaal 3 teamgenoten.
3. **Join de squad:** Teamgenoten openen de invite-link in hun browser, vullen hun naam in en klikken op **Deelnemen**.
4. **Kies je klasse:** Zorg dat iedere speler een unieke biologische klasse kiest voordat de host het gevecht start.

---

## 🧪 Zelf testen (Stappenplan voor beoordelaars)

Met onderstaande stappen kun je de belangrijkste functies en de winkellogica direct zelf testen in de live demo:
1. **Starten:** Open [https://cellular-legends.onrender.com/](https://cellular-legends.onrender.com/) en kies **Solo** (opslag via `localStorage`) of **Maak een squad** (opslag in SQLite op de server). Kies een klasse (bijv. *Macrofaag*).
2. **Biologiecodex & Quiz:** Open tijdens het spel de **Biologiecodex** om uitleg over celorganellen te bekijken. Start een gevecht, gooi een d20 voor initiative en beantwoord de biologievraag binnen **15 seconden** om je aanval te versterken.
3. **Winkel testen (Gewone situatie — saldo 100 munten):** Open de **Market** (ingedeeld per uitrustingsslot met klasse-aanbevelingen). Je begint met **100 munten**. Koop het **Membraanpantser (50 munten)** → je saldo verandert naar **50 munten** en het pantser verschijnt in je inventory.
4. **Winkel testen (Lastige situatie — onvoldoende saldo):** Probeer met je resterende **50 munten** (of bij 20 munten) een duurder item te kopen → de koopknop is geblokkeerd en er worden geen munten afgeschreven.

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
* **Solo & Squad Multiplayer (1–4 spelers):** Speel alleen of samen op een gedeeld slagveld door 24 stages en boss-gevechten, inclusief automatische overdracht van de hostrol als de host wegvalt.
* **Combat, Targeting & Revive:** Turn-based gevechten met **d20-initiative**, duidelijke HP- en ATP/Mana-balken, automatische doelwitselectie bij één vijand, AOE-aanvallen op meerdere vijanden en de mogelijkheid om teamgenoten te **reviven voor 30 coins** (met servervalidatie).
* **Biologiecodex & 15-seconden Quiz:** Raadpleeg tijdens je expeditie de **Biologiecodex** over macrofagen, enzymen, ribosomen en chromosomen, en beantwoord binnen 15 seconden biologievragen voor bonuskracht.
* **Market, Inventory, Quests & Crafting:** Verzamel coins en grondstoffen, voltooi quests en bezoek het ATP-rustgebied. De **Market** is ingedeeld per uitrustingsslot met klasse-aanbevelingen en een live **character- en equipment-preview**.
* **Instellingen & Toegankelijkheid:** Via het **Settings-menu** wissel je tussen **Dark mode en Light mode**, regel je het volume (0–100% of mute) en activeer je **Minder animaties**.

---

## 👥 Het Team — J.A.M.S. (Team G021)

| Voornaam | Rol | GitHub-gebruikersnaam | Verantwoordelijkheden (SE 2) |
| :--- | :--- | :--- | :--- |
| Sem | Manager | [@SemBodewes](https://github.com/SemBodewes) | Knelpunt (A), integratie (E, faseverantw.), eindcontrole (L), samenwerking (P), planning & `README.md` |
| Adam | Chef Marketing | [@Kaksoie](https://github.com/Kaksoie) | Klantvraag & ontwerp (D, faseverantw.), gebruikersproef (G), klantwaarde (J), klantkeuze (O) & `index.html` (studiowebsite) |
| Michael | Chef Product | [@Michael-fioretti](https://github.com/Michael-fioretti) | Functieontwerp (B), eerste versie (F), verbetering (I, faseverantw.), regel uitleggen (N), backend/gamecode & Render |
| Jurre | Chef Kwaliteit | [@Ukkepuk20000](https://github.com/Ukkepuk20000) | Testplan (C), eerste tests (H), hertests (K), uitleg (M, faseverantw.) & geautomatiseerde tests in de game-repository |

---

## 📅 SE 2 Planning & Huidige Status

> 📍 **Huidige stap:** **Fase 1 t/m 3 afgerond & ingeleverd** *(studiowebsite geüpdatet; G, J en M afgerond)* — nu afronding **Fase 4 (Mondeling)** *(10 t/m 17 december)*.

| Fase | Status | Deadline | Manager (@SemBodewes) | Product (@Michael-fioretti) | Kwaliteit (@Ukkepuk20000) | Marketing (@Kaksoie) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1. Kies en ontwerp** | ✅ **Afgerond** | **1 december** | ✅ A: Knelpunt | ✅ B: Functieontwerp | ✅ C: Testplan | ✅ **D: Klantvraag & ontwerp** *(faseverantw.)* |
| **2. Bouw en test** | ✅ **Afgerond** | **4 december** | ✅ **E: Integratie** *(faseverantw.)* | ✅ F: Eerste versie | ✅ H: Eerste tests | ✅ G: Gebruikersproef |
| **3. Leg het werk vast** | ✅ **Afgerond** | **9 december (16:00)** | ✅ L: Eindcontrole | ✅ **I: Verbetering** *(faseverantw.)* | ✅ K: Hertests | ✅ J: Klantwaarde |
| **4. Mondeling** | 🟡 **Bezig** | **10 t/m 17 december** | ✅ P: Samenwerking | ✅ N: Regel uitleggen | ✅ **M: Test uitleggen** *(faseverantw.)* | ✅ O: Klantkeuze |

---

## 🛠️ Bestandsstructuur & Techniek
Het project is verdeeld over twee repositories:
1. **`SemBodewes/JAMS-studios` (Project, Website & Issues):** Bevat de teamdocumentatie, GitHub Issues en de studiowebsite (`index.html`, `app.js` en media). De geautomatiseerde Node.js-tests staan niet in deze repository maar in `Michael-fioretti/cellular-legends/tests/`.
2. **`Michael-fioretti/cellular-legends` (Live Game & Backend):** Bevat de volledige game en servercode (commit `f0a3781`, 37/37 geautomatiseerde tests geslaagd).
   * **`server.cjs`:** [Node.js-server](https://github.com/Michael-fioretti/cellular-legends/blob/main/server.cjs) die multiplayer-squads, winkelaankopen en revives valideert en opslaat in de SQLite-database (tabel `squads`, opgeslagen als JSON-record per squad).
   * **Installatie:** [package.json](https://github.com/Michael-fioretti/cellular-legends/blob/main/package.json) vereist Node.js 24 of hoger. Voer in de game-repository `npm install` uit en daarna `npm start` om de server te starten.
   * **Automatische tests:** Voer `npm test` uit. De tests staan in [tests/](https://github.com/Michael-fioretti/cellular-legends/tree/main/tests): [combat](https://github.com/Michael-fioretti/cellular-legends/blob/main/tests/combat.test.cjs), [economy](https://github.com/Michael-fioretti/cellular-legends/blob/main/tests/economy.test.cjs) en [multiplayer](https://github.com/Michael-fioretti/cellular-legends/blob/main/tests/multiplayer.test.cjs). De eerder gerapporteerde 37/37-tests horen bij gamecommit [f0a3781](https://github.com/Michael-fioretti/cellular-legends/commit/f0a3781e18a81a4da0ca444a8538eae2ef6b89e7).
   * **Client-side (`localStorage`):** Bewaart solo-voortgang en toegankelijkheidsinstellingen (thema, volume, animaties).

---

# Cellular Legends

## Klantwens
Onze klant is een **biologiedocent op de middelbare school (havo/vwo)** die merkt dat leerlingen celbiologie en de werking van celorganellen (macrofagen, enzymen, ribosomen en chromosomen) uit een tekstboek vaak abstract en saai vinden.

**Wat wil de klant kunnen doen?**
* **Gratis en direct in de browser spelen:** Leerlingen en docenten willen de game zonder installatie of betaalmuur kunnen opstarten op hun laptop tijdens de les of thuis *(mogelijk gemaakt door ons advertentiemodel)*.
* **Zelfstandig lesstof opzoeken en oefenen:** Via de ingebouwde **Biologiecodex** kunnen leerlingen direct informatie over celorganellen raadplegen, en door binnen 15 seconden biologievragen goed te beantwoorden versterken ze hun aanvallen.
* **Samenwerken in groepjes (co-op):** De docent wil dat leerlingen in kleine squads (1–4 spelers) kunnen samenwerken waarbij elke leerling een eigen biologische rol/klasse kiest om samen stages en eindbazen te verslaan.

## Hoofdissues
- [D) Klantvraag en ontwerp](https://github.com/SemBodewes/JAMS-studios/issues/8)
- [E) Bouw en eerste tests](https://github.com/SemBodewes/JAMS-studios/issues/9) 
- [I) Verbetering en hertests](https://github.com/SemBodewes/JAMS-studios/issues/11) 
- [M) Uitleg en samenwerking](https://github.com/SemBodewes/JAMS-studios/issues/12) 

## Zo gebruik je het
1. **Start de game:** Open [https://cellular-legends.onrender.com/](https://cellular-legends.onrender.com/) in je browser *(eerste keer laden kan 30–60 seconden duren omdat de gratis Render-server opstart)*.
2. **Instellingen (optioneel):** Open het **Settings-menu** voor Dark/Light mode, geluidsniveau of minder animaties.
3. **Solo of Multiplayer:** Speel alleen, of klik op **Maak een squad** en deel de gegenereerde **invite-link** met maximaal 3 teamgenoten.
4. **Kies je cel-klasse & speel:** Kies elk een unieke klasse (Macrofaag, Enzym, Ribosoom of Chromosoom), raadpleeg de **Biologiecodex**, beantwoord biologievragen voor sterkere aanvallen en gebruik je startmunten (100 coins) in de **Market** of om teamgenoten te reviven.

## Code en demo
- [Broncode (Project, Website & Issues)](https://github.com/SemBodewes/JAMS-studios)
- [Broncode (Game Backend & Server)](https://github.com/Michael-fioretti/cellular-legends)
- [Open de demo (Live Game via Render)](https://cellular-legends.onrender.com/)
- [Open de studiowebsite — geüpdatet (GitHub Pages)](https://sembodewes.github.io/JAMS-studios/)


## SE2-bewijs: rolbijdragen en tests

De rolbijdragen zijn per hoofdissue terug te vinden:
- **D — klantvraag en ontwerp:** [issue #8](https://github.com/SemBodewes/JAMS-studios/issues/8), inclusief [B: vergelijking van twee haalbare oplossingen](https://github.com/SemBodewes/JAMS-studios/issues/8#issuecomment-7546192462) en [J: klantwaarde, verdienmodel en aannames](https://github.com/SemBodewes/JAMS-studios/issues/8#issuecomment-7554949792).
- **E — eerste versie en tests:** [issue #9](https://github.com/SemBodewes/JAMS-studios/issues/9), inclusief [F: eerste versie (bronbestand)](https://github.com/SemBodewes/JAMS-studios/issues/9#issuecomment-7378670845) en [H: eerste tests](https://github.com/SemBodewes/JAMS-studios/issues/9#issuecomment-7554948659).
- **I — verbeterde versie en hertests:** [issue #11](https://github.com/SemBodewes/JAMS-studios/issues/11), inclusief [K: vergelijking van H en K en backendtestbewijs](https://github.com/SemBodewes/JAMS-studios/issues/11#issuecomment-7546287181).
- **M — mondelinge uitleg en samenwerking:** [issue #12](https://github.com/SemBodewes/JAMS-studios/issues/12).

**Let op over de demo's:** de verbeterde versie is direct te openen via [de live game](https://cellular-legends.onrender.com/). De eerste versie F is momenteel als HTML-bestand aan issue #9 toegevoegd; dat is bronbestand/bewijs, geen afzonderlijke gehoste demolink. Voor een echte vergelijking in de browser moet F nog apart worden gepubliceerd.
