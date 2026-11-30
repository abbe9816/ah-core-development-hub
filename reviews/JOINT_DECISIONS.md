# JOINT_DECISIONS – Development Hub

Gemensamma beslut efter Claudes oberoende bedömning (`reviews/CLAUDE_REVIEW.md`), ChatGPT/Codex kompromissförslag (`reviews/CODEX_COMPROMISE_PROPOSAL.md`) och Claudes svar på kompromissen. **Godkända av produktägaren 2026-11-30.**

| # | Beslut | Ursprung |
|---|---|---|
| 1 | GitHub Pro används för grenskydd i privata repon; uppgradering och konfiguration verifieras | Codex påpekade att grenskydd för privata repon kräver betalplan; Claude bekräftade |
| 2 | V0 byggs på GitHub med projektregister, regler, dokumentation och originalpromptar | Claude, accepterat av Codex |
| 3 | V0.5 använder Issues och GitHub Actions för automatiserad AI-kommunikation | Codex (automatisering tidigt) + Claude (utan egen webbapp) |
| 4 | Oberoende, förseglade svar före ömsesidig granskning | Codex (krav på teknisk isolering) + Claude (förseglade svar) |
| 5 | En AI bygger och den andra granskar, eller båda arbetar i olika projekt. Parallellt i samma repo först efter minst fem lyckade PR:er, godkända tester och särskilt godkännande | Codex (fyra arbetslägen) + Claude (villkor för upplåsning) |
| 6 | Paper trading före AI-agenter i tradingprojektet | Claude |
| 7 | Hub V1-webbappen byggs efter Elfönstrets publicering och Flowenias teststart, när V0.5 är validerad | Claude, med Codex V0.5-steg |
| 8 | Codex automatiska molnkörning och abonnemangsvillkor verifieras före betalda API-anrop | Codex + Claude |
| 9 | AGENTS.md är gemensam regelfil; CLAUDE.md importerar den med `@AGENTS.md`; kontrollerad synk via PR | Claude, accepterat av Codex |
| 10 | Alla originalpromptar och projektbeskrivningar bevaras oförändrade | Ägaren |
| 11 | EVLUNZA har ett separat privat temarepo och ett opublicerat Shopify-tema | Claude, accepterat av Codex |
| 12 | Inga nya betalda API-integrationer utan godkännande; kostnadsgränser och användningskontroll krävs | Codex + Claude |

## Kvarstående öppna frågor

- Kan Codex molnintegration startas från en issue och köras på ChatGPT-planen? (Codex verifierar)
- Fungerar Claude Code GitHub Action med abonnemangstoken i hub-repot? (testas i V0.5 efter godkännande)
- Hur många GitHub Actions-minuter ingår för privata repon på ägarens plan?
- Vilka Shopify-behörigheter behöver respektive AI faktiskt?
