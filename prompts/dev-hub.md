<!-- Ordagrant utdrag ur prompts/AH_CORE_UTVECKLINGSPLAN_V1.md, avsnitt 4. Ändra inte här: originalet är källan. -->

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
