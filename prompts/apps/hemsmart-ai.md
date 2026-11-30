# HEMSMART AI
## Komplett projektbeskrivning och utvecklingsinstruktion

**Projektnamn:** HemSmart AI  
**Marknad:** Sverige  
**Språk:** Svenska som standardspråk  
**Plattform:** Mobilanpassad webbapp (PWA), med möjlighet till framtida iOS- och Android-appar  
**Affärsmodell:** Freemium med fyra prenumerationsnivåer  
**Målgrupp:** Privatpersoner, par och familjer i Sverige

---

# 1. PROJEKTETS VISION

Jag vill skapa en komplett, modern och intelligent hushållsapp som heter **HemSmart AI**.

Appen ska hjälpa svenska hushåll att:

- Minska matsvinn.
- Spara pengar på mat och vardagsinköp.
- Hålla reda på vad som finns i kylskåp, frys och skafferi.
- Planera måltider och inköp.
- Hitta bättre erbjudanden.
- Hålla koll på abonnemang.
- Organisera kvitton, garantier och reklamationer.
- Förstå och minska elförbrukningen.
- Tvätta smartare.
- Planera familjens vardag.
- Få personlig hjälp från en AI-assistent.

Målet är att samla flera användbara hushållstjänster i en enda app.

Appen ska vara så enkel att även personer som inte är tekniskt kunniga kan använda den.

**Vår viktigaste princip är: användaren ska behöva göra så lite manuellt arbete som möjligt.**

AI och automatisering ska förenkla användningen, men inte skapa onödiga kostnader eller göra tjänsten opålitlig.

HemSmart AI ska kännas som en personlig digital assistent som hjälper hela hushållet.

---

# 2. APPENS SJU HUVUDMODULER

HemSmart AI ska innehålla sju huvudmoduler. Funktionerna ska byggas modulärt så att vi kan utveckla och förbättra varje modul separat.

## MODUL 1 – MATDATUM+

### Syfte

Hjälpa hushållet hålla koll på maten, minska matsvinnet, planera måltider och undvika onödiga inköp.

### Funktioner

**A. Digitalt matlager**

Användaren ska kunna registrera matvaror genom:

1. Streckkodsskanning.
2. Fotografering av produkten.
3. Kvittoskanning.
4. Manuell registrering.
5. Snabbregistrering från tidigare produkter.

Varje produkt ska kunna innehålla:

- Produktnamn.
- Varumärke.
- Kategori.
- Antal.
- Mängd och enhet.
- Inköpsdatum.
- Bäst före-datum eller sista förbrukningsdag.
- Inköpspris.
- Förvaringsplats.
- Eventuella anteckningar.

Förvaringsplatser ska bland annat vara:

- Kylskåp.
- Frys.
- Skafferi.
- Annan förvaring.

Det ska gå att skapa egna förvaringsplatser.

**B. Smarta datumvarningar**

Appen ska visa vilka produkter som snart behöver användas.

Exempel:

- Mjölk – bäst före om två dagar.
- Kyckling – sista förbrukningsdag i morgon.
- Grädde – bäst före om tre dagar.

Notiser ska kunna skickas enligt användarens inställningar.

Appen måste skilja på **bäst före** och **sista förbrukningsdag**.

Bäst före är i första hand en kvalitetsmärkning, medan sista förbrukningsdag har större livsmedelssäkerhetsbetydelse.

AI får aldrig rekommendera att användaren äter livsmedel efter sista förbrukningsdag.

**C. AI-recept**

AI ska föreslå recept baserat på:

- Ingredienser som finns hemma.
- Varor som snart behöver användas.
- Antal personer.
- Matbudget.
- Tillagningstid.
- Kostpreferenser.
- Allergier och ingredienser som ska undvikas.

Användaren ska kunna skriva exempelvis:

"Vad kan jag laga med kyckling, pasta och grädde?"

Appen ska presentera recept, ingredienser, instruktioner och vilka varor som saknas.

**D. Automatisk inköpslista**

Användaren ska kunna skapa en inköpslista utifrån:

- Veckomenyn.
- Varor som håller på att ta slut.
- Familjemedlemmarnas önskemål.
- Tidigare inköp.

Appen ska försöka upptäcka dubbelköp.

Exempel:

"Du har redan två paket pasta hemma. Vill du ändå lägga till pasta?"

**E. Veckomenyer**

Användaren ska kunna ange:

"Vi är fyra personer och vill äta middag hela veckan för högst 900 kr."

AI ska skapa en veckomeny som tar hänsyn till:

- Familjens storlek.
- Budget.
- Produkter hemma.
- Matpreferenser.
- Tillagningstid.
- Möjligheten att återanvända ingredienser.

**F. Matsvinnsstatistik**

