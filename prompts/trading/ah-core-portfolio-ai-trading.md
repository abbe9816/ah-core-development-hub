<!-- Ordagrant utdrag ur prompts/AH_CORE_UTVECKLINGSPLAN_V1.md, avsnitt 8. Ändra inte här: originalet är källan. -->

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
