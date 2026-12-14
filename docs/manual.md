# HarnessLab – användarhandbok

[Svenska startsidan](../README.sv.md) · [English manual](manual.en.md) · [Öppna appen](https://harnesslab.app/)

1. [Kom igång](#kom-igång)
2. [Rita och måttsätt stammen](#rita-och-måttsätt-stammen)
3. [Lägg till och följ kablar](#lägg-till-och-följ-kablar)
4. [Gör ritningen läsbar](#gör-ritningen-läsbar)
5. [Spara och flytta projekt](#spara-och-flytta-projekt)
6. [Exportera tillverkningsunderlag](#exportera-tillverkningsunderlag)
7. [Mobil, språk och kortkommandon](#mobil-språk-och-kortkommandon)
8. [Felsökning](#felsökning)

## Kom igång

Öppna appen och välj **Öppna demostam (200 kablar)** för att prova en tillfällig exempelstam utan inloggning. Demon autosparas inte. Välj **Fortsätt lokalt** för att arbeta utan konto, eller logga in för att jobba med ett molnprojekt som du har tillgång till. Ange projektnamn och revision under projektegenskaper så att de följer med till PDF:en.

## Rita och måttsätt stammen

1. Välj **Rita stam**. Lägg ut punkter och dra segment mellan dem. Markera ett segment för att ange dess verkliga längd i millimeter.
2. För ett utstick: markera segmentet, välj **Rita stam** och klicka där utsticket ska sluta. På datorn kan du även högerklicka och välja **Lägg till utstick**.
3. I måttrutan väljer du vilken ändpunkt du mäter från. Ange avståndet till förgreningen och utstickets längd. De två delarna av huvudsegmentet behåller den ursprungliga längden tillsammans. Hela utsticket kan ångras i ett steg.

> [!IMPORTANT]
> Ritningen är schematisk. Om du flyttar en punkt ändras inte segmentets verkliga längd. Ändra måttet, inte punktens placering, när verkligheten ändras.

## Lägg till och följ kablar

Välj **Kablar → Lägg till kabel**. Ange startpunkt, slutpunkt, märkning, färg, area och kapmån. På datorn kan du markera två punkter med Ctrl/⌘-klick innan du öppnar formuläret för att fylla i ändpunkterna.

- Välj en **kabel** för att se hela dess väg.
- Välj ett **segment** för att se vilka kablar som passerar det.
- Välj en **punkt eller ett informationskort** för att se kablarna som börjar eller slutar där. Klicka på en tom del av ritningen i markeringsläget för att återställa urvalet.

Kaplängden är den kortaste sammanhängande vägen mätt i millimeter längs segmenten, plus kabelns kapmån. Exempel: 450 mm + 300 mm segment + 100 mm kapmån = **850 mm**. Om två vägar är möjliga väljer appen den kortaste enligt de angivna måtten. Kontrollera den markerade vägen om stammen innehåller en slinga.

## Gör ritningen läsbar

- **Visa → Anpassa kort:** Välj fält, fältordning, täthet och kabelordning. Förhandsvisningen ändras direkt; ändringarna sparas när du bekräftar.
- **Anpassa detta kort:** Ge en enskild punkt ett annat kortutseende utan att ändra de andra. Kortet kan återgå till projektets inställningar.
- **Visa → Städa ritningen:** Jämför **Före** med **Förslag** och välj **Använd layout** om det blir tydligare. Funktionen flyttar punkter och kort utan att ändra mått, kablar eller förbindelser. För täta ritningar kan du sedan flytta enskilda kort för hand.

## Spara och flytta projekt

| Läge | Var finns projektet? | Så flyttar du det |
| --- | --- | --- |
| **Lokalt** | I den webbläsare där du ritade. Inget konto krävs. | **Arkiv → Spara projektfil (.hlab)**, öppna sedan filen på den andra enheten. |
| **Online** | Privat under ditt konto. Registrering kräver inbjudan och e-postbekräftelse. | Logga in på den andra enheten och öppna projektet under **Mina projekt**. |

När en lokal stam är öppen, välj **Arkiv → Spara i molnet**. Du kan också välja **Spara i molnet** i stammens **⋯**-meny i **Mina projekt**. Logga in om du blir ombedd. När du sparar från ritvyn ligger originalet kvar lokalt och du fortsätter redigera molnkopian, som därefter sparas automatiskt. För att exportera en onlinekopia kan du öppna projektets **⋯ → Projektfil (.hlab)**.

### Organisera stammar i mappar

Skapa en **Ny mapp** under Mina projekt. Lokala mappar och onlinemappar hålls isär. Välj **⋯ → Flytta till mapp** på en stam för att sortera den. Om du raderar en mapp behålls stammarna och flyttas ut ur mappen.

Online sparas projektet ungefär **1,5 sekunder efter sista ändringen**. Vänta tills det står **Sparat online** innan du stänger appen eller byter enhet. Om nätet bryts ligger den senaste ändringen kvar i en lokal återställningskopia på den enhet du använde. Öppna projektet igen där för att försöka synka på nytt. Vid en konflikt: välj **Arkiv → Spara som lokal kopia** så att båda versionerna finns kvar och kan jämföras.

> [!TIP]
> Exportera en `.hlab`-fil vid viktiga revisioner. PDF och CSV är tillverkningsunderlag, inte redigerbara säkerhetskopior.

## Exportera tillverkningsunderlag

| Format | Vad får du? | När använder du det? |
| --- | --- | --- |
| **PDF** | Ritning i A4 eller A3, stående eller liggande, med numrerade sidor och kaplista på egna blad. | För montering, granskning och utskrift. |
| **CSV** | Kaplista med bland annat märkning, Från/Till, färg, area och kaplängd. | För kalkylblad eller vidare bearbetning. |
| **.hlab** | Hela projektet som redigerbar fil. | För backup, delning och fortsatt arbete. |

Välj **Arkiv → PDF / utskrift**, ställ in pappersformat, orientering och synliga lager. **Kortutseende i PDF** ändrar utskriftskorten utan att ändra ritvyn. Välj **Förhandsgranska / spara PDF** och använd webbläsarens utskriftsdialog för att spara filen. **Arkiv → Exportera kaplista (CSV)** sparar hela projektets kaplista, oavsett vilket segment du har markerat.

Välj **Classic** eller **Dark** för PDF:en oberoende av ritvyns tema. Spara en exportprofil om du vill återanvända inställningarna på samma enhet.

![Tidigare exempel på en PDF-ritning med titel och revision](../assets/pdf-demo.webp)

*Första bladet visar ritningen. Kaplistan börjar på nästa blad.*

Kontrollera före tillverkning: rätt revision, verkliga mått, kabelvägar och kapmån. Kablar som saknar en sammanhängande väg måste åtgärdas innan du kan exportera tillverkningsunderlag.

## Mobil, språk och kortkommandon

På mobilen flyttar du den flytande ritverktygsraden med handtaget. Under **Fler verktyg** kan du växla riktning eller återställa placeringen. Stående och liggande läge sparar sina inställningar separat. I liggande läge öppnas panelerna ovanpå ritningen. Nyp för att zooma. På datorn ligger menyerna ovanför ritningen. Växla mellan svenska och engelska i språkinställningarna.

| Åtgärd | Dator |
| --- | --- |
| Rita / markera / anpassa vy | D / V / F |
| Panorera | Mellanknapp eller blanksteg + dra |
| Öppna fil / nytt projekt / spara | Ctrl/⌘ + O / N / S |
| Ångra / gör om | Ctrl/⌘ + Z / Ctrl/⌘ + Shift + Z |
| Radera markerat | Delete |

## Felsökning

- **Ett lokalt projekt saknas:** Öppna samma webbläsare och profil där det skapades. Om webbläsardata har rensats, öppna den senaste exporterade `.hlab`-filen.
- **Ändringar syns inte på en annan enhet:** Kontrollera att det är ett onlineprojekt och att originalenheten visar **Sparat online**. Öppna projektet igen på enheten som ska läsa in det.
- **Bekräftelsemejlet kom inte:** Kontrollera skräppost och att adressen stämmer med inbjudan. Om mejlet fortfarande saknas, be avsändaren av inbjudan om hjälp via en privat kanal.
- **PDF öppnas inte:** Tillåt popupfönster för HarnessLab och öppna förhandsvisningen igen.
- **Kaplängden är oväntad:** Kontrollera segmentens millimetermått, kabelns kapmån och vilken väg som markeras.
- **En kabel går inte att exportera:** Kontrollera att ändpunkterna är sammanbundna av en obruten kedja av segment.

[Rapportera ett problem på GitHub](https://github.com/ZaGOnXx/HarnessLab/issues). Ange appversion, enhet, webbläsare och steg för att återskapa felet. Använd gärna demostammen. Lägg inte upp lösenord, inbjudningskoder eller privata projektfiler i publika ärenden.

## Nytt i 0.5.0

- **Redigera → Historik och revisioner:** sparad ångra/gör om med tider och ändringstyper. Återställning läggs efter det senaste arbetet, inklusive gör om-steg, och kan själv ångras. Upp till 100 ändringar inom historikbudgeten. Namngivna revisionspunkter sparas separat, upp till 25 inom projektets utrymme, och tas inte bort när vanlig historik åldras.
- **Arkiv → Materialöversikt:** verkliga segmentmått ligger till grund för kabellängd, stamlängd, kabelåtgång per färg/area och antal kablar per segment. Kapmån och inköpsspill är separata. Välj skyddsslang/skyddsrör per segment. Exportera separat CSV/PDF eller inkludera material i PDF-inställningarna.
- **Arkiv → Tillverkning:** digital kaplista med sökning, filtrering, sortering, gruppering, progress och avbockning. Välj en kabel för att visa vägen. Status hålls separat från konstruktionen och gäller den aktuella tillverkningsrevisionen; ändrade kabelmått ger en ny lista.
- **Arkiv → Dela projekt**, eller trepunktsmenyn: ägaren ger registrerade konton behörighet som redigerare, tillverkare eller läsare och kan ändra/återkalla åtkomst. Databasen kontrollerar behörigheterna. Samtidiga konstruktionsändringar ger en konflikt, utan tyst överskrivning; återställningskopian finns kvar på enheten.
- Enhetliga projektkort med status och sortering efter datum, namn eller status. Inloggat arbete använder molnprojekt och återöppnar senaste projektet. Lokala projekt hör till gästläget. Mobilens 56 px navigering och iOS safe area bevaras.


## Punkt- och kabelnummer (från 0.5.10)

N står för Node (punkt), E för Edge (segment) och W för Wire (kabel). Nya punkter, segment och automatiska kabelmärkningar har separata nummerserier. Befintliga namn och ID:n ändras inte. Ett redan upptaget punktnamn hoppas över. Kabelns interna UUID är oberoende av dess synliga märkning.