Appen ska kunna registrera om en produkt:

- Användes.
- Slängdes.
- Donerades.
- Frystes in.
- Fortfarande finns kvar.

Utifrån detta ska appen visa:

- Registrerat matsvinn.
- Uppskattat ekonomiskt värde på svinnet.
- Värde på mat som användes innan den riskerade att slängas.
- Utveckling över tid.

Appen får inte automatiskt kalla hela värdet på använd mat för en faktisk besparing.

Statistiken ska tydligt skilja mellan uppmätta och uppskattade värden.

---

## MODUL 2 – HUSHÅLLSHJÄRNAN AI

### Syfte

En intelligent AI-assistent som hjälper användaren med hela hushållet.

Den ska använda information från de olika modulerna, men endast sådan information som användaren har behörighet att dela.

### Exempel på frågor

"Vad behöver jag handla den här veckan?"

"Hur kan vi minska våra hushållskostnader med 1 000 kr per månad?"

"Vi ska resa bort i fem dagar. Vad behöver vi tänka på?"

"Vilka abonnemang kostar oss mest?"

"Vilka produkter håller på att gå ut?"

"Vad kan vi laga ikväll?"

"Kan du skapa en veckoplan för familjen?"

"Hur mycket har våra matkostnader förändrats den här månaden?"

### Funktioner

AI-assistenten ska kunna:

1. Analysera tillgänglig hushållsinformation.
2. Föreslå åtgärder.
3. Skapa checklistor.
4. Skapa inköpslistor.
5. Hjälpa till med veckoplanering.
6. Identifiera möjliga besparingar.
7. Besvara frågor om användarens egna uppgifter.
8. Föreslå personliga förbättringar.

### Viktiga säkerhetsregler

AI ska inte kunna ändra eller radera viktig hushållsinformation utan användarens godkännande.

Innan AI gör förändringar ska den visa vad som kommer att ändras.

AI får inte hitta på uppgifter om användarens abonnemang, priser eller förbrukning.

Om data saknas ska AI tydligt säga det.

AI-assistenten ska kunna skilja mellan:

- Bekräftade uppgifter.
- Uppskattningar.
- Rekommendationer.

Appen ska ha begränsningar för AI-användning baserat på abonnemang för att undvika okontrollerade driftkostnader.

---

## MODUL 3 – ELSMART HEMMA

### Syfte

Hjälpa användaren förstå och eventuellt minska sin elförbrukning.

### Funktioner

**A. Registrera apparater**

Användaren ska kunna registrera:

- Kylskåp.
- Frys.
- Tvättmaskin.
- Torktumlare.
- Diskmaskin.
- TV.
- Dator.
- Belysning.
- Värmepump.
- Andra elektriska apparater.

Varje apparat ska kunna innehålla:

- Namn.
- Märke och modell.
- Effekt i watt.
- Uppskattad användning.
- Förbrukning i kWh när den är känd.

**B. Elkostnadsberäkning**

Användaren ska kunna registrera:

- Elpris.
- Elnätskostnader.
- Moms och andra relevanta kostnader.
- Elavtalstyp.
- Uppskattad eller faktisk förbrukning.

Appen ska kunna beräkna ungefärlig kostnad.

Om uppgifterna är ofullständiga ska beräkningen markeras som uppskattad.

**C. Smarta rekommendationer**

Exempel:

"Din torktumlare uppskattas kosta 120 kr per månad."

"Om du minskar användningen från fem till tre gånger i veckan kan kostnaden sjunka."

"Det kan vara billigare att köra diskmaskinen vid en annan tid, beroende på ditt elavtal och eventuella effektavgifter."

**D. Statistik**

Visa:

- Uppskattad förbrukning per apparat.
- Månadskostnad.
- Förbrukningsutveckling.
- Jämförelse mellan månader.
- Möjliga besparingar.

**Framtida funktion:**

Integration med kompatibla elmätare, energitjänster eller leverantörer när användaren själv godkänner anslutningen.

Första versionen behöver inte sådana integrationer.

---

## MODUL 4 – TVÄTTSMART

### Syfte

Hjälpa familjen tvätta kläder på rätt sätt, planera tvätten och minska onödig energi- och vattenförbrukning.

### Funktioner

**A. Fotografera tvättsymboler**

Användaren fotograferar en tvättetikett.

AI försöker identifiera symbolerna och förklara dem på enkel svenska.

Användaren ska kunna kontrollera och korrigera resultatet.

**B. Tvättguide**

Appen ska kunna ge råd om:

- Tvättemperatur.
- Material.
- Lämpligt tvättprogram.
- Torkning.
- Strykning.
- Separering av färger.
- Övriga skötselråd.

**C. Tvättplanerare**

Familjen ska kunna planera:

