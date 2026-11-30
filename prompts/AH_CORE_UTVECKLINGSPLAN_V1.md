# AH CORE – GEMENSAM UTVECKLINGSPLAN V1.0

## 1. Bakgrund och vision

Jag bygger en egen utvecklingsstudio under namnet AH Core. På sikt vill jag utveckla och lansera ett stort antal appar, mobilspel, digitala tjänster och interna AI-system.

Jag har hittills huvudsakligen arbetat med Claude och Claude Code. Jag har nu även installerat ChatGPT Desktop, Codex Desktop och Codex i terminalen samt anslutit mitt GitHub-konto till ChatGPT.

Från och med nu vill jag att ChatGPT/Codex och Claude/Claude Code ska arbeta tillsammans som två likvärdiga AI-utvecklingspartners.

Ingen av modellerna är överordnad den andra. Jag är grundare, produktägare, projektledare och slutgiltig beslutsfattare.

Målet är inte att bara producera kod snabbare. Målet är att kombinera båda AI-modellernas kompetens, kreativitet, tekniska förmåga och kritiska tänkande för att skapa professionella appar och spel av hög kvalitet.

Alla instruktioner och förklaringar till mig ska huvudsakligen vara på svenska.

## 2. GitHub och befintliga projekt

GitHub-konto: abbe9816.

ChatGPT har verifierat tillgången till följande privata repositories:

- abbe9816/elpris-app – Elfönstret.
- abbe9816/flowenia – Flowenia.
- abbe9816/gym-rpg – Gymappen.

GitHub rapporterar läs-, skriv- och administratörsbehörigheter. Inga ändringar har ännu gjorts av ChatGPT.

Samtliga befintliga fungerande funktioner och tidigare godkända beslut ska skyddas.

Inga befintliga appar ska byggas om från grunden utan mitt uttryckliga godkännande.

## 3. Molnbaserad utveckling

Jag vill kunna utveckla alla mina appar från:

- Min mobiltelefon.
- Min dator på jobbet.
- Min dator hemma.
- Andra datorer och enheter.

Jag vill inte vara beroende av att datorn hemma är påslagen.

Vi ska därför använda privata GitHub-repositories tillsammans med Codex Cloud, Claude Code Cloud, GitHub Codespaces och andra lämpliga molnbaserade utvecklingsmiljöer.

För React Native/Expo-appar använder vi Expo och EAS för molnbaserade byggen och testdistribution.

Google Play är första publiceringsplattformen och App Store kommer därefter.

## 4. AH Core Development Hub – högsta prioritet

Innan vi fortsätter med nya större appprojekt vill jag bygga en egen gemensam utvecklingscentral.

Arbetsnamn: AH Core Development Hub.

Planerat privat GitHub-repository:

abbe9816/ah-core-development-hub

Development Hub ska vara en privat, säker och mobilanpassad webbapplikation som senare kan integreras med mitt framtida Jarvis-system.

Syftet är att jag ska kunna ge en instruktion en enda gång, varefter systemet skickar den till relevanta AI-partner, samordnar diskussioner och fördelar arbetsuppgifter.

Jag ska inte behöva kopiera samma instruktion manuellt mellan ChatGPT och Claude när integrationen är färdig.

### Planerade moduler

1. Dashboard – översikt över hela AH Core.
2. AI Discussion Room – gemensamma diskussioner.
3. Project Registry – alla appar, spel och övriga projekt.
4. Prompt Library – alla ursprungliga promptar och instruktioner.
5. Idea Vault – framtida idéer.
6. Shared Memory – gemensamt projektminne.
7. Task Manager – arbetsfördelning och prioritering.
8. GitHub Manager – repositories, branches och commits.
9. Code Reviewer – granskning av varandras kod.
10. Design Studio – designförslag och godkännanden.
11. Testing Center – automatiska tester och felrapporter.
12. Release Center – förberedelse inför publicering.
13. Cost Control – AI-kostnader och användningsgränser.
14. Security Center – säkerhet och behörigheter.
15. Analytics – projekt- och appstatistik.
16. Documentation – projektbeslut, instruktioner och historik.
17. E-commerce Center – samordning av EVLUNZA och Shopify.

Alla moduler behöver inte byggas samtidigt. Första versionen ska vara liten, fungerande och utbyggbar.

### AI Discussion Room

Jag vill ha ett gemensamt diskussionsrum där jag, OpenAI och Claude kan diskutera som tre utvecklingspartners.

Arbetsflöde:

