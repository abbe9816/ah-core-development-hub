# AGENTS.md – AH Core Development Hub

Gemensam instruktionsfil för alla AI-agenter (Codex läser den direkt; Claude Code importerar den via `CLAUDE.md`).

## Läs först, i den här ordningen

1. `STUDIO_RULES.md` – gemensamma regler för hela studion (gäller alltid).
2. `HANDOFF.md` – vad som gjordes senast och vad som är nästa uppgift.
3. `README.md` – vision, beslut, arbetsmiljöer och planerad struktur.
4. `DECISIONS.md` och `reviews/JOINT_DECISIONS.md` – fattade beslut.
5. `PROJECT_REGISTRY.md` och `ROADMAP.md` – projekt och ordning.
6. `prompts/` – originalpromptar. **Ändra aldrig dessa filer.**

## Det här repot

- Privat hub-repo för AH Core: regler, projektregister, beslut, originalpromptar och mallar.
- Innehåller **ingen appkod**. Appar ligger i egna repon (se `PROJECT_REGISTRY.md`).
- V0: inga GitHub Actions-flöden, inga hemligheter och inga betalda eller automatiska AI-körningar.

## Hårda regler (kortversion av STUDIO_RULES.md)

- Svara ägaren på svenska, steg för steg.
- Egen branch per uppgift (`claude/…` eller `codex/…`), PR till `main`, ägaren slår ihop själv. AI-granskning ersätter inte ägarens beslut.
- Kontroller i det här repot: filstruktur, länkar, oförändrade originalpromptar och inga hemligheter (TypeScript/lint gäller apprepon, inte hub-dokumentationen).
- Ändra inte andra repon (Elfönstret, Flowenia, Gymappen) eller Shopify-butiken från en uppgift i det här repot.
- Inga hemligheter i Git. Inga betalda API-anrop eller automatiska AI-körningar utan godkännande.
- Ingen publicering till Google Play, App Store eller aktiv Shopify-butik.
- Uppdatera `HANDOFF.md` innan du avslutar.