- Vittvätt.
- Kulörtvätt.
- Mörka kläder.
- Handdukar.
- Sängkläder.
- Ömtåliga plagg.

**D. Kostnadsberäkningar**

Användaren ska kunna lägga in uppgifter om tvättmaskinen.

Appen kan uppskatta:

- Elförbrukning per tvätt.
- Vattenförbrukning.
- Kostnad per tvätt.
- Månadsförbrukning.

**E. Smarta tips**

Exempel:

"Du har planerat två halvfulla tvättar. Kan de kombineras enligt plaggenas tvättråd?"

Appen får inte föreslå att olämpliga material eller färger tvättas tillsammans.

---

## MODUL 5 – GARANTIVAKTEN

### Syfte

Ett digitalt arkiv för produkter, kvitton, garantier, manualer och reklamationsinformation.

### Funktioner

**A. Registrera produkt**

Användaren ska kunna:

- Fotografera kvitto.
- Ladda upp PDF.
- Fotografera produkten.
- Ange inköpsdatum.
- Registrera butik.
- Ange pris.
- Ange produktnamn.
- Registrera garantiuppgifter.

**B. AI-tolkning**

AI ska kunna föreslå:

- Produktnamn.
- Inköpsdatum.
- Butik.
- Pris.
- Garantiperiod när den framgår av tillgängligt underlag.

Användaren ska alltid kunna korrigera informationen.

**C. Garanti- och reklamationshjälp**

Appen ska hjälpa användaren förstå skillnaden mellan garanti och reklamationsrätt enligt svensk konsumentlagstiftning.

Regelmotorn ska använda aktuella och verifierade svenska rättskällor.

Appen får inte lova att en viss reklamation kommer att godkännas.

**D. Smarta påminnelser**

Exempel:

"Den registrerade tillverkargarantin för din kaffemaskin upphör snart."

**E. Färdig reklamationshjälp**

AI ska kunna hjälpa användaren formulera ett sakligt reklamationsmeddelande med stöd av sparade uppgifter.

Inget skickas utan användarens uttryckliga godkännande.

**F. Produktarkiv**

Produkter ska kunna organiseras efter:

- Rum.
- Kategori.
- Inköpsdatum.
- Butik.
- Garantistatus.

---

## MODUL 6 – RIKTIGTREA

### Syfte

Hjälpa användaren avgöra om ett erbjudande är ekonomiskt fördelaktigt.

### Funktioner

**A. Prisjämförelse**

Användaren ska kunna:

- Söka efter produkter.
- Registrera priser.
- Skanna streckkoder.
- Fotografera erbjudanden.
- Jämföra tidigare betalda priser.

**B. Jämförpris**

Appen ska kunna jämföra:

- Pris per kilo.
- Pris per liter.
- Pris per styck.
- Pris per 100 gram.
- Förpackningsstorlek.

**C. Prishistorik**

Visa en graf över produktens registrerade prisutveckling.

Det ska framgå om historiken kommer från användarens egna inköp eller från externa prisdatakällor.

**D. AI-analys**

Exempel:

"Den här produkten kostar 39 kr, men du betalade 29 kr för samma storlek förra månaden."

**E. Prisvarningar**

Användaren ska kunna bevaka produkter och ange önskade prisnivåer.

Automatiska varningar kräver tillgång till uppdaterad prisdata.

### Viktigt

Bygg inte funktioner som påstår sig visa aktuella priser hos ICA, Coop, Willys, Lidl eller andra butiker utan verifierad datatillgång.

Första versionen kan använda användarens kvitton och manuellt registrerade erbjudanden.

Externa integrationer får läggas till senare.

---

## MODUL 7 – ABONNEMANGSJÄGAREN

### Syfte

Hjälpa användaren få överblick över sina återkommande kostnader.

### Funktioner

**A. Abonnemangsregister**

Exempel:

- Netflix.
- Spotify.
- Mobilabonnemang.
- Bredband.
- Gym.
- Försäkringar.
- Molnlagring.
- Andra återkommande tjänster.

Varje abonnemang ska kunna innehålla:

- Namn.
- Kategori.
- Månadskostnad.
- Betalningsintervall.
- Nästa betalningsdatum.
- Bindningstid när den är känd.
- Uppsägningstid.
- Eventuella kommentarer.

**B. Kostnadsöversikt**

Appen ska visa:

- Totala månadskostnader.
- Totala årskostnader.
- Kostnad per kategori.
- Kostnadsutveckling.
- Registrerade prishöjningar.

**C. Användningsanalys**

Användaren kan själv ange hur ofta ett abonnemang används.

Appen beräknar sedan ungefärlig kostnad per användning.

Exempel:

"Ett abonnemang kostar 179 kr per månad och har använts två gånger. Det motsvarar 89,50 kr per användning."