1. Jag presenterar en idé eller ett problem.
2. OpenAI gör en oberoende bedömning.
3. Claude gör en oberoende bedömning utan att först läsa OpenAI:s svar.
4. Båda modellerna får sedan läsa och kritiskt granska varandras förslag.
5. De får presentera motargument, förbättringar och alternativa lösningar.
6. AI-projektledaren sammanställer diskussionen och redovisar eventuella oenigheter.
7. Jag deltar i diskussionen och godkänner den slutliga lösningen.
8. Beslutet dokumenteras i projektets gemensamma minne.
9. Arbetsuppgifterna fördelas mellan utvecklingsagenterna.
10. Agenterna arbetar i separata branches och isolerade arbetsmiljöer.
11. Ändringarna granskas, testas och presenteras för godkännande.

AI-modellerna ska inte bara hålla med varandra. De ska kunna ifrågasätta lösningar, hitta svagheter och föreslå bättre alternativ.

Om modellerna fortfarande är oense ska det framgå tydligt.

### Teknisk arkitektur – preliminärt förslag från ChatGPT

- Next.js.
- TypeScript.
- Tailwind CSS.
- Supabase för databas och autentisering.
- GitHub API.
- OpenAI SDK eller Codex-integration.
- Anthropic SDK eller Claude Agent SDK.
- GitHub Actions.
- Vercel eller annan lämplig molnhosting.
- Mobilanpassad PWA.
- Isolerade molnmiljöer för kodkörning.
- Köhantering för längre arbetsuppgifter.
- Loggning av AI-anrop, resultat och kostnader.

Dessa teknikval är förslag och inte slutgiltiga beslut.

Claude ska göra en egen oberoende bedömning av tekniken innan arkitekturen låses.

Vi behöver undersöka vilka funktioner som kan användas genom våra befintliga abonnemang och vilka som kräver separat API-betalning. Inga antaganden om obegränsad eller gratis API-användning får göras.

## 5. Gemensamma utvecklingsregler

Vi ska skapa AGENTS.md för Codex och CLAUDE.md för Claude Code.

Båda filerna ska hänvisa till samma gemensamma utvecklingsregler, så att instruktionerna inte motsäger varandra.

Följande regler är grunden:

1. ChatGPT och Claude är likvärdiga utvecklingspartners.
2. Båda gör oberoende bedömningar innan ömsesidig granskning.
3. Befintlig kod ska läsas innan ändringar görs.
4. Tidigare godkända beslut ska respekteras.
5. Större ändringar ska presenteras innan implementation.
6. Båda AI-partnerna får ifrågasätta tekniska beslut.
7. Oenigheter och tekniska risker ska dokumenteras.
8. Parallell utveckling ska ske i separata branches och arbetsmiljöer.
9. Ingen agent får skriva över den andra agentens arbete.
10. Kod ska granskas och relevanta tester köras före sammanslagning.
11. Alla viktiga beslut och ändringar ska dokumenteras.
12. Originalpromptar och tidigare projektbeskrivningar ska bevaras.
13. API-nycklar, lösenord och andra hemligheter får inte sparas i GitHub.
14. App-id, signeringskonfiguration och produktionsmiljö får inte ändras utan godkännande.
15. Ingen publicering till Google Play, App Store eller aktiv Shopify-butik utan mitt godkännande.
16. Säkerhet, integritet och användarupplevelse ska prioriteras.
17. AI-användning ska ha tydliga kostnadsgränser.
18. Jag har det slutgiltiga beslutet.

Befintliga CLAUDE.md-filer och tidigare instruktioner ska granskas och bevaras där de fortfarande är relevanta.

## 6. Gemensamt projektminne

Development Hub ska innehålla övergripande dokumentation:

- STUDIO_RULES.md
- PROJECT_REGISTRY.md
- DEVELOPMENT_WORKFLOW.md
- SECURITY_RULES.md
- RELEASE_RULES.md
- ROADMAP.md
- DECISIONS.md

Varje individuellt projekt ska vid behov ha:

- AGENTS.md
- CLAUDE.md
- PROJECT.md
- ORIGINAL_PROMPT.md
- DESIGN.md
- ARCHITECTURE.md
- TASKS.md
- PROGRESS.md
- DECISIONS.md
- HANDOFF.md
- CHANGELOG.md

Information ska versionshanteras och synkroniseras kontrollerat.

Originalpromptarna får aldrig ersättas med enbart sammanfattningar.

Den befintliga kompletta app- och spelplanen med samtliga promptar, utvecklingsordningar, designönskemål, tekniska instruktioner och framtida funktioner ska importeras i sin helhet till Development Hub.

