<!-- Ordagrant utdrag ur prompts/ORIGINAL_APP_GAME_PLAN.md, avsnitt "HemSmart AI". Ändra inte här: originalet är källan. -->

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