**D. Smarta påminnelser**

Påminn om:

- Kommande betalningar.
- Eventuell provperiod som snart upphör.
- Bindningstid.
- Uppsägningstid.
- Registrerade prisförändringar.

**E. Framtida bankintegration**

På längre sikt kan användaren välja att ansluta kontotransaktioner via en auktoriserad leverantör och ett lämpligt regelrätt flöde.

Bygg inte egen bankinloggning eller lagra banklösenord.

Första versionen ska stödja manuell registrering och eventuellt import av godkända kontoutdragsfiler.

---

# 3. PRENUMERATIONSMODELL

HemSmart AI ska ha fyra abonnemangsnivåer.

Priserna nedan är preliminära och ska kunna ändras från ett administratörsgränssnitt utan kodändring.

## GRATIS – 0 kr/månad

Innehåller:

- Ett personligt konto.
- Upp till 50 matvaror.
- Enkel inköpslista.
- Manuell produktregistrering.
- Enkla datumvarningar.
- Begränsad grundstatistik.

Syftet är att användaren ska kunna testa HemSmart AI och förstå nyttan.

## PLUS – 39 kr/månad

Innehåller allt i Gratis samt:

- Obegränsat antal matvaror.
- AI-recept.
- AI-veckomenyer.
- Kvittoskanning, preliminärt 100 per månad.
- Utökad matsvinnsstatistik.
- Inköpsbudget.
- Prisstatistik från egna inköp.

Plus är ett personligt abonnemang för en användare.

## FAMILJ – 69 kr/månad

Innehåller allt i Plus samt:

- Upp till sex medlemmar i samma hushåll, inklusive kontoinnehavaren.
- Gemensamt matlager.
- Delade inköpslistor.
- Delad familjeplanering.
- GarantiVakten.
- AbonnemangsJägaren.
- TvättSmart.
- ElSmart.
- Grundläggande RiktigtRea.
- Gemensamma påminnelser.
- Separata personliga konton.

Alla medlemmar måste tillhöra samma hushåll.

## FAMILJ AI PREMIUM – 99 kr/månad

Innehåller allt i Familj samt:

- HushållsHjärnan AI.
- Avancerad AI-analys av hushållets kostnader.
- Personliga sparförslag.
- AI-genererade hushållsplaner.
- Fördjupad prisanalys när underlag finns.
- Automatiserade sammanställningar.
- Mer omfattande AI-användning.

Även detta abonnemang gäller högst sex personer i samma hushåll.

## AI-begränsningar

Implementera konfigurerbara begränsningar för:

- Antal AI-förfrågningar.
- Antal bildtolkningar.
- Antal kvittoskanningar.
- Månatlig AI-budget.
- Maximal kostnad per hushåll.
- Skydd mot automatiserade missbruksförsök.

När gränsen är nådd ska användaren få ett tydligt meddelande.

AI-användningen ska kunna justeras per abonnemang via administrationen.

## Årsabonnemang

Förbered stöd för årsbetalning med rabatt.

Rabatt och slutpriser ska kunna konfigureras senare.

---

# 4. BALANSERAT HUSHÅLLSSKYDD

Detta är en viktig del av projektet.

Jag vill förhindra att någon köper Familj eller Familj AI Premium och delar abonnemanget med vänner eller släktingar som bor på andra adresser.

Samtidigt ska riktiga familjemedlemmar kunna använda appen när de:

- Är på jobbet.
- Är i skolan.
- Handlar.
- Reser.
- Använder mobildata.
- Använder andra WiFi-nätverk.

## Grundprincip

**Familjeabonnemang gäller ett registrerat hushåll, inte sex valfria användare.**

Säkerhetskontrollerna ska vara balanserade och integritetsvänliga.

## A. Skapa hushåll

Kontoinnehavaren ska:

1. Registrera ett hushåll.
2. Ange hemadress.
3. Godkänna abonnemangsvillkoren.
4. Genomföra första hemverifieringen.
5. Bjuda in familjemedlemmar.

## B. Inbjudningar

Varje familjemedlem ska ha:

- Egen inloggning.
- Egen e-postadress.
- Egen medlemsstatus.
- Egna personliga inställningar.

Inbjudningar ska vara tidsbegränsade och kunna användas endast en gång.

Högst sex personer får tillhöra hushållet samtidigt.

## C. Första verifieringen

Hushållet ska normalt verifieras när medlemmarna befinner sig hemma.

Appen kan kontrollera om en ny medlem ansluter från samma publika nätverksanslutning som en tidigare verifierad medlem.

Men detta är endast en verifieringssignal.

En vanlig webbapp kan inte tillförlitligt läsa WiFi-namnet, och samma publika IP-adress bevisar inte att personer bor tillsammans.