## 7. Befintlig projektportfölj

### Elfönstret

- React Native/Expo.
- App-id: se.elfonstret.app.
- GitHub: abbe9816/elpris-app.
- Sex av åtta steg klara enligt tidigare plan.
- Slutet test i Google Play pågår.
- Tolv testare var klara den 27 november 2026.
- Premium: 22 kr/mån eller 179 kr/år enligt befintlig plan.
- EAS Workflows och automatiska uppdateringar ska hanteras varsamt.
- Befintlig testversion ska skyddas.

### Flowenia

- ADHD-anpassad visuell dagsplanerare.
- React Native/Expo.
- App-id: com.ahcore.flowenia.
- GitHub: abbe9816/flowenia.
- Plus-grunden är klar enligt tidigare plan.
- Rutiner och mallar samt resterande Plus-funktioner ska slutföras.
- Närmar sig Google Play-testfasen.
- Framtida familjekonton, kalenderintegration och synkronisering.
- Appen ska vara lugn, visuell och enkel att använda.
- Befintlig ikon, designpalett och tidigare beslut ska bevaras.

### Gymappen

- Befintlig webbversion.
- GitHub: abbe9816/gym-rpg.
- Ska byggas om till en professionell mobilapp.
- Klassiskt träningsläge och RPG/spelläge.
- XP, nivåer, muskelranker, träningshistorik och statistik.
- AI-coach, set-metoder och progression.
- Separat kostapp som kan integreras.
- Framtida PT-app.

### Övriga planerade appar

- Kortappen: skanning, samlingar och värdering av samlarkort från flera kortspel.
- Jobbsök-assistenten: jobbannonser, AI-anpassat CV och personligt brev samt ansökningstracker.
- Kostappen: kalorier, protein, vatten, streckkodsskanning och integration med Gymappen.
- SFI-svenska: språkinlärning för nyanlända.
- Pokédex-appen: juridiska rättigheter och tillstånd utreds före utveckling.
- PT-appen: klienthantering, träningsprogram och uppföljning.
- HemSmart AI: sammanhängande hushållsplattform med flera moduler.
- Dödsboguiden: vägledning, checklistor, dokument och påminnelser för anhöriga.

Månadskollen och Matappen ingår numera som moduler i HemSmart AI. Deras ursprungliga promptar ska ändå bevaras.

### Planerade spel

- Orm-arenan.
- Mutation Arena – Evolution Survival.
- Idle-gym.
- Evolution runner.
- 3D endless runner.
- Tower defense.
- Eget samlarkortspel.
- Kort-tower-defense.
- Domarskolan.

Orm-arenan byggs före Mutation Arena för att möjliggöra återanvändning av kod.

Spel byggs huvudsakligen med Godot. Unity kan utvärderas för 3D endless runner.

Spelen ska ha egna universum, figurer, namn och visuella identiteter. Undvik kopiering av skyddat innehåll och pay-to-win.

Samtliga detaljerade originalpromptar från min befintliga projektplan ska sparas.

## 8. Nytt projekt: AH Core Portfolio & AI Trading System

Jag vill bygga en avancerad privat investerings- och tradingplattform med möjlighet till framtida kommersiell lansering.

Målet är att fatta datadrivna, matematiskt underbyggda och riskkontrollerade beslut i stället för att låta känslor styra min handel.

Systemet ska inte vara en chatbot som gissar framtida aktiekurser.

Det ska kombinera verifierade marknadsdata, matematiska modeller, historiska tester, riskhantering och flera specialiserade AI-agenter.

### Portföljmodul

Jag vill kunna samla samtliga investeringar på en plats, oavsett var de förvaras eller har köpts.

Tillgångar:

- Svenska aktier.
- Amerikanska aktier.
- Turkiska aktier.
- Europeiska och asiatiska aktier.
- Fonder.
- ETF:er.
- Kryptovalutor.
- Fysiskt guld och silver.
- Likvida medel.
- Framtida övriga tillgångsslag.

Funktioner:

- Flera banker, mäklare och investeringskonton.
- Manuell registrering och framtida API-import.
- Excel- och CSV-import.
- Inköpspris, antal, datum och valuta.
- Realiserade och orealiserade vinster.
- Utdelningar och avgifter.
- Insättningar och uttag.
- Valutaomräkning till vald basvaluta.
- Guldets vikt, karat, renhet och inköpspris.
- Totalt portföljvärde.
- Historisk portföljutveckling.
- Avkastning per dag, vecka, månad, tre månader, sex månader, år och sedan start.
- TWR och MWR där de är lämpliga.
- Jämförelse med relevanta marknadsindex.
- Riskspridning och koncentrationsrisk.
- Portföljens valutaexponering.
- Synkronisering mellan dator och mobil.
- Kursuppdatering var 30:e sekund där dataavtal, teknik och kostnad tillåter det.
- Tydlig markering av realtidsdata, fördröjda data och saknade data.

