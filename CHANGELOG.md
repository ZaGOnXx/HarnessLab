# Versionshistorik / Release notes

## 0.5.44 — 2026-12-10

- Sökrubrik, beskrivning, kanonisk adress, logotyp som sökikon och webbplatskarta för harnesslab.app.
- Search Console-verifiering återstår. harnesslab.se är ännu inte kopplad.

English: search metadata, canonical URL, branded favicon and sitemap. Search Console verification is pending; the .se domain is not connected yet.

## 0.5.43 — 2026-12-10

- Säkrare återställning av lokala projekt, historik och skadade molnkopior. Giltiga konstruktioner och ursprungliga säkerhetskopior behålls.
- Sparfel behålls i kön med högst två automatiska återförsök (efter 3/10 sekunder). Återanslutning och ett nytt uttryckligt sparförsök kan försöka igen. Normal autosparning använder fortsatt 1,5 sekunders väntetid.
- Rättat pekflöde efter panorering och långtryck. Kontroller aktiveras en gång per tryck.
- Långa projektnamn får eget utrymme före trepunktsmenyn. Surfplattans menyrad överlappar inte längre projektuppgifterna.
- 49 modelltester, 174 Chromium-flöden och produktionsbygget godkända lokalt; 17 berörda flöden omkörda efter sista text-/ikonjusteringarna. Inga databasändringar, nya betaltjänster eller krav på gröna tester före publicering.

English: safer isolated guest recovery, validated undo/redo states, explicit recovery of unreadable cloud drafts, retained failed saves with bounded retries, reliable touch activation and compact responsive layout. No database migration or publishing gate. Physical iPhone/PWA remains a device check.

## 0.5.11–0.5.42 — 2026-12-10

- Kompaktare historik, förbättrade kabelkort och kortlinjer, mobilmenyer och pekmarkering.
- Lokal vektor-PDF med egen förhandsvisning, begränsad visningsbuffert och bibehållen vektorkvalitet i exportfilen.
- Centrerade verktygsikoner och automatisk placering av punktnamn runt ritningens innehåll.

English: improved cards/history, card leaders, mobile menus and touch targeting; local vector PDF and in-app preview; toolbar alignment and automatic point-name placement.

## 0.5.10 — 2026-12-09

- Separata nummerserier för punkter (N1, N2…), segment (E1, E2…) och automatiska kabelmärkningar (W001, W002…). Befintliga ID:n, namn och kabelvägar bevaras.
- 41 av 42 modelltester godkända i senaste körningen för denna version. Ett äldre test för punktnumrering behöver anpassas; webbläsartesterna kördes inte i den körningen.

English: independent node, edge and automatic wire-mark sequences. Existing identities and cable routes are retained. Validation for this release is not yet complete (41/42 model tests passed).

## 0.5.9 — 2026-12-09

- Rättad behörighetsregel för att skapa molnprojekt samt tydligare felmeddelanden på svenska och engelska. Databasens test av att skapa och återöppna projekt som inloggad medlem godkändes.

English: corrected project-creation permissions and clearer bilingual errors. Authenticated database creation and reopening regression passed.

## 0.5.8 — 2026-12-09

- Punktnamn är unika inom varje stam. Samma namn med olika stora bokstäver, extra blanksteg eller likvärdig Unicode-stavning blockeras direkt i namnrutan.
- Äldre projekt med dubbla namn öppnas med numrerade tillägg, exempelvis Pump (2), utan ändrade punkt-ID:n, kabelkopplingar eller mått.
- Sparad ångra/gör om-historik migreras. Giltig historik följer med vid export och återimport av projektfiler även när visningsinställningar läggs till.
- 38 modelltester och 131 webbläsartester godkända lokalt. Svenska och engelska samt mobil och dator testade.
- Inga databasändringar eller fler backendanrop.

English: unique point names with inline duplicate validation, safe normalization of legacy names and preserved cable identities/physical dimensions. Saved history survives name migration and exported display settings. Named revision originals are preserved.


## 0.5.7 — 2026-12-09

- Sena svar från molnsparning kan inte längre radera en nyare återställningskopia vid utloggning eller arbete i flera flikar.
- Vid versionskonflikt finns Arkiv → Spara som nytt molnprojekt. Den befintliga molnversionen och ditt arbetes historik bevaras.
- Avbruten eller misslyckad kopiering behåller återställningskopian så att du kan försöka igen.
- 32 modelltester och 127 webbläsartester godkända lokalt, inklusive omladdning före autosparning och förlorade sparbekräftelser.
- Inga databas- eller RLS-ändringar och inga extra anrop vid vanlig autosparning.

English: cloud-save acknowledgements only clear their own recovery draft. Queued edits preserve newer cross-tab drafts, while conflicts can be recovered into a separate cloud project without overwriting existing server work. Recovery creation is explicit and retryable.


## 0.5.6 — 2026-12-09

- Fixat samtidig avbockning i tillverkningsläget: varje kabel förblir låst tills dess egen sparning är klar.
- Misslyckade ändringar återställer endast berörd kabel och visar ett tydligt felmeddelande.
- Färre upprepade beräkningar av samma fysiska kabelväg i material- och tillverkningsläget.
- Stresstester med 1 000 kablar samt webbläsarflöden med 500 kablar, sparad historik och omladdning.
- 32 modelltester och 117 webbläsartester godkända lokalt. Inga databasändringar eller fler backendanrop.