Olika publika IP-adresser betyder inte heller automatiskt att personer bor isär.

Därför måste alternativa verifieringsmetoder erbjudas.

## D. Dynamiska IP-adresser

Systemet får inte automatiskt blockera hushållet om:

- Routern startas om.
- Internetleverantören ändrar IP-adressen.
- Användaren byter operatör.
- Hushållet använder flera nätverk.
- Användaren använder 4G eller 5G.

## E. Ommatchning

Ny verifiering ska endast begäras vid tydliga, dokumenterade avvikelser.

En enskild IP-förändring får aldrig räcka för att misstänka missbruk.

Flera relevanta signaler kan tillsammans leda till en förfrågan om ny verifiering.

## F. Frist

Ge normalt 14 dagar för omverifiering.

Under denna period ska användaren kunna fortsätta använda appen.

## G. Felaktig blockering

Systemet får inte permanent stänga av ett konto automatiskt baserat på IP-adresser, nätverksbyte eller riskpoäng.

Användaren ska ha tillgång till:

- En förklaring av verifieringsproblemet.
- Alternativ verifiering.
- Kundsupport.
- Möjlighet att begära omprövning.

Vid misstänkt missbruk ska en människa kunna granska ärendet innan slutliga begränsningar beslutas.

## H. Hemadressändring

Det ska gå att ändra adress vid flytt.

Ändringen kan kräva ny hushållsverifiering.

Täta adressändringar ska kunna markeras för manuell granskning utan automatisk avstängning.

---

# 5. GDPR OCH PERSONUPPGIFTER

HemSmart AI ska byggas med integritet och säkerhet som grundprinciper.

Systemet kommer kunna hantera känsliga uppgifter om användarens vardag, konsumtion och hushåll.

## Säkerhetskrav

- Krypterad trafik via HTTPS.
- Säker autentisering.
- Separata användarkonton.
- Rollbaserad åtkomst.
- Säker fillagring.
- Row Level Security i Supabase.
- Serverbaserad kontroll av abonnemang.
- Skyddade API-nycklar.
- Loggning av säkerhetsrelevanta händelser.
- Möjlighet att exportera och radera användardata.
- Dataminimering.
- Dokumenterade lagringstider.

## Hushållsdata

Gemensamma hushållsuppgifter ska hållas separerade från privata personuppgifter.

Exempel:

Gemensam matlista kan delas med familjen.

Personliga kvitton, privata abonnemang och ekonomiska dokument får inte automatiskt vara synliga för alla hushållsmedlemmar.

Användaren ska själv kunna styra vad som delas.

## Nätverksuppgifter

Samla inte in GPS-positioner kontinuerligt.

Använd inte invasiv enhetsfingerprinting.

Lagra inte fullständiga IP-adresser längre än nödvändigt.

Använd kortlivade och skyddade verifieringsuppgifter där det är möjligt.

Skapa dokumenterade rutiner för gallring.

## Juridiska krav

Innan lansering ska det finnas:

- Integritetspolicy.
- Användarvillkor.
- Prenumerationsvillkor.
- Information om hushållsverifiering.
- Dokumenterad rättslig grund för behandling av personuppgifter.
- Rutiner för personuppgiftsincidenter.
- Rutiner för registerutdrag och radering.
- Personuppgiftsbiträdesavtal där det krävs.
- Bedömning av behovet av konsekvensbedömning enligt GDPR.

Även krav enligt tillämplig svensk konsumenträtt, distansavtalsregler och regler för digitala tjänster ska beaktas.

Kräv juridisk granskning innan produktionslansering.

---

# 6. APPENS DESIGN OCH ANVÄNDARUPPLEVELSE

Jag vill ha en professionell, modern och stilren app.

Designen ska kännas som en färdig kommersiell produkt, inte ett skolprojekt.

## Designprinciper

- Mobile first.
- Enkel navigation.
- Modern layout.
- Tydliga ikoner.
- Rundade kort.
- Mjuka skuggor.
- Luftiga avstånd.
- Konsekvent typografi.
- Bra kontrast.
- Tydliga statusmarkeringar.
- Tillgänglighetsanpassade komponenter.
- Responsiv layout.
- Ljust och mörkt tema.

## Färgförslag

Primär färg: djup grön.

Sekundär färg: ljus grön.

Bakgrund: varm vit eller mycket ljus grå.

Accentfärg: diskret blå.

Varningar: orange.

Fel: röd.

Designen ska inte bli överdrivet färgstark.

## Mobilnavigation

Nedre meny med:

1. Hem.
2. Mat.
3. Ekonomi.
4. Planering.
5. Mer.

Övriga funktioner nås via tydliga modulmenyer.

## Startsida

Startsidan ska visa personligt relevant information.

Exempel:

"God morgon!"

