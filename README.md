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

Voor de **Squad Multiplayer** draait er een server op de achtergrond. Omdat we de gratis versie van Render gebruiken, kan deze server in slaapstand staan. Zodra de host de link opent, wordt de server automatisch wakker. **Let op:** hierdoor kan het de allereerste keer 30 tot 60 seconden duren voordat de game laadt.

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
* **Solo & Squad Multiplayer (1–4 spelers):** Speel alleen of met vrienden.
* **24 Stages & Boss-gevechten:** Vecht je door 24 stages in de cel.
* **d20 Initiative & Turn-based:** Bij de start gooit iedereen een d20 voor de beurtvolgorde.
* **Biologie-vragen:** Versterk je aanvallen door vragen te beantwoorden over cellen en enzymen. Fout antwoord? Dat kost je actie.
* **Crafting & Routes:** Kies je route, verzamel drops en craft armor via je *Stofwisseling Inventaris*.

---

## 👥 Het Team — J.A.M.S.
| Naam                   | Rol            | GitHub-gebruikersnaam |
| :--------------------- | :------------- | :-------------------- |
| Sem Bodewes            | Manager        | @SemBodewes           |
| Adam Mul               | Chef Marketing | @Kaksoie              |
| Jurre Stoop            | Chef Product   | @Ukkepuk20000         |
| Michael van der Leeden | Chef Kwaliteit | @Michael-fioretti     |

### Verantwoordelijkheden
* **Manager (@SemBodewes):** Planning bewaken, project-repo beheren, GitHub-issues bijhouden en mijlpalen inleveren.
* **Chef Marketing (@Kaksoie):** Ontwikkelen van `index.html`, huisstijl, doelgroep en eindpresentatie.
* **Chef Product (@Ukkepuk20000):** Programmeren van functionaliteiten (`app.js`), ontwerpen van game-mechanieken en stages.
* **Chef Kwaliteit (@Michael-fioretti):** Schrijven van testen (`tests.js`), playtesten van de game en beheer van de Render-game-repository.

---

## 🛠️ Bestandsstructuur & Werkwijze
Het project is verdeeld over twee repositories om de documentatie en live game-servers overzichtelijk te scheiden. Wij houden onze taken bij via **GitHub Issues** in deze hoofd-repo. 

**Belangrijke bestanden voor de SE-opdracht in deze repository:**
* `README.md` (Verantwoordelijkheid: Manager) - Projectoverzicht en teaminformatie.
* `index.html` (Verantwoordelijkheid: Chef Marketing) - De live website/landingspagina.
* `app.js` (Verantwoordelijkheid: Chef Product) - De interactieve JavaScript-functies.
* `tests.js` (Verantwoordelijkheid: Chef Kwaliteit) - Testscripts voor kwaliteitscontrole.
