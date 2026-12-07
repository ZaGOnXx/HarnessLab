# HarnessLab

[Öppna HarnessLab / Open HarnessLab](https://harnesslab.zagonxx.workers.dev/)

HarnessLab är ett CAD-liknande verktyg för att konstruera kabelstammar och ta fram tillverkningsunderlag. Gränssnittet finns på svenska och engelska. Desktop är den primära arbetsplattformen; surfplatta och mobil har också stöd för grundläggande arbete.

## Menyer och arbetsyta

Från v0.2.2 ryms menyer, projektnamn och revision på en enda rad. Verktygsfältet flyter på ritytan och sparstatus visas längst ner. Arkiv → Projektegenskaper ger tillgång till namn och revision även på mobilen. Kabelrutorna visas vid båda kabeländarna även om stammen fortsätter vidare från en sådan punkt.


Överst finns **Arkiv · Redigera · Visa · Rita · Kablar · Hjälp**, följt av ett kompakt ikonfält. Projektnamn, **Rev.** och sparstatus visas ovanför ritytan. Vänsterpanelen har ersatts av en större rityta; högerpanelen visar egenskaper för den markerade punkten, segmentet eller kabeln och kan stängas. Informationslager finns under **Visa**. På mobilen används menyknapp och en utfällbar egenskapspanel.

Menyerna stöder piltangenter och Escape. Ctrl/Command+O öppnar en lokal fil och Ctrl/Command+N skapar ett nytt projekt.

## Arbeta med en stam

1. Välj **Rita stam**, klicka på en punkt och därefter på ritytan. Markera ett segment, välj **Rita stam** och klicka där utsticket ska sluta. Samma funktion finns via högerklick → **Lägg till utstick**. Ange avstånd från valfri ändpunkt och utstickets längd i måttrutan.
2. Använd **Markera / flytta** för att dra punkter och informationsrutor. Ctrl/Command-klick markerar flera punkter.
3. Markera två punkter för att fylla i Från och Till. Lägg till märkning, färg, area och kapmån.
4. Klicka på en kabel för att markera dess väg. Ett markerat segment visar vilka kablar som passerar det.
5. Exportera tillverkningsritning via **PDF / utskrift**, eller kaplista via **Exportera**.

Fysiska längder anges separat från ritningens placering. Att flytta en punkt ändrar inte kabelns kaplängd. Beräkningen använder den kortaste fysiska vägen genom sammanhängande segment, plus individuell kapmån.

## Filtrera kablar

Klicka på ett segment för att se bara kablar som passerar det. Klicka på en punkt eller informationsruta för att se kablar som börjar eller slutar där. Högerpanelens rubrik visar vilken del listan gäller. **Visa alla kablar** återställer hela listan. Exporterna innehåller fortfarande hela projektet.

Hela informationskortet går att välja, även via textraderna. Sökfältet filtrerar den aktuella listan på märkning, punkt, färg och area. Klick på tom rityta i markeringsläget återställer alla kablar och rensar sökningen. Klick på en kabel i listan markerar vägen; Redigera öppnar formuläret. Lägg till kabel öppnar formuläret för en ny kabel.

Informationsrutorna på ritningen visar en rad per kabel med färgmarkering, märkning, sträcka, area och kaplängd. I en punkts informationsruta visas alltid den punkten först, t.ex. N6 → N8. Detta är visning; kabelns sparade Från/Till och kaplistan ändras inte.

## Lokala projektfiler

**Exportera → Projektfil (.hlab)** sparar en komplett projektfil. **Projekt → Öppna lokal fil** öppnar en fil från datorn eller mobilens filhanterare. Även tidigare `.harnesslab`- och `.json`-filer accepteras.

Projekt sparas automatiskt i den aktuella webbläsaren. Exportera `.hlab` för säkerhetskopiering och överföring mellan enheter. Automatisk molnsynkronisering ingår inte.

## PDF och CSV

A4/A3, stående eller liggande. PDF-visningen ställs in separat från arbetsvyn. Kaplistan börjar på ett eget blad; projekt, revision, datum och sidnummer finns i underlaget. PDF sparas med webbläsarens utskriftsdialog. CSV använder semikolon och UTF-8. Kablar utan sammanhängande väg måste åtgärdas innan tillverkningsexport.

## Kortkommandon

| Funktion | Kommando |
| --- | --- |
| Rita | D |
| Markera | V |
| Anpassa vy | F |
| Panorera | Mellanknapp eller blanksteg + dra; alternativt Panorera-knappen |
| Zooma | Mushjul eller + / − |
| Ångra | Ctrl/Command + Z |
| Gör om | Ctrl/Command + Shift + Z |
| Spara | Ctrl/Command + S |
| Radera markerat | Delete |

## English

HarnessLab is a Swedish/English, desktop-first cable harness design PWA. Draw branches, move points independently of physical lengths, manage wires and allowances, highlight wire routes, and export manufacturing drawings and cut lists. Local `.hlab` files transfer complete projects between devices. PDF supports A4/A3 in portrait/landscape with a separate cut-list sheet. Projects autosave within the current browser; export files for backups.

## Projektinformation

Detta publika repo innehåller dokumentation och versionshistorik. Applikationens källkod utvecklas privat. Inga kontakter eller kontaktstift ingår i denna version. Täta ritningar kan behöva manuell placering av informationsrutor. Drift kräver ingen betald databas; kostnadsfri användning omfattas av Cloudflares fria kvoter.
