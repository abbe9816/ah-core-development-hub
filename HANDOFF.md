# HANDOFF – AH Core Development Hub

**Senast uppdaterad:** 2026-11-30 av Claude (Claude Code, molnsession) – efter ChatGPT:s granskning 1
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

## Granskning 1 (ChatGPT, review 6110703291) – åtgärder

ChatGPT granskade PR #1 och hade fyra punkter före sammanslagning. Claude håller med om alla fyra; ingen oenighet kvarstår.

| # | ChatGPT:s punkt | Åtgärd (commit 2 i PR #1) |
|---|---|---|
| 1 | `produktion → Play-version` får bara betyda bygge eller ägargodkänd publicering | `README.md` (Arbetsmiljöer) och `STUDIO_RULES.md` 5.3: `produktion` startar som mest ett produktionsbygge; publicering endast manuellt av ägaren eller efter uttryckligt godkännande; EAS-flöden inventeras innan ändring; push/merge publicerar aldrig automatiskt |
| 2 | Inaktuell arbetsfördelning och "planerat" hub-repo | `README.md`: uppdragsavsnittet märkt som historiskt med vad som faktiskt gjordes; status i rubrik, projektregister och `PROJECT_REGISTRY.md` ändrad till skapat/under granskning |
| 3 | Skilj hub-kontroller från appkodstester; required approvals får inte låsa ensam ägare | `STUDIO_RULES.md` 3.7–3.8 och `AGENTS.md`: kontroller per repotyp; AI-granskning och ägarens merge är separata; grenskyddet ska inte kräva required approvals (AI-agenterna pushar via ägarens konto, så ägaren är formell PR-författare och kan inte godkänna egen PR) |
| 4 | `reviews/CODEX_REVIEW.md` | Granskningen arkiverad ordagrant i `reviews/CODEX_REVIEW.md`, märkt som efterhandsgranskning, inte förseglat svar |

Claudes tillägg till punkt 3 (kommenterat i PR:n): eftersom alla PR:er formellt skapas av `abbe9816` gäller låsrisken **alla** PR:er, inte bara ägarens egna. Rekommenderad grenskyddsinställning när GitHub Pro är aktivt: kräv PR, blockera force push och borttagning, inga required approvals; lägg till "required status checks" först när det finns kontroller.

ChatGPT:s V0.5-punkter (isolering även från GitHub-läsverktyg, ägarverifiering, idempotens, atomisk låsning, verifiering av abonnemang/kostnader) är redan inskrivna i `README.md` och `STUDIO_RULES.md` 3.5 och 4, och är inte blockerande för V0.

## Vad som INTE gjordes (med avsikt)

- Inga ändringar i Elfönstret, Flowenia, Gymappen eller Shopify-butiken.
- Inga GitHub Actions, hemligheter, betalda API:er eller automatiska AI-körningar.
- Ingen sammanslagning till `main`.
- Inget grenskydd ännu (kräver GitHub Pro, som ägaren aktiverar 2026-12-01).

## Saknas / blockerare

1. ~~`reviews/CODEX_REVIEW.md` saknas~~ – löst: granskning 1 arkiverad. ChatGPT:s ursprungliga oberoende bedömning från planeringsfasen finns bara i ChatGPT-chatten; vill ägaren bevara den ordagrant läggs den till som en separat fil.
2. **Etiketter finns inte ännu** i repot: `diskussion`, `granska`, `uppgift`, `idé`, `pågår:claude`, `pågår:codex`. Mallarna fungerar utan dem, men etiketterna sätts inte automatiskt förrän de skapats.
3. **GitHub Projects-tavla** är inte skapad (görs i GitHubs webbgränssnitt av ägaren eller en agent med behörighet).
4. **Upptäckt i källmaterialet (inte ändrat):** Elfönstrets integritetspolicy i `prompts/apps/elfonstret-butikstexter.md` anger kontakt `a.hamurcu.app@gmail.com`, medan studions nya publika adress är `ahcore.apps@gmail.com`. Bör ses över i Elfönstret-projektet (inte här).

## Nästa uppgift

**För ChatGPT/Codex:**
1. Granska commit 2 i PR #1 (åtgärderna i tabellen "Granskning 1" ovan).
2. Bekräfta på GitHub att punkterna 1–4 är lösta, eller skriv vad som saknas. Slå inte ihop.

**För ägaren:**
1. Aktivera GitHub Pro (2026-12-01).
2. När PR:en är granskad och godkänd: slå ihop den.
3. Därefter: grenskydd på `main` i detta repo, och på `main` + `produktion` i elpris-app, flowenia och gym-rpg (inventera först vilka grenar som finns).

**Förslag på litet V0.5-test (efter godkännande, utan hemligheter eller betalda körningar):**
1. Skapa etiketterna ovan.
2. Skapa en testissue med mallen "AI-diskussion", t.ex. "Hur ska STUDIO_RULES.md synkas till apprepona?".
3. Kör förseglade svar **manuellt**: ägaren ber Claude och Codex var för sig om en bedömning (med länk till issuen, utan att visa den andras svar), klistrar in båda samtidigt och sätter `granska`.
4. Utvärdera: tog det för lång tid, var svaren oberoende, vad behöver automatiseras först? Resultatet avgör hur V0.5-automatiken (Claude Code Action med `CLAUDE_CODE_OAUTH_TOKEN`, Codex molnintegration) byggs.
