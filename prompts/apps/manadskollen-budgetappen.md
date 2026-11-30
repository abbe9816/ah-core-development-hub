<!-- Ordagrant utdrag ur prompts/ORIGINAL_APP_GAME_PLAN.md, avsnitt "Budgetappen (Månadskollen)". Ändra inte här: originalet är källan. -->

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