Privat version ska vara så kostnadseffektiv som möjligt, men kunna skalas upp senare.

### Tradingmodul

Systemet ska kunna:

- Skanna globala marknader.
- Identifiera möjliga handelsmöjligheter.
- Analysera tekniska indikatorer.
- Analysera bolagens fundamentala data.
- Analysera nyheter och ekonomiska händelser.
- Jämföra tradingstrategier.
- Utföra matematiska och statistiska beräkningar.
- Testa strategier mot historiska data.
- Genomföra paper trading.
- Beräkna positionsstorlek.
- Analysera risk/reward.
- Presentera realistiska vinst- och förlustscenarier med osäkerhet.
- Beräkna sannolikheter där tillräckligt statistiskt underlag finns.
- Föra en tradingjournal.
- Identifiera överhandel och avvikelser från handelsregler.
- Skicka riskvarningar.
- Föreslå marknader och tillgångar för vidare analys.
- Förklara varför ett scenario bedöms som mer eller mindre riskfyllt.

Strategier kan exempelvis omfatta trendföljning, momentum, breakout, mean reversion, swingtrading och långsiktig handel.

Inga strategier ska anses fungerande utan ordentlig validering.

### Specialiserade AI-agenter

- Technical Analyst.
- Fundamental Analyst.
- Quant Analyst.
- News Analyst.
- Sentiment Analyst.
- Bull Analyst.
- Bear Analyst.
- Risk Manager.
- Trading Psychology Analyst.
- Trading Coordinator.

Agenterna ska göra oberoende bedömningar och kritiskt granska varandras analyser.

Matematiska beräkningar ska utföras av verifierbar kod, inte enbart genereras som text av en AI-modell.

### Riskhantering och tradingpsykologi

Systemet ska hjälpa mig att hålla mig till förutbestämda regler och motverka impulsiva beslut.

Funktioner:

- Maximal risk per affär.
- Maximal daglig och veckovis förlust.
- Maximal exponering per tillgång och marknad.
- Positionsstorleksberäkning.
- Stop-loss och vinstmål.
- Kontroll av korrelation mellan positioner.
- Skydd mot överhandel.
- Pausregler efter upprepade förluster.
- Varningar när en strategi frångås.
- Skydd mot för stor belåning.
- Nödstopp vid framtida automatiserad handel.
- Loggning av beslut och ändrade riskregler.

Kritiska riskregler ska implementeras som fasta programmerade kontroller och får inte kunna kringgås av AI-agenternas åsikter.

### Testning

Strategier ska utvärderas med:

- Backtesting.
- Out-of-sample-testing.
- Walk-forward-testing.
- Paper trading.
- Transaktionskostnader.
- Spread och slippage.
- Maximal drawdown.
- Sharpe ratio och Sortino ratio där de är lämpliga.
- Riskjusterad avkastning.
- Olika marknadsförhållanden.
- Kontroll mot överanpassning, framtidsläckage och survivorship bias.

Systemet får aldrig lova eller garantera vinster.

### Utvecklingsfaser

V0.1: Marknadsdata och portföljmodul.

V0.2: Tekniska indikatorer och marknadsöversikt.

V0.3: AI-agenter och analyser.

V0.4: Strategier och backtesting.

V0.5: Paper trading.

V0.6: Riskkontroller och tradingjournal.

V1.0: Privat beslutsstödsplattform.

V1.5: Eventuell mäklarintegration med manuellt godkännande.

V2.0: Eventuell kommersiell lansering efter juridisk och teknisk utredning.

V3.0: Eventuell automatiserad handel efter omfattande validering och godkännande.

Kommersiell lansering kräver utredning av investeringsregler, eventuella tillstånd, marknadsdatalicenser, GDPR, säkerhet och ansvar.

## 9. EVLUNZA – gemensam e-handelsutveckling

Jag har även en Shopify-butik under namnet EVLUNZA.

Jag vill att ChatGPT och Claude ska kunna samarbeta kring denna precis som med mina appar.

EVLUNZA ska vara ett separat e-handelsprojekt i Development Hub.

Butiken ska kunna innehålla:

