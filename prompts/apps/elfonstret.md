<!-- Ordagrant utdrag ur prompts/ORIGINAL_APP_GAME_PLAN.md, avsnitt "Prompt: Elpris-appen (börja här)". Ändra inte här: originalet är källan. -->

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
