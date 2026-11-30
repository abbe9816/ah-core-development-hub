# Elfönstret – Butikstexter

Nov 6, 2026 · @Abdurrahman

## Appfakta

Allt du behöver klistra in i Google Play och App Store i steg 7. Längderna är kontrollerade mot butikernas gränser.

| Uppgift | Värde |
| --- | --- |
| Appnamn | Elfönstret |
| App-id (Android och iPhone) | se.elfonstret.app – kan aldrig ändras efter publicering |
| Version | 1.0.0 |
| Kategori | Verktyg (Google Play) / Verktyg (App Store) |
| Elområden | SE1, SE2, SE3, SE4 |
| Pris | Gratis (Premium läggs till i steg 8) |
| Prisdata | Spotpris från Nord Pool via elprisetjustnu.se, inkl. moms |

## Google Play

| Fält | Max | Text |
| --- | --- | --- |
| Appnamn | 30 tecken | Elfönstret – Elpris idag |
| Kort beskrivning | 80 tecken | Se när elen är billigast idag och imorgon – och vad du sparar på att vänta. |
| Lång beskrivning | 4 000 tecken | Se avsnittet Lång beskrivning nedan |

## App Store

| Fält | Max | Text |
| --- | --- | --- |
| Namn | 30 tecken | Elfönstret – Elpris idag |
| Underrubrik | 30 tecken | Se när elen är billigast |
| Nyckelord | 100 tecken | elpris,spotpris,elområde,SE3,SE4,SE1,SE2,timpris,kvartspris,nordpool,elbil,laddning,billig el,ström |
| Reklamtext | 170 tecken | Elpriset ändras varje timme. Elfönstret visar när det är billigast – så att du kan tvätta, diska och ladda bilen när elen kostar minst. |
| Beskrivning | 4 000 tecken | Se avsnittet Lång beskrivning nedan |

Nyckelorden skrivs med bara kommatecken, utan mellanslag. Reklamtexten kan ändras när som helst utan ny granskning hos Apple.

## Lång beskrivning

Samma text i båda butikerna. Kopiera allt i rutan.

```text
Elpriset ändras hela tiden – och skillnaden mellan dygnets dyraste och billigaste timmar kan vara stor. Elfönstret visar på ett ögonblick när det lönar sig att använda el.

ELPRISET IDAG
• Priset just nu, i öre/kWh
• Tydligt diagram timme för timme – blått är billigt, orange är dyrt
• Dygnets billigaste fönster, så att du vet när du ska starta tvätten
• Morgondagens priser, från runt kl 13

VAD KOSTAR DET?
Se vad tvätt, disk, torktumlare och billaddning kostar om du startar nu – jämfört med den billigaste tiden. Appen visar hur mycket du sparar på att vänta. Lägg till egna apparater, som ugn eller bastu.

NOTISER
• Få veta när morgondagens priser har kommit
• Få en påminnelse en halvtimme innan elen blir som billigast

ALLA ELOMRÅDEN
Fungerar i hela Sverige: SE1, SE2, SE3 och SE4. Välj ditt elområde en gång, så kommer appen ihåg det.

ENKEL OCH ÄRLIG
Inget konto, ingen inloggning och ingen insamling av personuppgifter. Dina inställningar sparas bara i din telefon.

Om priserna: Elfönstret visar spotpriset från Nord Pool inklusive moms. Elnätsavgift, energiskatt och elbolagets påslag tillkommer och syns på din elräkning.
```

## Att göra inför publiceringen

- [x] Ikon klar och inlagd i assets/images
- [x] app.json uppdaterad med namn, ikon och app-id
- [x] Ta fyra skärmbilder: Idag, Kalkyl, Notiser och Imorgon (efter kl 13)
- [ ] Gör butiksbilder i rätt storlek för Google Play och App Store
- [ ] Dölj Premium-kortet ”Kommer snart” – Apple nekar appar som visar funktioner som inte finns än
- [ ] Integritetspolicy publicerad på sites.google.com/view/elfonstret-integritet – länka den även i appen (Inställningar)
- [ ] Skapa konto hos Google Play Console (engångsavgift) och Apple Developer Program (årsavgift)
- [ ] Bygg appen med EAS Build och testa notiserna i den riktiga appen

## Integritetspolicy

Kopiera allt från rubriken nedan till Google Sites. Publicerad på https://sites.google.com/view/elfonstret-integritet (kontakt: a.hamurcu.app@gmail.com).

### Integritetspolicy för Elfönstret

Senast uppdaterad: 7 november 2026

Elfönstret är en app som visar elpriset i Sverige. Appen utvecklas av Abdürrahman Hamurcu, Sverige. Den här policyn förklarar vilka uppgifter appen hanterar.

**Kort sagt:** Elfönstret har inget konto och ingen inloggning, visar ingen reklam och samlar inte in personuppgifter om dig.

**Uppgifter som sparas i din telefon**

För att appen ska komma ihåg dina val sparas följande lokalt i din telefon:

- vilket elområde du har valt (SE1–SE4)
- vilka notiser du har slått på
- apparater du har lagt till i kalkylen

Uppgifterna lämnar aldrig telefonen och skickas inte till oss. De raderas när du avinstallerar appen.

**Elpriser från internet**

Appen hämtar elpriser från den öppna tjänsten elprisetjustnu.se. Frågan innehåller bara datum och elområde. Som vid alla anrop över internet ser tjänsten din IP-adress tekniskt, men appen skickar inga uppgifter om dig.

**Uppdateringar av appen**

Appen kan hämta små uppdateringar från Expo, som tillhandahåller tekniken bakom appen. Då skickas tekniska uppgifter som appversion och plattform (Android eller iOS), men inga personuppgifter.

**Notiser**

Notiserna planeras direkt i din telefon. Ingen server skickar notiser till dig, och vi lagrar inga uppgifter om dina notiser. Du kan stänga av dem i appen eller i telefonens inställningar.

**Det här gör vi inte**

- Vi samlar inte in namn, e-post, position eller andra personuppgifter.
- Vi använder ingen analys, spårning eller reklam.
- Vi säljer eller delar inga uppgifter med någon.

**Barn**

Appen är inte riktad till barn under 13 år och samlar inte medvetet in uppgifter från barn.

**Ändringar**

Om policyn ändras uppdateras den här sidan och datumet högst upp.

**Kontakt**

Har du frågor? Skriv till a.hamurcu.app@gmail.com.