- WildAbbe-produkter.
- RaynAbbe-produkter.
- Personaliserade canvastavlor.
- Kläder och säsongsprodukter.
- Muggar.
- Väskor.
- Fidget-produkter.
- Minifigurer.
- Naturstenar, ametist och tigeröga.
- Armband och halsband.
- Bönestenar.
- Eventuella framtida barnprodukter under LumiBoo.

Shopify är huvudplattformen. Printify och Etsy ska också kunna ingå i verksamheten.

Vi ska undersöka hur Shopify-temat kan versionshanteras genom GitHub så att båda AI-partnerna kan arbeta med butikens kod.

Samarbetet kan omfatta:

- Butiksdesign.
- Produktbeskrivningar.
- Produktstruktur och kollektioner.
- SEO.
- Produktbilder och marknadsföringsmaterial.
- Pris- och marginalberäkningar.
- Order- och försäljningsanalys.
- Mobilanpassning.
- Printify-integration.
- Framtida Etsy-integration.

Inga ändringar ska publiceras till den aktiva butiken utan mitt godkännande.

Kunduppgifter och betalningsinformation ska skyddas. Ge inte AI-agenter mer åtkomst än de behöver.

ChatGPT har identifierat en Shopify-integration som jag kan ansluta. Claude behöver separat behörig åtkomst.

## 10. Jarvis – framtida övergripande AI-assistent

Jag vill på sikt bygga en egen Jarvis.

Jarvis ska kunna integrera:

- Development Hub.
- Alla mina app- och spelprojekt.
- GitHub.
- Shopify och e-handeln.
- AI Trading System.
- Framtida privata och företagsrelaterade verktyg.

Development Hub ska byggas modulärt och förberedas för en sådan integration, men Jarvis behöver inte byggas i första versionen.

## 11. Föreslagen arbetsordning

1. Skapa privat ah-core-development-hub på GitHub.
2. Ge både ChatGPT/Codex och Claude åtkomst.
3. Importera hela den befintliga app- och spelplanen.
4. Bevara samtliga originalpromptar.
5. Skapa gemensamma utvecklingsregler.
6. Granska befintliga projektinstruktioner.
7. Skapa AGENTS.md och CLAUDE.md.
8. Låt Claude och ChatGPT göra oberoende arkitekturförslag.
9. Jämför teknik, säkerhet, kostnader och skalbarhet.
10. Godkänn en gemensam arkitektur.
11. Bygg Development Hub V1.0.
12. Integrera OpenAI och Claude.
13. Bygg AI Discussion Room.
14. Bygg projektregister och gemensamt minne.
15. Inför arbetsfördelning och GitHub-integration.
16. Inför ömsesidig kodgranskning och automatiska tester.
17. Anslut EVLUNZA som separat projekt.
18. Fortsätt slutföra Elfönstret och Flowenia.
19. Påbörja AH Core Portfolio & AI Trading System enligt beslutad prioritering.
20. Fortsätt med resterande appar och spel.
21. Integrera Jarvis senare.

Elfönstrets pågående test och nödvändiga underhåll av befintliga projekt ska kunna fortsätta parallellt.

## 12. Första uppgiften till Claude

Jag vill nu att du granskar hela den här planen oberoende.

Skriv inte någon produktionskod ännu.

Jag vill ha din egen bedömning av:

1. Hur vi bäst bygger Development Hub.
2. Hur ChatGPT/Codex och Claude Code faktiskt kan kommunicera och samarbeta.
3. Hur vi kan använda befintliga abonnemang och undvika onödiga API-kostnader.
4. Vilka integrationer och behörigheter som krävs.
5. Vilken teknisk arkitektur du rekommenderar.
6. Hur vi skapar ett gemensamt projektminne.
7. Hur vi bör synkronisera AGENTS.md och CLAUDE.md.
8. Hur vi undviker kodkonflikter och skyddar befintliga appar.
9. Hur vi utvecklar säkert från mobilen och andra datorer.
10. Hur vi bör organisera EVLUNZA och Shopify.
11. Hur du bedömer AI Trading System och portföljmodulen.
12. Vilka risker, problem eller bättre alternativ du identifierar.

Du behöver inte hålla med ChatGPT. Jag vill att du är kritisk, kreativ och föreslår förbättringar.

Avsluta med ett konkret arkitekturförslag, en rekommenderad första version, en kostnadsuppskattning och en lista över beslut som jag behöver godkänna.

När båda AI-partnernas förslag är framtagna ska vi jämföra dem och fatta gemensamma beslut innan vi påbörjar utvecklingen.