"5 matvaror behöver användas snart."

"Din nästa abonnemangsbetalning är om tre dagar."

"Du har tre saker på inköpslistan."

"AI föreslår en middag baserad på dina ingredienser."

"Så här utvecklas dina hushållskostnader."

Användaren ska kunna välja vilka kort som visas.

Informationen ska komma från riktig användardata.

Om data saknas ska gränssnittet visa hjälpsamma tomma lägen.

Använd inte påhittade besparingar eller falska statistikvärden i produktionsvyerna.

---

# 7. ANVÄNDARFLÖDE

## Första besöket

Användaren ska kunna:

1. Besöka hemsidan.
2. Se vad HemSmart AI erbjuder.
3. Jämföra prenumerationer.
4. Skapa konto.
5. Verifiera e-post.
6. Välja abonnemang.
7. Genomföra en kort introduktion.
8. Börja använda appen.

## Personlig introduktion

Fråga exempelvis:

- Hur många personer bor i hushållet?
- Vilka funktioner vill du använda?
- Vill du börja med matplanering?
- Vill du aktivera notiser?
- Vill du registrera matvaror direkt?

Frågor ska kunna hoppas över om de inte är nödvändiga.

## Familjeabonnemang

Om användaren väljer Familj ska följande extra steg visas:

1. Registrera hushåll.
2. Ange hemadress.
3. Genomför verifiering.
4. Bjud in medlemmar.
5. Välj vilka uppgifter som ska delas.

---

# 8. TEKNISK ARKITEKTUR

Använd en modern teknikstack som går att underhålla.

## Föreslagen teknik

**Frontend:**
- Next.js.
- React.
- TypeScript.
- Tailwind CSS.

**Backend:**
- Next.js serverfunktioner eller motsvarande säker backendarkitektur.

**Databas och autentisering:**
- Supabase.
- PostgreSQL.
- Supabase Auth.
- Row Level Security.

**AI:**
- Anthropic Claude API.
- Serverbaserade AI-anrop.
- Strukturerade AI-svar där det är möjligt.
- Validering av AI-genererad data.

**Betalningar:**
- Stripe Billing.
- Månatliga abonnemang.
- Förberedelse för årsabonnemang.
- Signerade Stripe-webhooks.

**Fillagring:**
- Skyddad Supabase Storage för kvitton, produktbilder och dokument.

**PWA:**
- Installationsbar på mobil.
- Responsivt gränssnitt.
- Anpassning för iPhone och Android.
- Grundläggande offlinefunktioner där det är lämpligt.

**Notiser:**
- E-post.
- Pushnotiser där plattformen stöder det och användaren godkänt.
- Notisinställningar per kategori.

Alla hemliga nycklar ska lagras på serversidan.

---

# 9. DATABASSTRUKTUR

Skapa en normaliserad och säker databas.

Föreslagna tabeller:

## Användare och hushåll

- profiles
- households
- household_members
- household_invitations
- household_permissions
- household_settings

## Prenumerationer

- subscription_plans
- subscriptions
- subscription_entitlements
- usage_limits
- usage_records
- payment_events

## Hushållsverifiering

- home_network_references
- verification_challenges
- verification_events
- household_reviews
- security_audit_logs

## MatDatum+

- food_products
- food_inventory
- food_categories
- storage_locations
- shopping_lists
- shopping_list_items
- recipes
- recipe_ingredients
- meal_plans
- food_waste_events
- food_consumption_events

## Ekonomi

- household_expenses
- price_observations
- product_price_history
- subscriptions_tracker
- subscription_usage
- savings_estimates

## GarantiVakten

- owned_products
- purchase_receipts
- warranty_records
- product_manuals
- warranty_reminders
- claim_drafts

## ElSmart

- household_appliances
- electricity_rates
- energy_usage_records
- energy_estimates

## TvättSmart

- laundry_appliances
- laundry_care_labels
- laundry_schedules
- laundry_sessions

## AI

- ai_conversations
- ai_messages
- ai_usage
- ai_action_requests
- ai_action_confirmations

## Administration

- notifications
- notification_preferences
- support_requests
- audit_logs

Varje tabell ska ha lämpliga primärnycklar, främmande nycklar, index och tidsstämplar.

Implementera tydlig separation mellan användarens personliga data och hushållets gemensamma data.

Använd Row Level Security och testa behörigheterna med flera separata testkonton.

---

# 10. BETALNINGAR OCH FUNKTIONSBEHÖRIGHETER

Alla abonnemangsgränser måste kontrolleras på serversidan.

Frontend får inte ensam bestämma vilka funktioner en användare kan använda.

Skapa en central behörighetsmodell som kan hantera:

