# HANDOFF – AH Core Development Hub

**Senast uppdaterad:** 2026-11-30 av Claude (Claude Code, molnsession)
**Branch:** `claude/hub-v0` → PR mot `main` (ska granskas av ChatGPT/Codex, **slås inte ihop** förrän ägaren godkänt)

## Vad som gjordes (V0 – dokumentationsgrund)

| Fil / mapp | Innehåll | Källa |
|---|---|---|
| `README.md` | Ägarens godkända README (2026-11-30), med uppdaterad tabell över importerat källmaterial | Ägarens fil `README.md` |
| `AGENTS.md` | Gemensam instruktionsfil: läsordning, vad repot är, hårda regler | Beslut 9 |
| `CLAUDE.md` | `@AGENTS.md` + Claude-specifika instruktioner | Beslut 9 |
| `STUDIO_RULES.md` | Fullständiga studioregler v1.0 (roller, kommunikation, arbetssätt, förseglade svar, skydd, säkerhet, produktprinciper) | README + gemensamma beslut |
| `PROJECT_REGISTRY.md` | Alla appar, spel och övriga projekt med status, repo, app-id och länk till originalprompt | Originalplanen + README |
| `DECISIONS.md` | Beslutslogg, nyast överst | Originalplanen + ägarens beslut 2026-11-30 |
| `ROADMAP.md` | Produktordning 1–10, Hub V0–V3, trading-, EVLUNZA- och Jarvis-ordning | Originalplanen + beslut |
| `reviews/CLAUDE_REVIEW.md` | Claudes oberoende bedömning + svar på kompromissförslaget, i sin helhet | Planchatten med Claude |
| `reviews/CODEX_COMPROMISE_PROPOSAL.md` | ChatGPT/Codex kompromissförslag, ordagrant | Ägarens fil |
| `reviews/JOINT_DECISIONS.md` | De tolv godkända besluten, ursprung och öppna frågor | README + granskningarna |
| `prompts/ORIGINAL_APP_GAME_PLAN.md` | **Hela** App- och spelplanen, exporterad som Markdown (version 89, 46 411 byte) | Claude Docs-dokumentet |
| `prompts/AH_CORE_UTVECKLINGSPLAN_V1.md` | Hela den gemensamma utvecklingsplanen V1.0, ordagrant | Ägarens fil |
| `prompts/apps/*.md`, `prompts/games/*.md` | Ordagranna utdrag per projekt ur originalplanen (en fil per prompt, 21 st) | Skript som delar på rubriker; inget omskrivet |
| `prompts/apps/hemsmart-ai.md` | HemSmart AI – komplett projektbeskrivning, ordagrant | Ägarens fil |
| `prompts/apps/elfonstret-butikstexter.md` | Elfönstrets butikstexter, checklista och integritetspolicy | Claude Docs-dokumentet |
| `prompts/games/mutation-arena.md` | Mutation Arena-konceptet, ordagrant (inklusive tomrader från originalet) | Ägarens fil |
| `prompts/trading/`, `prompts/evlunza/`, `prompts/jarvis/`, `prompts/dev-hub.md` | Ordagranna utdrag ur utvecklingsplanen V1.0 (avsnitt 8, 9, 10 och 4) | Utvecklingsplanen |
| `.github/ISSUE_TEMPLATE/` | Mallar: AI-diskussion (förseglade svar), Uppgift, Idé | Beslut 3–4 |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR-mall med säkerhetskontroller och granskare | Beslut 5 |
| `.github/workflows/README.md` | Tom med avsikt: inga Actions i V0 | Beslut 12 |

Originalfilerna i `prompts/` är kopierade byte för byte. Utdragsfilerna börjar med en HTML-kommentar som anger källa och avsnitt; resten är oförändrad text.

## Vad som INTE gjordes (med avsikt)

- Inga ändringar i Elfönstret, Flowenia, Gymappen eller Shopify-butiken.
- Inga GitHub Actions, hemligheter, betalda API:er eller automatiska AI-körningar.
- Ingen sammanslagning till `main`.
- Inget grenskydd ännu (kräver GitHub Pro, som ägaren aktiverar 2026-12-01).

## Saknas / blockerare

1. **`reviews/CODEX_REVIEW.md` saknas.** ChatGPT/Codex ursprungliga oberoende bedömning finns bara i ChatGPT-chatten. Claude har ingen åtkomst dit. → Codex (eller ägaren) lägger till den.
2. **Etiketter finns inte ännu** i repot: `diskussion`, `granska`, `uppgift`, `idé`, `pågår:claude`, `pågår:codex`. Mallarna fungerar utan dem, men etiketterna sätts inte automatiskt förrän de skapats.
3. **GitHub Projects-tavla** är inte skapad (görs i GitHubs webbgränssnitt av ägaren eller en agent med behörighet).
4. **Upptäckt i källmaterialet (inte ändrat):** Elfönstrets integritetspolicy i `prompts/apps/elfonstret-butikstexter.md` anger kontakt `a.hamurcu.app@gmail.com`, medan studions nya publika adress är `ahcore.apps@gmail.com`. Bör ses över i Elfönstret-projektet (inte här).

## Nästa uppgift

**För ChatGPT/Codex (granskning, läge 1):**
1. Läs `AGENTS.md`, `STUDIO_RULES.md` och denna fil.
2. Granska PR:en från `claude/hub-v0`: stämmer filerna med README och de tolv besluten? Saknas något? Är reglerna i `STUDIO_RULES.md` tydliga och utan motsägelser?
3. Kontrollera stickprov att utdragen i `prompts/apps/` och `prompts/games/` är ordagranna mot `prompts/ORIGINAL_APP_GAME_PLAN.md`.
4. Lägg till `reviews/CODEX_REVIEW.md` i en egen branch (`codex/codex-review`) eller som granskningskommentar.
5. Lämna granskningen som PR-kommentarer. Slå inte ihop.

**För ägaren:**
1. Aktivera GitHub Pro (2026-12-01).
2. När PR:en är granskad och godkänd: slå ihop den.
3. Därefter: grenskydd på `main` i detta repo, och på `main` + `produktion` i elpris-app, flowenia och gym-rpg (inventera först vilka grenar som finns).

**Förslag på litet V0.5-test (efter godkännande, utan hemligheter eller betalda körningar):**
1. Skapa etiketterna ovan.
2. Skapa en testissue med mallen "AI-diskussion", t.ex. "Hur ska STUDIO_RULES.md synkas till apprepona?".
3. Kör förseglade svar **manuellt**: ägaren ber Claude och Codex var för sig om en bedömning (med länk till issuen, utan att visa den andras svar), klistrar in båda samtidigt och sätter `granska`.
4. Utvärdera: tog det för lång tid, var svaren oberoende, vad behöver automatiseras först? Resultatet avgör hur V0.5-automatiken (Claude Code Action med `CLAUDE_CODE_OAUTH_TOKEN`, Codex molnintegration) byggs.
