# Versionshistorik / Release notes

## 0.2.7 — 2026-12-07

- Markera en sträcka och rita ut ett utstick, eller välj Lägg till utstick med högerklick.
- Gemensam måttruta med avstånd från valfri ändpunkt och fysisk utstickslängd. Förhandsvisning och avbryt ändrar inte projektet.
- Ursprunglig sträcklängd och befintliga kablars kaplängder bevaras; hela utsticket kan ångras i ett steg.
- En rad per kabel i ritningens och PDF:ens informationsrutor, med färgmarkeringar kvar.
- 32 automatiserade tester godkända lokalt (11 beräkningar, 21 webbläsarflöden).

English: measured branch creation from selected segments or context menus; physical length preservation, atomic undo, and one line per cable in drawing/PDF information cards.

## 0.2.6 — 2026-12-07

- Kabelkorten visar färgmarkeringar, även tvåfärgade, och tydligare uppdelning av märkning, sträcka, area och kaplängd.
- Rutan vid en punkt visar alltid den punkten först, t.ex. N6 → N8 och N6 → N1. Samma ordning används i högerlistan när punkten är vald.
- PDF-ritningen får samma kortlayout; lagrade Från/Till och kaplistans kolumner behålls.
- 27 automatiserade tester godkända lokalt.

## 0.2.5 — 2026-12-07

- Hela informationskortet, inklusive textraderna, väljer kortets kabelgrupp.
- Sök i aktuell lista på märkning, från/till, färg och area; rensa med krysset.
- Klick på tom rityta i markeringsläget visar alla kablar och rensar sökningen.
- Kabelklick markerar vägen; Redigera eller Lägg till kabel öppnar formuläret.
- Korten kan fortfarande dras via sin text.
- 26 automatiserade tester godkända lokalt.

## 0.2.4 — 2026-12-07

- Klick på segment visar endast kablar som passerar segmentet.
- Klick på en punkt eller informationsruta visar kablar som börjar eller slutar där.
- Visa alla kablar återställer listan; filtret behålls under redigering.
- 25 automatiserade tester godkända lokalt.

## 0.2.3 — 2026-12-07

- Tydligare kabelknappar: Redigera på kortet, Lägg till kabel för nya kablar och Spara ändringar under redigering. Även uppdaterat på engelska.

## 0.2.2 — 2026-12-07

- En enda topprad med menyer, projektnamn och revision.
- Flytande ritverktyg och sparstatus längst ner ger mer rityta.
- Fixat kabelrutor som försvann när stammen ritades vidare, exempelvis från N8 till N9 för en kabel N6–N8. Gäller även PDF.
- Projektegenskaper finns under Arkiv, även på mobilen.
- 24 automatiserade tester godkända lokalt, inklusive kabelrutornas beständighet och layout i fyra skärmbredder.

## 0.2.1 — 2026-12-07

- Menyrad: Arkiv, Redigera, Visa, Rita, Kablar och Hjälp.
- Kompakt verktygsfält med ikoner och mer plats för ritningen.
- Tydlig Rev.-etikett samt egenskaper för vald punkt, segment eller kabel.
- Visningslager under Visa; högerpanelen kan stängas.
- Mobilmeny och utfällbar egenskapspanel.
- 19 automatiserade tester godkända lokalt, inklusive meny- och mobilkontroller.

English: application menus, compact icon toolbar, larger canvas, contextual properties, explicit revision label and mobile drawers.

## 0.2.0 — 2026-12-07

- Nytt kompakt CAD-gränssnitt med zoom, panorering, rutnät och flermarkering.
- Fysiska segmentlängder oberoende av punktplacering och korrekta kabelvägar.
- Redigera, duplicera och markera kabelvägar; se kablar genom segment.
- Flyttbara informationsrutor och separata lager för arbetsvy och PDF.
- Flera lokala projekt, automatisk sparning och komplett `.hlab`-import/export.
- Central svensk/engelsk översättning med direkt språkbyte.
- A4/A3 stående/liggande, separat kaplista och sidnumrerade tillverkningsunderlag.
- CSV-export och kontroll av frånkopplade kablar före tillverkningsexport.
- 9 beräkningstester och 8 webbläsartester godkända, inklusive en stam med 80 kablar och riktiga PDF-filer i samtliga format.

English: CAD navigation, physical wire routing, draggable endpoint details, local project files, live Swedish/English UI, A4/A3 manufacturing PDF with a separate cut list, and CSV export. Verified with 17 automated tests.

## 0.1.0

Första PWA-versionen med ritning av kabelstammar och grundläggande kabelhantering.
