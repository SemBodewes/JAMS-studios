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
*(Dit onderdeel wordt momenteel binnen het team besproken en zal in een latere update worden toegevoegd, als antwoord op de onderzoeksvraag "Hoe verdien je geld met informatica?").*

---

## 🚀 Multiplayer starten via Render (Instructies)

Voor de **Squad Multiplayer** is een actieve backend-server nodig om beurten te synchroniseren en lobby's te maken. Omdat we de gratis versie van Render gebruiken, kan de server in slaapstand staan. Volg dit stappenplan:

1. **Ga naar Render:** Open [Render](https://dashboard.render.com/) en log in.
2. **Open de webservice:** Klik op de webservice van **Cellular Legends** (gekoppeld aan de repository van `@Michael-fioretti`).
3. **Controleer de serverstatus:** Wacht tot de status op **Live** staat (dit duurt 30-60 sec als hij in slaapstand stond).
4. **Start de game:** Klik op de `.onrender.com`-URL (`https://cellular-legends.onrender.com/`).
5. **Speel samen:** Klik in-game op **Maak een squad** en deel de invite-link met max. 3 andere spelers.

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