- Tillgång till varje modul.
- Maximalt antal hushållsmedlemmar.
- Begränsningar för AI.
- Begränsningar för kvittoskanning.
- Begränsningar för registrerade produkter.
- Prenumerationsstatus.
- Uppsägning.
- Betalningsproblem.
- Uppgradering.
- Nedgradering.

Användaren ska kunna se sin nuvarande prenumeration och hantera betalningar.

Om betalningen misslyckas ska användaren få tydlig information.

Radera inte hushållsdata automatiskt bara för att prenumerationen upphör.

Definiera en rimlig policy för nedgradering och datalagring.

---

# 11. ADMINISTRATIONSPANEL

Jag som appägare ska ha en separat, säker administratörspanel.

Administratören ska kunna:

- Se totalt antal användare.
- Se antal aktiva hushåll.
- Se antal prenumeranter per nivå.
- Se uppskattad återkommande omsättning.
- Se anonymiserad eller aggregerad användningsstatistik.
- Ändra abonnemangsinställningar.
- Hantera AI-gränser.
- Se driftkostnader.
- Hantera supportärenden.
- Granska hushållsverifieringar.
- Hantera verifieringsöverklaganden.
- Se systemfel och säkerhetshändelser.
- Aktivera och inaktivera funktioner genom feature flags.

Administratörspanelen ska ha stark autentisering och tydlig rollkontroll.

Administratörer ska inte automatiskt kunna läsa användarnas privata dokument eller AI-konversationer.

Åtkomst till känsliga supportuppgifter ska vara begränsad och loggad.

---

# 12. VIKTIGA PRODUKTPRINCIPER

Följ dessa principer under utvecklingen.

**1. Enkelhet**

Användaren ska kunna förstå appen utan utbildning.

**2. Automatisering**

Minska manuell registrering så långt det går.

**3. Tillförlitlighet**

AI ska inte presentera gissningar som fakta.

**4. Integritet**

Samla endast in information som behövs.

**5. Prestanda**

Appen ska vara snabb även på billigare mobiltelefoner.

**6. Tillgänglighet**

Sikta på WCAG 2.2 AA.

**7. Skalbarhet**

Systemet ska kunna utvecklas från några testanvändare till många hushåll utan att behöva skrivas om från grunden.

**8. Modulär design**

Varje huvudmodul ska kunna förbättras utan att påverka hela systemet.

**9. Faktiska besparingar**

Skilj mellan verkliga besparingar, registrerade utgifter och hypotetiska uppskattningar.

**10. Svensk anpassning**

Använd svenska kronor, svenska datumformat, svenska måttenheter och svensk terminologi.

---

# 13. UTVECKLINGSPLAN

Jag vill att hela appens arkitektur planeras från början, men att implementeringen sker stegvis.

## FAS 1 – GRUNDPLATTFORM

Bygg:

- Webbappens struktur.
- Designsystem.
- Registrering och inloggning.
- Användarprofiler.
- Hushåll.
- Medlemsroller.
- Prenumerationssystem.
- Stripe-integrering.
- Grundläggande hushållsverifiering.
- Säkerhetsregler.
- Administratörsgränssnittets grund.

**Mål:** En stabil grund där abonnemang och hushåll fungerar korrekt.

## FAS 2 – MATDATUM+

Bygg:

- Produktregistrering.
- Matlager.
- Förvaringsplatser.
- Datumpåminnelser.
- Inköpslistor.
- Streckkodsskanning.
- Kvittoskanning.
- AI-recept.
- Veckomenyer.
- Matsvinnsstatistik.

**Mål:** En första verkligt användbar produkt som kan testas med svenska hushåll.

## FAS 3 – HUSHÅLLSEKONOMI

Bygg:

- GarantiVakten.
- AbonnemangsJägaren.
- Grundläggande RiktigtRea.
- Kostnadsöversikter.
- Prishistorik.
- Påminnelser.

## FAS 4 – ELSMART OCH TVÄTTSMART

Bygg:

- Apparatregister.
- Elkostnadsberäkningar.
- Energistatistik.
- Tvättsymboltolkning.
- Tvättplanering.
- Kostnadsuppskattningar.

## FAS 5 – HUSHÅLLSHJÄRNAN AI

Bygg en gemensam AI-assistent som kan använda information från de olika modulerna med korrekta behörigheter.

AI ska kunna skapa personliga rekommendationer och föreslå åtgärder.

## FAS 6 – FÖRBÄTTRING OCH LANSERING

Genomför:

- Funktionstester.
- Säkerhetstester.
- Belastningstester.
- Tillgänglighetstester.
- Tester på iPhone och Android.
- GDPR-granskning.
- Juridisk granskning.
- Betalningstester.
- Verifiering av AI-kostnader.
- Betatest med riktiga svenska användare.

---

# 14. TESTKRAV

Skapa automatiserade tester för kritiska funktioner.

