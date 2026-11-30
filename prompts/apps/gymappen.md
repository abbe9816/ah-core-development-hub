<!-- Ordagrant utdrag ur prompts/ORIGINAL_APP_GAME_PLAN.md, avsnitt "Gymappen (ombyggnad)". Ändra inte här: originalet är källan. -->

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
