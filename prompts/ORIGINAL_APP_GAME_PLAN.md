# App- och spelplanen

Nov 5, 2026 · @Abdurrahman

## Läget just nu (27 november 2026)

Ett projekt är nästan klart och ett är på gång: Elfönstret väntar på Googles testperiod, och under tiden byggs Flowenia.

| Projekt | Status | Nästa steg |
| --- | --- | --- |
| Elfönstret (elpris-appen) | Steg 1–6 av 8 klara. Slutet test inskickat till Google Play. Premium: 22 kr/mån eller 179 kr/år. App-id se.elfonstret.app. [Butikstexter och integritetspolicy](https://claude.ai/artifact/DzFCk2KGyivQ14D4TJugzo) | 12 testare klara (27 nov). Nu 14 dagars test, sedan publicering. EAS Workflows kopplas till GitHub för automatiska uppdateringar. Näringsidkarstatus i Play Console när firman finns. |
| Flowenia (ADHD-planeraren) | Punkt 11 klar (Plus-grunden). Alla Plus-funktioner byggs innan appen skickas till Googles test. App-id com.ahcore.flowenia, ikon vald. | Punkt 12: rutiner och mallar. Koppla Expo/EAS till GitHub. |
| Gymappen | Webbversion finns. Ombyggnaden är inte påbörjad. | Enligt arbetsordningen. |
| Företaget | Enskild firma inskickad till Skatteverket 23 nov, start 1 dec 2026, med F-skatt och moms. Blir AB senare. Långsiktigt mål: AH Group som moderbolag. | Vänta på beslut från Skatteverket. |

Alla appprojekt ligger i C:\\Users\\abbe9\\appar.

## Studion: AH Core

Alla appar och spel släpps under utvecklarnamnet **AH Core** ("kärnan i allt"). AH står för Abdürrahman Hamurcu. Loggan: neonfärgat AH i en hexagon med ett svep och en stjärna.

- [ ] Kolla att AH Core är ledigt i Google Play och App Store
- [ ] Kolla webbadress (t.ex. ahcore.com, ahcore.se, ahcore.app) – egen domän väntar tills vidare
- [ ] Sök på varumärket hos PRV
- [ ] Kolla namnet på YouTube, Instagram och TikTok
- [ ] Skapa en e-postadress bara för AH Core (klart: ahcore.apps@gmail.com)
- [ ] Förenklad version av loggan för små ikoner, version för ljus bakgrund, och SVG
- [ ] Google Play Console-konto (personligt, med mitt eget namn som utvecklarnamn tills vidare)

## Så använder du planen

Vi varvar spel och appar, så att det blir både roligt och lönsamt. Vi började med Elfönstret, och medan den ligger i Googles 14-dagarstest bygger vi Flowenia. Varje app och spel får en egen chatt, så att den här chatten förblir grundplanen.

1. Öppna en ny chatt.
2. Kopiera prompten för appen eller spelet från avsnitten längre ner och klistra in den.
3. Bocka av och uppdatera status här när något är klart.

Skisser för Elpris-appen: [Elpris-appen – skisser](https://claude.ai/artifact/9S6rKRpL9DeHot1dTxPrnk)

## Arbetsordning (varannan spel och app)

1. 📱 Elfönstret (elpris) – nästan klar, väntar på Googles 14-dagarstest
2. 📱 Flowenia (ADHD-planeraren) – pågår, byggs medan Elfönstret testas
3. 🎮 Orm-arenan – första spelet
4. 🎮 Mutation Arena – direkt efter Orm-arenan, återanvänder dess kod
5. 🎮 Evolution runner eller 3D endless runner – välj den som lockar mest
6. 📱 Gymappen (ombyggnad)
7. 📱 HemSmart AI – grund + MatDatum+
8. 🎮 Idle-gym
9. 📱 Kostappen
10. 🎮 Tower defense

Efter det väljer vi nästa steg utifrån vad som får användare och pengar. Resten av listorna nedan är idéer, inte ett måste.

- [ ] Samla minst 12 testare med Android-telefon (krav från Google: 14 dagars slutet test innan publicering)

## Appar

Elpris först för att lära sig hela vägen till butikerna, sedan ADHD-planeraren som första app som tjänar pengar. Gymappen byggs om parallellt eftersom mycket redan finns.

| # | App | Tid | Svårighet | Pengar | Data | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Elfönstret (elpris) | 2–3 veckor | Lätt | Låg | Gratis API (elprisetjustnu.se) | Pågår |
| 2 | Flowenia (ADHD-planeraren) | 1–2 mån | Lätt–medel | Hög | Ingen behövs | Pågår |
| 3 | Budgetappen (Månadskollen) → ingår i HemSmart AI | 1–2 mån | Lätt–medel | Medel–hög | Egen inmatning + import/export Excel, bankkoppling senare | Ej påbörjad |
| 4 | Kortappen | 1–2 mån | Medel | Medel–hög | Bildigenkänning + kort- och pris-API:er, flera spel | Ej påbörjad |
| 5 | Jobbsök-assistenten | 1–2 mån | Medel | Medel | JobTech JobSearch (gratis) + AI | Ej påbörjad |
| 6 | Kostappen | 2 mån | Medel | Medel–hög | Open Food Facts | Ej påbörjad |
| 7 | SFI-svenska | 2–3 mån | Medel | Medel–hög | Eget innehåll | Ej påbörjad |
| 8 | Gymappen | 3+ mån | Svår | Hög | Eget innehåll, finns som webbapp | Pågår |
| 9 | Pokédex-appen (senare) | 2–3 mån | Medel | Medel, hög juridisk risk | PokéAPI (gratis), tillstånd ska utredas | Ej påbörjad |
| 10 | PT-appen (efter gym- och kostappen) | 2–3 mån | Medel–svår | Hög | Återanvänder gymappens och kostappens data | Ej påbörjad |
| 11 | Matappen (veckans erbjudanden) → ingår i HemSmart AI | 2–3 mån | Medel–svår | Medel | Inget officiellt API, datakälla och avtal måste utredas | Ej påbörjad |
| 12 | HemSmart AI (hushållsplattform, 7 moduler) | Grund + MatDatum+: 3–4 mån, allt: 1 år+ | Svår | Hög | Egen data, Open Food Facts, AI; överlappar Matappen, Budgetappen och Elpris | Ej påbörjad |
| 13 | Dödsboguiden (arbetsnamn) | 1–2 mån | Medel | Medel–hög | Eget innehåll från offentliga källor (Skatteverket, 1177) | Ej påbörjad |

## Spel

Orm-arenan först för att lära sig publicera ett spel, sedan Idle-gym som första spel som tjänar pengar. Alla spel börjar utan server, med datorstyrda motståndare. Pengar från skins, belöningsreklam, VIP-prenumeration och säsongspass – aldrig betala-för-att-vinna.

| # | Spel | Tid | Svårighet | Pengar | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Orm-arenan (io-stil) | 2–4 veckor | Lätt | Medel | Ej påbörjad |
| 2 | Mutation Arena – Evolution Survival (arbetsnamn) | Prototyp 2–4 veckor, V1.0 2–4 mån | Medel | Hög (ej verifierad) | Ej påbörjad |
| 3 | Idle-gym | 1–2 mån | Medel | Hög | Ej påbörjad |
| 4 | Evolution runner (gate runner) | 1–2 mån | Lätt–medel | Medel–hög | Ej påbörjad |
| 5 | 3D endless runner (Subway Surfers-stil, Unity) | 2–4 mån | Medel–svår | Hög | Ej påbörjad |
| 6 | Tower defense | 2–3 mån | Medel | Medel–hög | Ej påbörjad |
| 7 | Kortspel (eget samlarkortspel) | 3+ mån | Medel–svår | Hög | Ej påbörjad |
| 8 | Kort-tower-defense (3 + 4 ihop) | 3–4 mån | Svår | Mycket hög | Ej påbörjad |
| 9 | Domarskolan (flera sporter i en app) | 2–3 mån (basket först) | Medel | Medel | Ej påbörjad |

## Gemensamt för allt

- **Appar** byggs i React Native/Expo: en kod för Android och iPhone, iPhone-bygget görs i molnet (ingen Mac behövs).
- **Spel** byggs i Godot (gratis, 2D, exporterar till båda butikerna).
- **Konton:** Google Play-utvecklarkonto (engångsavgift) och Apple Developer (årsavgift). Kolla aktuella belopp innan köp.
- **Avgift till butikerna:** 15 % av köp för små utvecklare.
- **Pokémon:** inga namn, bilder eller loggor i något som tjänar pengar. Kortappen får visa att den är inofficiell; spelen har helt egna monster.
- **Barn som målgrupp:** strikta butiksregler för reklam och köp, föräldraspärr krävs.
- **Personuppgifter** (CV, hälsa): följ GDPR och ha en integritetspolicy.
- **Gym- och kostappen** är separata och fungerar var för sig, men delar konto och kodgrund och kopplas ihop om man har båda. Ordinarie pris för en app, cirka 25 % rabatt för båda. Gymappen släpps först.
- **Ordning i butikerna:** Google Play först, App Store sedan.
- **Kontakt för alla appar:** ahcore.apps@gmail.com. Integritetspolicyer publiceras på Google Sites.
- **Företag:** Enskild firma från 1 dec 2026, AB senare. Webbshoppar för kläder (Shopify/Printify, Etsy) ingår i samma firma.
- **Mappar:** alla appprojekt i C:\\Users\\abbe9\\appar. App-id: se.elfonstret.app och com.ahcore.flowenia (nya appar följer mönstret com.ahcore.…).

## Så jobbar vi med koden (GitHub)

All kod ligger i privata GitHub-repon som är kopplade till Claude. Claude ändrar koden direkt och skickar upp den, så att du kan jobba var som helst, inte bara vid datorn hemma.

| Projekt | GitHub-repo | Mapp på datorn |
| --- | --- | --- |
| Elfönstret | abbe9816/elpris-app (privat) | C:\\Users\\abbe9\\appar\\elpris-app |
| Flowenia | abbe9816/flowenia (privat) | C:\\Users\\abbe9\\appar\\flowenia |

**Var du jobbar:**

| Var | Verktyg | Vad du gör |
| --- | --- | --- |
| Mobilen | Claude Code (claude.ai/code) | Ber Claude ändra koden, som sparas på GitHub |
| Jobbdatorn | GitHub Codespaces i webbläsaren | VS Code, Expo Go och eas-kommandon utan installation |
| Hemma | VS Code + Claude med tillgång till mappen | Allt, och Claude kan skapa och ändra filer direkt |
| Automatiskt | EAS Workflows | Ny kod på main → testappen uppdateras; grenen produktion → Play-appen |

**Regler:**

- Kör `git pull` innan du börjar på datorn, och `git push` när du är klar, så att din och Claudes kod inte krockar.
- Varje punkt avslutas med commit och push.
- Nya appar och spel får ett privat repo och kopplas till Claude från start.

## Prompt: Elpris-appen (börja här)

Kopiera allt i rutan till en ny chatt.

Påbörjad: appen heter nu **Elfönstret** och byggs i sin egen chatt. Prompten sparas som underlag.

```text
Vi ska bygga min första mobilapp tillsammans: en elpris-app för Sverige som ska publiceras i Google Play och App Store. Jag är nybörjare på apputveckling, så förklara steg för steg på svenska och låt mig göra en sak i taget.

SKISSER: Jag har fyra skisser här, läs dem först: https://claude.ai/artifact/9S6rKRpL9DeHot1dTxPrnk
1. Välj elområde (SE1–SE4 eller postnummer)
2. Idag: pris just nu, stapeldiagram per timme (blått = billigt, orange = dyrt), dygnets billigaste fönster, länk till imorgon
3. Vad kostar det?: kostnad för tvätt, disk, torktumlare och billaddning nu jämfört med billigaste tiden, och hur mycket man sparar. Man ska kunna lägga till egna apparater.
4. Notiser: gratis (morgondagens priser runt kl 13, billigaste fönstret) och Premium (egen prisgräns, påminnelse att ladda bilen)

DATA: Gratis API från elprisetjustnu.se (priser från Nord Pool, ingen nyckel behövs). Format: https://www.elprisetjustnu.se/api/v1/prices/ÅÅÅÅ/MM-DD_SE3.json. Priset sätts per kvart, visa timsnitt i diagrammet. Visa spotpris med moms och skriv tydligt att elnät, energiskatt och påslag tillkommer.

TEKNIK: React Native med Expo, en kod för Android och iPhone. iPhone-bygget görs i molnet med EAS Build eftersom jag inte har Mac. Notiser via Expo Notifications.

PENGAR: Gratis grundversion. Premium som prenumeration (pris bestämmer vi senare): egna prisgränser, smarta påminnelser och widget på hemskärmen. Betalningen kopplar vi på sist.

JÄMFÖR ELBOLAG (version 2): Jag vill att appen jämför elavtal och visar det billigaste för användaren. Steg 1 (lätt): användaren skriver in sitt avtal (påslag öre/kWh, månadsavgift, ev. fast pris) och ungefärlig förbrukning, och appen visar vad avtalet kostar per år jämfört med rent spotpris. Steg 2: jämföra med andra elbolag. Undersök var datan kan hämtas: Elpriskollen (Energimarknadsinspektionen, dit elbolagen måste rapportera sina priser) – finns API eller öppna data, eller kan man begära ut den? Undersök också affiliate-avtal med elbolag eller jämförelsetjänster, där appen får ersättning när någon byter avtal. Det kan bli en egen intäkt. Var neutral: visa alltid det billigaste, inte bara de som betalar oss, och märk tydligt ut samarbeten.

ORDNING:
1. Sätt upp projektet och visa hur jag kör det på min telefon med Expo Go
2. Hämta och visa dagens priser (skärm 2)
3. Välj elområde (skärm 1), sparat i telefonen
4. Kalkylen (skärm 3)
5. Notiser (skärm 4)
6. Ikon, appnamn och butikstexter
7. Publicering i Google Play och App Store
8. Premium och betalning

Appen har inget namn än, ge mig gärna 5 förslag. Börja med steg 1.
```

## Prompter: övriga appar

Alla byggs i React Native/Expo och ska ut i Google Play och App Store. Starta varje app i en egen chatt.

### ADHD-planeraren

Påbörjad i en egen chatt som **Flowenia** (punkt 11 klar, se Läget just nu). Ny önskan: familjepris så att föräldrar kan följa sina barn eller familjemedlemmar.

```text
Vi ska bygga en visuell dagsplanerare för personer med ADHD som mobilapp (React Native/Expo) för Google Play och App Store, på engelska för en global marknad med svenska som andra språk. Jag är nybörjare, förklara steg för steg på svenska.

IDÉ: Dagen visas som färgade tidsblock och bilder, inte en lång lista. Mjuka påminnelser, en tydlig "gör det här nu"-vy, belöningar när man klarar saker, och att det ska vara lätt att planera om när dagen spricker. Appen ska kännas lugn, inte stressande.

REGLER: Marknadsförs som en planeringsapp, inte som behandling eller medicinsk app. Ingen extern data behövs. Senare: synk med Google- och Apple-kalendern.

PENGAR: Gratisversion + prenumeration för fler funktioner. Betalning kopplas på sist.

Börja med att kolla vilka ADHD-planerare som finns (konkurrenter, priser, vad användarna klagar på i recensionerna). Föreslå sedan vad som ska göra vår app annorlunda och vilka skärmar första versionen behöver, och skissa dem innan vi bygger.
```

### Budgetappen (Månadskollen)

Ingår nu i HemSmart AI (AbonnemangsJägaren och hushållsekonomin). Prompten sparas som underlag för den modulen.

```text
Vi ska bygga en budgetapp som mobilapp (React Native/Expo) för Google Play och App Store. Arbetsnamn: Månadskollen. Jag har själv samma problem som målgruppen. Jag är nybörjare, förklara steg för steg på svenska.

MÅL: Hjälpa folk att förstå och se sina inkomster och utgifter, och hitta saker de kan ta bort eller dra ner på.

FUNKTIONER:
1. Lägga in inkomster och utgifter, både fasta (hyra, lån, försäkring, abonnemang) och rörliga.
2. Kategorier och en tydlig månadsöversikt: vart pengarna tar vägen, med diagram.
3. "Kan jag ta bort något?": appen hittar abonnemang och återkommande dragningar, visar vad de kostar per år och föreslår vad man kan säga upp eller dra ner på.
4. Sparmål, t.ex. resa eller buffert.
5. Excel: exportera budgeten till en Excel-fil, och importera transaktioner från bankens Excel/CSV-export.

BANKKOPPLING (viktigt mål, version 2): Jag vill att appen ska kopplas till bankkontot så att transaktioner kommer in automatiskt och man slipper uppdatera manuellt. Inte i första versionen, men bygg appen så att det är lätt att lägga till. Undersök open banking-tjänster (t.ex. Tink eller Enable Banking): kostnad per användare, avtal, vilka svenska banker som stöds och vilka krav som gäller för att läsa kontodata.

REGLER: Ekonomiska uppgifter är känsliga. Spara så mycket som möjligt i telefonen, följ GDPR och ha en integritetspolicy. Appen ger överblick och tips, inte finansiell rådgivning.

KONKURRENS: Det finns många budgetappar, så vi behöver något eget. Kolla de populäraste i Sverige och vad användarna klagar på.

PENGAR: Gratis grundversion + Premium (t.ex. Excel-import/export, obegränsade sparmål, abonnemangsjakt). Priset bestämmer vi senare.

Börja med konkurrentkollen, föreslå vad som gör oss annorlunda och skissa första versionens skärmar.
```

### Kortappen

```text
Vi ska bygga en skanner- och samlarapp för samlarkort som mobilapp (React Native/Expo) för Google Play och App Store, på engelska för en global marknad. Jag driver YouTube-kanalen @WildAbbe och vill marknadsföra appen där. Jag är nybörjare, förklara steg för steg på svenska.

SPEL: Flera kortspel från start eller tidigt, inte bara Pokémon: Pokémon, Yu-Gi-Oh!, One Piece, Digimon, Dragon Ball Super och Disney Lorcana (Magic: The Gathering är ett bra tillägg).

KÄRNAN:
1. Skanna ett kort med kameran och få fram vilket kort det är och vad det är värt.
2. Välja eller ändra variant: normal, holo, reverse holo, 1st edition, språk, skick och graderat (PSA/BGS/CGC).
3. Samlingen: antal per kort, samlingens totala värde, prisutveckling, vad som saknas för att fullborda ett set.
4. Dubbletter: skannar man ett kort man redan har frågar appen om det ska läggas till som en extra kopia, och man godkänner det.
5. Verifieringsfoto: man kan ta ett foto av alla sina exemplar av samma kort samtidigt, som sparas som bevis på att man äger dem (bra vid byten och försäljning). Var ärlig om att ett foto inte kan bevisa att ett kort är äkta.

DATA: Undersök och jämför API:er för kortigenkänning från bild (t.ex. Ximilar) och för kortdata och priser i flera spel (t.ex. TCG Price Lookup, TCG API, JustTCG, Pokémon TCG API, YGOPRODeck). Kolla vilka spel varje API täcker, pris per anrop och villkor för kommersiell användning.

KONKURRENTER: MonPrice, Poké TCG Scanner Dragon Shield, TCG Hub och PokeCardex. Kolla vad de gör bra och vad användarna klagar på, och föreslå vad som gör vår app annorlunda.

REGLER: Appen får inte se officiell ut: eget namn, inga loggor från Pokémon, Konami, Bandai eller Disney, tydlig text om att den är inofficiell.

PENGAR: Gratis med ett begränsat antal skanningar + Premium (obegränsade skanningar, prisnotiser, export, verifieringsfoton). Priset bestämmer vi senare.

Börja med konkurrent- och API-jämförelsen, och skissa sedan första versionens skärmar.
```

### Jobbsök-assistenten

```text
Vi ska bygga en jobbsök-assistent för Sverige som mobilapp (React Native/Expo) för Google Play och App Store. Jag är nybörjare, förklara steg för steg på svenska.

FUNKTIONER: Sök jobb från Platsbanken, spara annonser, AI som skriver om CV och personligt brev på svenska anpassat till en specifik annons, och en tracker över vilka jobb man sökt och när man ska följa upp.

DATA: Arbetsförmedlingens JobTech JobSearch API (öppen data under CC0, får användas kommersiellt). AI via Claude API genom en egen enkel server, så att API-nyckeln aldrig ligger i appen.

REGLER: CV innehåller personuppgifter, så vi följer GDPR: integritetspolicy och vi sparar inte mer än nödvändigt.

PENGAR: AI kostar per användning, så ingen obegränsad gratis-AI. Prenumeration eller paket med ett visst antal ansökningar.

Börja med att kolla konkurrenterna och räkna på vad AI-delen kostar per användare, och skissa sedan skärmarna.
```

### Kostappen

```text
Vi ska bygga en kostapp som mobilapp (React Native/Expo) för Google Play och App Store. Den ska vara helt fristående och fungera fullt ut utan min gymapp. Har man båda kopplas de ihop med samma konto och blir ännu bättre, ungefär som Lifesum gör med sina appar. Delad kodgrund med gymappen. Jag är nybörjare, förklara steg för steg på svenska.

BAKGRUND: Kostdelen fanns tidigare i gymappen (sök i mina tidigare chattar efter "Gym Appen"). Där finns redan kost-logg, mål för kalorier, protein och vatten, och streckkodsscanning via Open Food Facts.

IDÉ: Samma spelkänsla som gymappen (XP och nivåer för att äta rätt). Kostappen tar emot hur mycket man tränat från gymappen och justerar dagens behov, och skickar protein och kalorier tillbaka.

KONKURRENS: Lifesum och MyFitnessPal är stora, så vi behöver något eget.

PENGAR: Gratis + Premium till ordinarie pris. Den som prenumererar på både kostappen och gymappen får cirka 25 % rabatt på paketet. Ta reda på hur ett paket över två appar fungerar i App Store och Google Play (t.ex. RevenueCat med ett gemensamt konto) och vad butikernas regler säger.

Börja med att läsa vad som byggdes i gymappen, föreslå vad som skiljer oss från konkurrenterna och skissa skärmarna.
```

### SFI-svenska

```text
Vi ska bygga en app som hjälper nyanlända att lära sig svenska och klara SFI, som mobilapp (React Native/Expo) för Google Play och App Store. Jag är nybörjare, förklara steg för steg på svenska.

IDÉ: Vardagssvenska, ordförråd, uttal och övningar inför SFI-prov, med förklaringar på arabiska, turkiska, dari, somaliska med flera. Uppdelat efter SFI-kursernas nivåer.

INNEHÅLL: Vi skapar allt själva utifrån Skolverkets offentliga kursplan för SFI: ord, meningar, övningar och översättningar med AI-hjälp, uttal med röstgenerering. Inga riktiga provfrågor kopieras.

PENGAR: Prenumeration för privatpersoner, och senare licenser till språkskolor och kommuner.

Börja med att läsa kursplanen och kolla konkurrenterna, föreslå hur innehållet ska byggas upp per nivå och skissa skärmarna.
```

### Gymappen (ombyggnad)

```text
Vi ska bygga om min gymapp till en riktig mobilapp (React Native/Expo) för Google Play och App Store. Jag är nybörjare, förklara steg för steg på svenska.

BAKGRUND: Appen finns som webbapp (React, Vercel). Sök i mina tidigare chattar efter "Gym Appen" och läs vad som byggts: onboarding, kalender och träningslogg, eget veckoschema, övningsväljare via muskelkarta, XP och muskelranker, karaktärsstats, dagliga uppdrag, kondition, level-up-belöningar, framstegsbilder och AI-coach. Kostdelen blir en egen app, så den ska inte med.

VIKTIGT: Appen får inte vara en kopia av Gym Levels och ska kännas som något eget. Jag gillar inte hur den ser ut nu.

DESIGN: Kvaliteten ska vara på samma nivå som professionella appbyråers appar (jag har sett en reklam från Colix AppStudio med en PT-app, "PT Hub"): mörkt, lugnt tema med en tydlig accentfärg, en hemskärm med personlig hälsning ("Hej Marcus!") och en översikt av dagen, stora siffror i kort (t.ex. pass denna vecka, svit, nästa pass), progressringar och tydliga framstegsstaplar, få element per skärm, mycket luft och tydliga ikoner. Ta efter kvalitetsnivån, inte kopiera deras design. Spelkänslan (XP, nivåer, muskelranker) ska vävas in snyggt, inte se rörig ut.

TVÅ LÄGEN: Alla gillar inte RPG. I onboardingen väljer man "Spelläge" (XP, nivåer, ranker, uppdrag) eller "Klassiskt läge" (vanlig, ren träningsapp med logg, program, statistik och framsteg, utan spelinslag). Man ska kunna byta läge när som helst i inställningarna utan att förlora något, så bygg XP och ranker som ett lager ovanpå samma data. Alla pass, övningar, vikter, reps och tider sparas alltid, oavsett läge. Byter någon från Klassiskt till Spelläge räknar appen ut XP, nivå, muskelranker och prestationer från hela historiken, så att man inte börjar om från noll. Visa gärna en häftig "din resa hittills"-skärm när det händer. Båda lägena ska vara lika snygga.

SET-METODER OCH TIPS: Appen ska ge tips på hur många set och reps man ska göra och vilken metod som ger mest effekt för just ens mål (styrka, muskelvolym, uthållighet). Ett bibliotek med metoder som man kan välja och få guidning i under passet, t.ex. trappan (3 reps, vila 15 s, 4 reps, vila 15 s, 5 reps osv.), klusterset, rest-pause, myo-reps, pyramid, dropset, supersets och klassiska rakt-set. Varje metod får en kort förklaring av vad den ger och för vem. Inbyggd vilotimer som räknar ner vilan och visar nästa steg i trappan, och loggning av alla reps automatiskt. AI-coachen föreslår metod och veckovolym per muskelgrupp utifrån mål, erfarenhet och tidigare pass, och varnar för för mycket volym. Tipsen ska bygga på etablerad träningskunskap och får inte presenteras som medicinska råd.

IDÉ FÖR SENARE: en PT-version där personliga tränare hanterar sina klienter, program, kost och uppföljning, och betalar per månad.

NYTT SOM EN RIKTIG APP KAN: stegräkning i bakgrunden, riktiga påminnelser, säker AI-coach via egen server, delat konto med kostappen.

PENGAR: Free / Pro / Elite-prenumeration till ordinarie pris. Den som prenumererar på både gymappen och kostappen får cirka 25 % rabatt på paketet. Betalning kopplas på sist. Kostappen är en separat app som fungerar utan gymappen, men de kopplas ihop om man har båda.

Börja med att fråga mig vad jag inte gillar med nuvarande version. Föreslå sedan en ny design och känsla och skissa huvudskärmarna innan vi bygger något.
```

### Pokédex-appen (senare)

Inte först i kön. Den största frågan är tillstånd från The Pokémon Company/Nintendo, så den utreds innan något byggs. Andra franchises blir egna appar, aldrig ihop med denna.

```text
Jag vill bygga en Pokédex-app som mobilapp (React Native/Expo) för Google Play och App Store, på engelska. Jag är nybörjare, förklara steg för steg på svenska.

IDÉ: En komplett dex för alla Pokémon-spel: Pokémon, typer, förmågor, attacker, evolutioner, var man fångar dem i varje spel, lagbyggare och typkalkylator. Snabb, ren och utan störande reklam. Förebilder: DataDex, MasterDex – Complete Pokedex, PokePedia och Serebii. Jag har använt DataDex mest.

DATA: PokéAPI (öppen databas).

STEG 1, INNAN VI BYGGER: Pokémon-namn, bilder och spelinnehåll ägs av The Pokémon Company och Nintendo. Undersök noga hur DataDex, MasterDex och PokePedia gör: har de licens, vilka bilder använder de, vad står i deras villkor och butikstexter, och har liknande appar tagits bort. Ta reda på om och hur man kan söka tillstånd. Säg ärligt om det är för riskabelt, och om en gratisapp eller webbsida är ett säkrare första steg.

Om det går: jämför vad konkurrenterna saknar och skissa första versionens skärmar.
```

### PT-appen (efter gym- och kostappen)

```text
Vi ska bygga en app för personliga tränare (PT) som mobilapp (React Native/Expo) för Google Play och App Store. Den är en egen app men hör ihop med min gymapp och kostapp. Jag är nybörjare, förklara steg för steg på svenska.

BAKGRUND: Sök i mina tidigare chattar efter gymappen och kostappen. Klienterna använder den vanliga gymappen (och kostappen om de har den). Tränaren använder PT-appen.

FUNKTIONER: Hemskärm med översikt (aktiva klienter, aktiva program, målupfyllelse, klienternas framsteg), klientlista, skapa och skicka träningsprogram och kostplaner till klienter, se klienternas loggade pass och framsteg direkt, uppföljning och check-ins, meddelanden, och påminnelser om klienter som inte tränat.

DESIGN: Professionell nivå, mörkt och lugnt tema med tydlig accentfärg, stora siffror i kort och progressringar. Inget RPG här, det är ett arbetsverktyg.

REGLER: Hälso- och träningsdata är känsliga. Klienten måste godkänna att tränaren ser deras data. Följ GDPR och ha en integritetspolicy.

KONKURRENTER: T.ex. Trainerize. Kolla vad tränare klagar på.

PENGAR: Prenumeration per tränare, eventuellt nivåer efter antal klienter. Priset bestämmer vi senare.

Börja med konkurrentkollen och skissa huvudskärmarna.
```

### Matappen (veckans erbjudanden)

Ingår nu i HemSmart AI (MatDatum+ och RiktigtRea). Prompten sparas som underlag för de modulerna.

```text
Vi ska bygga en matapp för Sverige som mobilapp (React Native/Expo) för Google Play och App Store. Jag är nybörjare, förklara steg för steg på svenska.

FUNKTIONER:
1. Veckans erbjudanden från Ica, Willys, Coop, Hemköp, Matvärlden, Lidl och City Gross, filtrerat på mina butiker nära mig.
2. Inköpslista: jag skriver min lista och appen räknar ut i vilken butik hela listan blir billigast, eller vilka varor jag ska köpa var.
3. Bevakningslista: jag lägger till varor jag brukar köpa och får en notis när de är på rea.
4. Middagsförslag: AI som föreslår recept utifrån veckans erbjudanden i min butik och lägger ingredienserna i inköpslistan. Senare kopplat till min kostapp.

STEG 1, INNAN VI BYGGER: Det finns inga officiella API:er från kedjorna. Undersök var datan kan hämtas: kedjornas webbutiker, tjänster som samlar reklamblad, eller avtal med kedjorna. Kolla vad kedjornas användarvillkor säger om att hämta data automatiskt, och säg ärligt vad som är tillåtet och hållbart.

KONKURRENS: Matpriskollen och Priskollen finns redan (erbjudanden och prisjämförelse via streckkod). Kolla vad de gör bra och vad användarna klagar på. Vår styrka ska vara inköpslistan, bevakningen och middagsförslagen.

REGLER: Visa alltid de riktiga priserna, även när en butik betalar för synlighet, och märk samarbeten tydligt.

PENGAR: Gratis grundversion. Premium för smart inköpslista, obegränsad bevakning och AI-middagar. Eventuellt reklam eller samarbeten med butiker. Priset bestämmer vi senare.

Börja med datautredningen och konkurrentkollen, och skissa sedan skärmarna.
```

### HemSmart AI

Prompten är hela projektbeskrivningen (filen "HemSmart AI – Komplett projektbeskrivning"). Klistra in den först i en ny chatt eller ett nytt projekt, och direkt efter den här tilläggstexten:

```text
TILLÄGG TILL PROJEKTBESKRIVNINGEN:

1. Kostnadskontroll: Räkna på om 39, 69 och 99 kr/mån ger tillräcklig marginal efter moms (25 %), betalningsavgifter, AI-kostnader (Claude API, bildtolkning), databas och lagring. Visa kalkylen per nivå innan vi låser priserna.

2. Riktig data: Alla siffror ska komma från användarens registreringar, verifierade externa källor eller tydligt markerade beräkningar. Inga påhittade besparingar eller produkter.

3. Testa tidigt: När MatDatum+ fungerar ska några svenska hushåll testa den innan vi bygger de övriga modulerna.

4. Mindre Fas 1: Börja med konto, hushåll med inbjudningar (max 6), designsystem och MatDatum+. Hushållsverifieringen och administrationspanelen kan vänta tills det finns betalande familjer. Förbered databasen för dem, men bygg dem inte först.

5. Plattform: Jag vill på sikt finnas i Google Play och App Store. Jämför PWA (Next.js + Stripe) med React Native/Expo, inklusive vad Apples och Googles regler säger om betalning för digitala prenumerationer i appar, och rekommendera en väg innan vi börjar.

6. Personligt och gemensamt: Varje person har sin egen personliga del (egna kvitton, abonnemang, ekonomi, inställningar), och familjen har en gemensam del (matlager, inköpslistor, planering). Var och en väljer själv vad som delas.

7. Nivåer styr åtkomst: Vilka moduler och funktioner man får beror på prenumerationen. Ge inte ut allt direkt. Gör det enkelt att flytta en funktion mellan nivåer från administrationen.

8. Priser: Nya startpriser som ersätter de i projektbeskrivningen: Gratis 0 kr, Plus 79 kr/mån, Familj 119 kr/mån, Familj AI Premium 159 kr/mån. De är en grund som vi kan justera uppåt eller nedåt senare. Ta fram en kalkyl som visar marginalen per nivå, och låt AI-krediterna (punkt 11) skydda mot att AI-kostnaderna äter upp vinsten. Priserna ska kunna ändras utan kodändring.

9. AI-krediter: Varje nivå får ett visst antal AI-krediter per månad (AI-frågor, recept, veckomenyer, bild- och kvittotolkning kostar olika mycket). Tar krediterna slut kan man köpa extra kreditpaket, som i andra AI-tjänster. Visa tydligt hur många krediter som finns kvar och vad varje sak kostar. Antal krediter och priser på paketen ska kunna ändras från administrationen.

10. Länka andra appar: HemSmart ska kunna kopplas till mina andra appar under AH Core med samma konto, t.ex. Elpris-appen (elpriser till ElSmart), gymappen och kostappen (kost och träning till MatDatum+ och veckomenyer). Varje app ska fungera fristående, men bli bättre ihop. Förbered arkitekturen för det.

11. Matappen och Budgetappen från min plan ingår nu här: veckans erbjudanden, inköpslista där appen räknar ut billigaste butiken, bevakningslista med notis vid rea, middagsförslag från erbjudanden, Excel-import och export, och bankkoppling som framtida mål. Erbjudanden från butikerna kräver att datakälla och villkor utreds först.

SENARE: Utvidga RiktigtRea från mat till hemmet: erbjudanden och reklamblad från t.ex. Jula, Rusta, Power, Elgiganten, Bauhaus och Hornbach, kopplat till hushållets bevakningslista och GarantiVakten. Den största konkurrenten är eReklamblad (Tjek), där kedjorna betalar för att vara med. Undersök: upphovsrätt till reklamblad, om kedjorna eller Tjek har API eller partneravtal, och om vi kan börja med att användaren själv bevakar produkter och registrerar erbjudanden.

SENARE, BOSTAD: En enkel bostadskö-funktion i HemSmart. Användaren lägger själv in sina bostadsköer (kö, startdatum, årsavgift, när kön måste förnyas), appen räknar ködagar och påminner om förnyelse och inloggning så att man inte tappar sin plats. Ingen automatisk inloggning och inga lagrade inloggningsuppgifter till hyresvärdar. Konkurrenter: Boio Kö och Dibz.

12. Jag är nybörjare och jobbar ensam under studionamnet AH Core. Förklara steg för steg på svenska.
```

### Dödsboguiden

```text
Vi ska bygga en app som guidar anhöriga genom allt som måste göras när någon dör i Sverige, som mobilapp (React Native/Expo) för Google Play och App Store. Arbetsnamn: Dödsboguiden. Jag är nybörjare och jobbar ensam under studionamnet AH Core. Förklara steg för steg på svenska.

PROBLEMET: Idag finns bara utspridda checklistor (banker, 1177, begravningsbyråer). Ingen app guidar hela vägen.

FUNKTIONER:
1. Personlig steg-för-steg-guide utifrån situationen (gift/sambo, barn, testamente, bostad, företag), med datum och påminnelser, t.ex. när bouppteckningen ska vara klar.
2. Delad checklista för familjen: vem gör vad.
3. Lista över avtal och abonnemang att säga upp, med färdiga uppsägningsbrev.
4. Dokumentarkiv för intyg, kvitton och fullmakter.
5. Förklaringar på enkel svenska och fler språk (arabiska, turkiska m.fl.).

KÄLLOR: Allt innehåll ska bygga på aktuella offentliga källor (Skatteverket, 1177, ärvdabalken) och visa källan. Kontrollera alla tidsfrister mot Skatteverket.

REGLER: Appen ger vägledning, inte juridisk rådgivning, och säger när man bör kontakta jurist. Tonen ska vara varm, lugn och respektfull. Känsliga uppgifter: följ GDPR och ha integritetspolicy.

PENGAR: Engångsköp per dödsbo, och samarbeten med begravningsbyråer och familjejurister (tydligt märkta). Priset bestämmer vi senare.

Börja med en konkurrentkoll och en karta över alla steg och tidsfrister, och skissa sedan skärmarna.
```

## Prompter: spelen

Alla byggs i Godot, utan server, och ska ut i Google Play och App Store. Starta varje spel i en egen chatt.

### Orm-arenan

```text
Vi ska bygga mitt första mobilspel: ett orm-spel i io-stil för Google Play och App Store, på engelska för en global marknad. Jag är nybörjare på spelutveckling, förklara steg för steg på svenska.

IDÉ: Ormar i en arena där man växer genom att äta och dör om huvudet krockar med en annan orm. Motståndarna är datorstyrda men ska kännas som riktiga spelare, så ingen server behövs. Vi behöver en egen twist, t.ex. krafter (sköld, fartboost, magnet för mat). Får inte kopiera namn eller utseende från Snake.io eller Slither.io.

TEKNIK: Godot (2D), export till Android och iPhone.

PENGAR: Skins, spår och dödsanimationer, belöningsreklam ("titta på reklam för att fortsätta"), engångsköp eller VIP-prenumeration som tar bort reklam. Inget betala-för-att-vinna. Kolla butikernas regler om spelet lockar barn.

Börja med en spelbar prototyp i webbläsaren så jag kan testa känslan på mobilen, och föreslå 3 teman och twistar.
```

### Mutation Arena – Evolution Survival

Byggs direkt efter Orm-arenan och återanvänder dess rörelse, arenor, AI-motståndare och näringsinsamling.

```text
Vi ska bygga mobilspelet Mutation Arena – Evolution Survival (arbetsnamn) för Google Play och App Store, eventuellt Steam senare, på engelska för en global marknad. Jag jobbar ensam under studionamnet AH Core och är nybörjare på spelutveckling. Förklara steg för steg på svenska. Jag vill själv spela det här spelet.

BAKGRUND: Vi har just byggt Orm-arenan i Godot. Återanvänd dess rörelsesystem, arenor, AI-motståndare och insamling av näring där det går.

GRUNDIDÉ: Alla börjar som en liten, svag organism. Ingen förutbestämd slutform: dina handlingar, din miljö och dina val avgör vad du blir. Steg 1 Organism (samla näring, undvik fiender, överlev). Steg 2 Mutation (nya kroppsdelar och egenskaper). Steg 3 Inriktning: Rovdjur (attack och jakt), Försvarare (pansar och hälsa) eller Överlevare (snabbhet och anpassning). Steg 4 Apex Evolution: en unik varelse baserad på hur du har spelat. Inspiration: Spore, Agar.io och Vampire Survivors, men med egen identitet och inte bara ytterligare ett io-spel.

MUTATIONSSYSTEMET är spelets största försäljningsargument: klor (närstridsskada), taggar (skadar angripare), pansar (försvar), gift (skada över tid), extra ögon (större synfält), fenor (snabbare i vatten), vingar (flyga), kamouflage (svårare att upptäcka), regeneration (hälsa), elektriska organ, tentakler (räckvidd), extra ben (fart), eldorgan, isorgan (saktar ner), symbios (samarbete med mindre organismer). De ska kunna kombineras så att två spelare nästan aldrig blir likadana, och mutationerna ska synas på varelsen.

VÄRLDAR: djungel, vulkan, undervatten, is, giftträsk och kristallgrottor. Varje miljö gör olika mutationer mer värdefulla.

SPELLÄGEN (över tid): Survival, Evolution Arena, Battle Royale, Endless Evolution, Boss Hunt, Sandbox, Campaign, och Multiplayer i framtiden.

EVOLUTION CODEX: en samling av spelets egna varelser: registrerade arter, upptäckta mutationer, sällsynta och legendariska evolutioner, hemliga kombinationer, rekord och achievements.

PENGAR: Gratis och aldrig pay-to-win. Preliminärt: vanliga skins 9–29 kr, sällsynta 39–79 kr, legendariska 79–149 kr, kosmetiska mutationseffekter 19–49 kr, säsongspass 59–99 kr, ta bort reklam 49–79 kr, frivillig belöningsreklam.

FASER: V1.0 en arena, datorstyrda motståndare, 15–20 mutationer, grundläggande evolution och poäng. V1.5 fler miljöer, bossar, Codex, skins och dagliga uppdrag. V2.0 över 100 mutationer, kampanj, säsonger och fler spellägen. V3.0 online: multiplayer, ranking, turneringar (kräver server, ingen server innan dess).

TEKNIK: Godot, 2D top-down. Eget universum och egna varelser.

Börja med en ordentlig konkurrentkoll (liknande evolutions- och io-spel, vad de gör bra och vad spelarna klagar på) innan vi låser konceptet och namnet. Föreslå sedan V1.0 i detalj och bygg en spelbar prototyp.
```

### Idle-gym

```text
Vi ska bygga ett idle-spel för mobilen (Godot, Google Play och App Store), på engelska. Jag har spelat mycket idle-spel. Förklara steg för steg på svenska.

IDÉ: Man startar ett litet källargym och bygger upp en gymkedja. Medlemmar tränar och betalar avgift även när man inte spelar. Man köper maskiner, anställer tränare och öppnar nya gym i nya städer. Ekonomin ska kännas belönande i månader, inte bara dagar.

TWIST: Kopplas till min gymapp, så ett riktigt loggat träningspass ger en boost i spelet.

PENGAR: Boostar, belöningsreklam för dubbla intäkter, VIP-prenumeration. Inget betala-för-att-vinna.

Börja med att ta fram ekonomin (intäkter, uppgraderingskostnader, hur snabbt man går framåt) som en tabell jag kan förstå, och bygg sedan en spelbar prototyp i webbläsaren.
```

### Evolution runner

```text
Vi ska bygga ett evolution runner-spel (gate runner) för mobilen (Godot, Google Play och App Store), på engelska för en global marknad. Jag har spelat mycket sådana spel, t.ex. Time Evolve: Age Rush och Age Evolution. Förklara steg för steg på svenska.

IDÉ: Korta banor (cirka 30 sekunder) där man springer framåt och väljer portar som förvandlar karaktären: större, starkare, nästa tidsålder eller nästa utvecklingssteg. Vapen och förmågor plockas upp under rundan, boss eller mål i slutet. Mellan rundorna uppgraderar man karaktären, och uppgraderingarna fortsätter växa länge (idle-ekonomi). Topplista så att man kan tävla om att vara bäst.

TEMA: Vi behöver ett eget tema som sticker ut och som ser häftigt ut i en 5 sekunder lång reklamfilm. Får inte kopiera namn, figurer eller utseende från befintliga spel.

PENGAR: Uppgraderingar och boostar, belöningsreklam (t.ex. dubbla belöningar eller fortsätt efter död), VIP-prenumeration som tar bort reklam, skins. Inget orättvist betala-för-att-vinna mot andra spelare.

Börja med att föreslå 5 teman med vilka förvandlingar karaktären går igenom, och bygg sedan en spelbar prototyp i webbläsaren med en bana.
```

### 3D endless runner (Subway Surfers-stil)

```text
Vi ska bygga ett 3D endless runner-spel för mobilen i stil med Subway Surfers, för Google Play och App Store, på engelska för en global marknad. Jag är nybörjare på spelutveckling och jobbar ensam under studionamnet AH Core. Förklara steg för steg på svenska.

INSPIRATION: Jag har sett en video där någon byggde ett 3D-mobilspel i Unity med Claude, och skapade huvudfiguren med AI (Tripo AI) och riggade den med spring- och hoppanimationer. Jag vill jobba på samma sätt.

SPELET: Figuren springer framåt automatiskt i tre filer. Man sveper vänster/höger för att byta fil, uppåt för att hoppa och nedåt för att glida under hinder. Mynt att samla, power-ups (t.ex. magnet, jetpack, dubbla poäng), farten ökar gradvis, topplista, dagliga uppdrag och upplåsbara figurer och skins.

EGET: Allt måste vara vårt eget: namn, figurer, miljö, färger och stil. Inget från Subway Surfers får kopieras, bara genren. Föreslå 5 egna teman och huvudfigurer som sticker ut.

TEKNIK: Unity (eller Godot om du tycker det passar bättre för en nybörjare, förklara varför). 3D-figurer med AI-verktyg (t.ex. Tripo AI eller Higgsfield) som sedan riggas och animeras. Spelet måste flyta bra på billigare Android-telefoner.

ARBETSSÄTT FRÅN VIDEON (Ülviye Suna, "Claude ile Unity Kullanarak 3D Mobil Oyun"):
1. Tripo AI: skapa figurbild i T-pose → 3D-modell med quad-topologi (smart mesh) → förbättra detaljer där figuren syns mest (ryggen och håret, eftersom man ser figuren bakifrån) → textur → smart UV → ta bort ljus och skuggor från texturen → rigg (Unity humanoid) → animationer: stå, springa, hoppa, glida/huka, död/falla baklänges.
2. Samma steg för jagaren.
3. Tripo DCC Bridge skickar figurerna direkt till Unity.
4. Gratis miljöer och hinder från Unity Asset Store (kolla licensen för kommersiellt bruk).
5. Claude kopplas till Unity via ett tillägg/connector och bygger själva spelet; första versionen tog ca 15–20 min.
6. Testa i Unity, sedan mobilvy och touchstyrning.
Förklara var vi gör annorlunda för att nå butikskvalitet (riktiga Android- och iOS-byggen från Unity, egna assets, prestanda), och vad Tripo kostar.

PENGAR: Skins och figurer, belöningsreklam (fortsätt efter krasch, dubbla mynt), VIP-prenumeration som tar bort reklam, säsongspass. Inget orättvist betala-för-att-vinna.

Börja med tema-förslagen, och bygg sedan en spelbar prototyp med en figur, tre filer, hinder och mynt.
```

### Tower defense

```text
Vi ska bygga ett tower defense-spel för mobilen (Godot, Google Play och App Store), på engelska. Jag har spelat mycket tower defense. Förklara steg för steg på svenska.

IDÉ: Fiender kommer i vågor längs en väg och man placerar torn som stoppar dem. Banor, bossar, torn som uppgraderas och dagliga utmaningsbanor. Ett eget tema som sticker ut.

PENGAR: Nya torn, hjältar, banpaket, belöningsreklam. Inget betala-för-att-vinna.

Börja med att föreslå 3 teman och 6 första torn med roller, och bygg sedan en spelbar prototyp i webbläsaren med en bana.
```

### Kortspel / kort-tower-defense

```text
Vi ska bygga ett eget samlarkortspel för mobilen (Godot, Google Play och App Store), på engelska. Jag driver YouTube-kanalen @WildAbbe om kort och spel. Förklara steg för steg på svenska.

IDÉ: Man samlar egna kort med monster och hjältar, bygger en kortlek och kämpar mot datorn och i veckoturneringar. Paketöppningar ska ha samma spänning som riktiga kortpaket, med glanskort och sällsynta varianter. Ett alternativ jag gillar: kombinera med tower defense, där korten är tornen man samlar och uppgraderar.

REGLER: Alla monster, namn och bilder är helt våra egna, inget från Pokémon eller andra spel.

PENGAR: Kortpaket, säsongspass, specialkort med glans. Inget betala-för-att-vinna. Kolla regler för paket med slumpat innehåll i butikerna och i Sverige.

Börja med att jämföra de två varianterna (rent kortspel eller kort-tower-defense), föreslå regler och 10 första kort, och bygg sedan en spelbar prototyp i webbläsaren.
```

### Domarskolan (flera sporter)

```text
Vi ska bygga ett spel/träningsapp där man dömer situationer i olika sporter, för Google Play och App Store. Arbetsnamn: Domarskolan. Jag kan basket bäst. Jag är nybörjare och jobbar ensam under studionamnet AH Core. Förklara steg för steg på svenska.

IDÉ: En app med flera sporter, inte en app per sport. Börja med basket och lägg sedan till t.ex. fotboll, ishockey, handboll och innebandy som egna sportpaket.

SPELET: Animerade situationer visas och man har några sekunder på sig att döma (i basket t.ex. steg, dubbeldribbling, block eller offensiv foul, goaltending, 24 sekunder, osportslig foul, teknisk foul). Poäng för rätt beslut och snabbhet, förklaring med regelhänvisning efter varje situation, nivåer från ungdom till elit, dagliga utmaningar och topplista.

MÅLGRUPP: Domare som vill träna, spelare, tränare och fans. Svenska och engelska (FIBA-reglerna gäller internationellt).

KÄLLOR: FIBA Official Basketball Rules 2024 och Official Interpretations (gratis PDF från FIBA), och Svenska Basketbollförbundets svenska översättning. Kopiera inte regeltexten rakt av: skriv egna förklaringar med hänvisning till regelnummer, och undersök om FIBA eller SBBF ger tillåtelse att citera. Fråga också om ett samarbete med SBBF:s domarutbildning. Varje situation ska granskas mot reglerna, gärna av en erfaren basketdomare.

REGLER: Situationerna ska vara egna animationer, inte klipp från riktiga matcher (upphovsrätt). Inga ligors eller förbunds loggor utan avtal. Kontrollera alla svar mot aktuella spelregler.

PENGAR: Gratis med reklam, Premium för fler nivåer, sportpaket och förklaringar. Senare licenser till förbund och distrikt för domarutbildning.

Börja med en konkurrentkoll och 20 första basketsituationer, och bygg sedan en spelbar prototyp.
```
