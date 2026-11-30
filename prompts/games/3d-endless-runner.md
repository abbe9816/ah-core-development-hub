<!-- Ordagrant utdrag ur prompts/ORIGINAL_APP_GAME_PLAN.md, avsnitt "3D endless runner (Subway Surfers-stil)". Ändra inte här: originalet är källan. -->

### 3D endless runner (Subway Surfers-stil)

```text
Vi ska bygga ett 3D endless runner-spel för mobilen i stil med Subway Surfers, för Google Play och App Store, på engelska för en global marknad. Jag är nybörjare på spelutveckling och jobbar ensam under studionamnet AH Core. Förklara steg för steg på svenska.

INSPIRATION: Jag har sett en video där någon byggde ett 3D-mobilspel i Unity med Claude, och skapade huvudfiguren med AI (Tripo AI) och riggade den med spring- och hoppanimationer. Jag vill jobba på samma sätt.

SPELET: Figuren springer framåt automatiskt i tre filer. Man sveper vänster/höger för att byta fil, uppåt för att hoppa och nedåt för att glida under hinder. Mynt att samla, power-ups (t.ex. magnet, jetpack, dubbla poäng), farten ökar gradvis, topplista, dagliga uppdrag och upplåsbara figurer och skins.

EGET: Allt måste vara vårt eget: namn, figurer, miljö, färger och stil. Inget från Subway Surfers får kopieras, bara genren. Föreslå 5 egna teman och huvudfigurer som sticker ut.

TEKNIK: Unity (eller Godot om du tycker det passar bättre för en nybörjare, förklara varför). 3D-figurer med AI-verktyg (t.ex. Tripo AI eller Higgsfield) som sedan riggas och animeras. Spelet måste flyta bra på billigare Android-telefoner.

ARBETSSÄTT FRÅN VIDEON (Ülviye Suna, "Claude ile Unity Kullanarak 3D Mobil Oyun"):
1. Tripo AI: skapa figurbild i T-pose → 3D-modell med quad-topologi (smart mesh) → förbättra detaljer där figuren syns mest (ryggen och håret, eftersom man ser figuren bakifrån) → textur → smart UV → ta bort ljus och skuggor från texturen → rigg (Unity humanoid) → animationer: stå, springa, hoppa, glida/huka, död/falla baklänges.
2. Samma steg för jagaren.
3. Tripo DCC Bridge skickar figurerna direkt till Unity.
4. Gratis miljöer och hinder från Unity Asset Store (kolla licensen för kommersiellt bruk).
5. Claude kopplas till Unity via ett tillägg/connector och bygger själva spelet; första versionen tog ca 15–20 min.
6. Testa i Unity, sedan mobilvy och touchstyrning.
Förklara var vi gör annorlunda för att nå butikskvalitet (riktiga Android- och iOS-byggen från Unity, egna assets, prestanda), och vad Tripo kostar.

PENGAR: Skins och figurer, belöningsreklam (fortsätt efter krasch, dubbla mynt), VIP-prenumeration som tar bort reklam, säsongspass. Inget orättvist betala-för-att-vinna.

Börja med tema-förslagen, och bygg sedan en spelbar prototyp med en figur, tre filer, hinder och mynt.
```