English: independently locked production writes prevent out-of-order status changes, failed requests roll back per cable, and route results are reused within read-only calculation snapshots. Physical dimensions and history remain intact under larger project regression tests.


## 0.5.5 — 2026-12-09

- Kortinställningar följer samma dialogupplägg, med tydligare pilar och sparknappar som är lätta att nå.
- Tangentbordsfokus följer fältet vid omordning. Stäng och Avbryt lämnar projektet orört.
- Delning visar laddning, sparresultat och fel direkt i rutan; mottagaruppgifterna behålls vid fel.
- Dubbla behörighetsändringar blockeras under pågående begäran. Avvisade rolländringar återgår till tidigare roll.
- 30 modelltester och 107 webbläsartester godkända lokalt. Inga databas- eller RLS-ändringar.

English: consistent card appearance and sharing dialogs, accessible ordering controls, fixed feedback, retryable read errors and safe handling of rejected or duplicate sharing requests. Normal-path backend request counts are unchanged.


## 0.5.4 — 2026-12-09

- Enhetliga dialoger för projektegenskaper, material och PDF med fast rubrik och åtgärdsfält.
- Export- och sparknappar hålls synliga även när innehållet är långt eller skärmen låg.
- Tydliga pappersinställningar, bättre tangentbordsstöd och felmeddelande direkt vid tomt projektnamn.
- Materialinställningar behåller valt segment och position efter sparning. Skrivskyddade roller får endast läsa/exportera.
- 30 modelltester och 91 webbläsartester godkända lokalt. Mobilnavigeringen är oförändrad.

English: consistent project/material/PDF dialogs with scrollable content and fully visible action bars, labelled print settings, keyboard submission and inline name validation. Material edits preserve selection and focus. No database changes or additional backend requests.


## 0.5.3 — 2026-12-09

- Kompakt historik med tydliga tidpunkter, markerat aktuellt läge och lättåtkomlig stängknapp.
- Namngivna revisioner och ändringshistorik visas separat. Återställning bevarar senare arbete.
- Synliga rubriker för sökning, filtrering, sortering och gruppering i tillverkningsläget.
- 30 modelltester och 83 webbläsartester godkända lokalt, inklusive långa listor på svenska och engelska i tre skärmbredder.

English: compact, scrollable history with a fixed header and clearer current-state metadata; visibly labelled responsive production controls. No database changes or additional backend requests. Existing mobile navigation is preserved.


## 0.5.2 — 2026-12-09

- Namnbyte från projektöversikten bevarar ångrahistoriken, även efter omladdning, lokalt och i molnet.
- Kopior behåller användbar historik med egen projektidentitet.
- Tydligare vägledning vid sparningskonflikt eller återkallad skrivrättighet. Återställningskopian behålls.
- 30 modelltester och 77 webbläsartester godkända lokalt.

English: project-menu renames and copies retain history correctly; clearer recovery instructions for changed cloud versions or revoked write access. No additional backend requests or layout changes.


## 0.5.1 — 2026-12-09

- Korrekt numerisk sortering av decimalvärden i tillverkningslistan.
- Tåligare historik och lagringsgränser som räknar UTF-8-byte.
- Ägarens verkliga delningsflöde verifierat i databasen.
- 29 modelltester och 76 webbläsartester godkända lokalt.

English: correct decimal sorting, resilient history metadata and UTF-8 storage limits. The real owner sharing lifecycle is verified. Existing layout and mobile navigation remain unchanged.


## 0.5.0 — 2026-12-08

Sparad ångrahistorik och namngivna revisioner, materialberäkning från verkliga mått, separat digital kaplista, säker projektdelning och enhetliga projektkort. Mobilens safe area och 56 px navigation bevaras.

English: persistent undo/redo and named checkpoints, physical material calculations, revision-specific production checklists, secure project roles and consistent project cards. See the updated manuals for details.


## 0.2.15 — 2026-12-08

- Privata onlineprojekt med konto via inbjudan, autosparning och skydd mot att en äldre version skriver över en nyare.
- Onlineprojekt har förhandsvisning, projektinfo och export till `.hlab`. Lokalt arbete utan konto finns kvar.
- Mobil arbetsyta med bottenmeny och paneler som öppnas nedifrån. Språkval under Inställningar på både mobil och dator.

English: private invite-only online projects with autosave and revision checks, project previews and export, mobile bottom navigation, and shared language settings.

## 0.2.14 — 2026-12-08

- Ny projektöversikt med lokala projekt, filimport och demostam.

English: a new project overview for local projects, file imports, and the demo.

## 0.2.12 — 2026-12-07

- Måtttext följer segmentets riktning i ritvyn och PDF:en. Måttvärdena ändras inte.

English: dimension labels follow segment angles in the drawing and PDF without changing values.

## 0.2.11 — 2026-12-07

- Städa ritningen ger ett automatiskt layoutförslag med förhandsvisning och ångra. Kabelvägar och fysiska mått bevaras.

English: preview and apply an undoable automatic layout without changing wire routes or physical dimensions.

## 0.2.10 — 2026-12-07

- Zooma och panorera med två fingrar på pekskärm.

English: two-finger pinch and pan on touchscreens.

## 0.2.8 — 2026-12-07

- Redigerbar demostam med 50 kablar, med stöd för kaplista och PDF.

English: an editable 50-wire demo, including cut-list and PDF export.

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