Testa särskilt:

- Registrering och inloggning.
- Hushållsinbjudningar.
- Maxgränsen på sex personer.
- Att hushåll inte kan se varandras data.
- Att privata dokument inte delas utan behörighet.
- Att en ny IP-adress inte leder till automatisk blockering.
- Att mobilnät fungerar.
- Att dynamiska IP-adresser fungerar.
- Att verifiering kan göras om.
- Att felaktiga flaggningar kan omprövas.
- Att abonnemang ger rätt funktionsåtkomst.
- Att betalningswebhooks inte kan manipuleras.
- Att AI-kvoter följs.
- Att matvaror hanteras korrekt.
- Att datumberäkningar fungerar.
- Att kvittoskanning kan korrigeras manuellt.
- Att kostnadsberäkningar är rimliga.
- Att användaren kan exportera och radera uppgifter.

Använd inte bara visuella tester.

Skapa även integrationstester för databas, behörigheter och betalningar.

---

# 15. FRAMTIDA UTVECKLING

Arkitekturen ska kunna stödja följande framtida funktioner:

- Native iOS-app.
- Native Android-app.
- Fler språk, exempelvis engelska och turkiska.
- Röststyrning.
- Stöd för smarta hem-enheter.
- Integration med elmätare.
- Integration med matbutikers digitala kvitton, om tillåtet.
- Integration med auktoriserade bankdataleverantörer.
- Produktdatabaser.
- Smarta prisvarningar.
- Fler AI-funktioner.
- Personliga automatiseringar.
- Möjlighet att skapa återkommande familjerutiner.

Dessa funktioner behöver inte ingå i första lanseringen.

---

# 16. HUR JAG VILL ATT DU ARBETAR, CLAUDE

Du ska agera som:

- Senior fullstackutvecklare.
- Produktarkitekt.
- UI/UX-designer.
- Databasarkitekt.
- AI-integrationsspecialist.
- SaaS-utvecklare med fokus på säkerhet.

Jag vill att du hjälper mig skapa en verklig, fungerande kommersiell produkt.

Följ dessa instruktioner:

1. Läs och analysera hela projektbeskrivningen.

2. Identifiera eventuella tekniska konflikter, säkerhetsrisker och delar som kräver externa integrationer.

3. Föreslå förbättringar utan att ändra grundidén.

4. Skapa en tydlig systemarkitektur.

5. Skapa en utvecklingsplan med små, genomförbara steg.

6. Bygg en modul i taget.

7. Använd riktig databas och riktig autentisering när backend implementeras.

8. Använd inte hårdkodade exempeldata som ersättning för fungerande produktfunktioner.

9. Om en funktion behöver extern data, förklara hur integrationen ska fungera och vilka begränsningar som finns.

10. Bygg inte osäkra genvägar för inloggning, betalning eller behörigheter.

11. Kontrollera att appen fungerar på både mobil och dator.

12. Skriv ren, tydlig och underhållbar kod.

13. Skapa nödvändiga databasmigrationer och tester.

14. Visa tydligt vilka steg som är färdiga och vad som återstår.

15. Markera juridiska frågor som måste granskas före lansering.

16. Förstör eller skriv inte över fungerande kod utan anledning när vi fortsätter utvecklingen.

17. Behåll en konsekvent design genom hela projektet.

18. Bygg inte alla avancerade funktioner samtidigt om det riskerar kvaliteten.

19. Förklara när jag behöver skapa konton, API-nycklar eller ansluta externa tjänster.

20. Förbered systemet för verkliga betalande användare, inte bara demonstration.

---

# 17. DITT FÖRSTA UPPDRAG

Börja inte med att försöka skriva hela appen i ett enda svar.

Börja i stället med att leverera:

**A. Systemarkitektur**

Beskriv hur frontend, backend, databas, AI, betalningar, hushåll och de sju modulerna ska fungera tillsammans.

**B. Projektstruktur**

Föreslå en tydlig mappstruktur för Next.js-projektet.

**C. Databasdesign**

Ta fram en första databasmodell för konton, hushåll, prenumerationer och verifiering.

**D. Designsystem**

Föreslå färger, typografi, komponenter, navigation och responsiv layout.

**E. Utvecklingsplan**

Dela upp projektet i hanterbara arbetsmoment med beroenden och testkriterier.

**F. Start av implementation**

När arkitekturen och ordningen är fastställda ska du börja implementera Fas 1, med fungerande kod och tester.

Jag vill att HemSmart AI ska bli en modern, pålitlig och konkurrenskraftig svensk hushållsapp med prenumerationsintäkter.

**Slutmålet är att skapa en produkt som hushåll använder regelbundet eftersom den hjälper dem spara pengar, minska stress och få bättre kontroll över vardagen.**
