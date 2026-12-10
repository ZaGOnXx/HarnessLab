<!-- Publik projektpresentation. Den fullständiga guiden finns i docs/. -->

![HarnessLab, med en måttsatt kabelstam som grafiskt motiv](assets/harnesslab.svg)

# Från kabelstam till tillverkningsunderlag

Rita en kabelstam, lägg in verkliga mått och få en kaplista ur samma projekt. Du kan flytta runt ritningen för att göra den mer läsbar utan att ändra en enda kaplängd.

**[Öppna HarnessLab ↗](https://harnesslab.zagonxx.workers.dev/)** · [Läs handboken](docs/manual.md) · [English](README.en.md)

![HarnessLab med 50-kabeldemon öppen: rityta med måttsatta förgreningar, kabelkort och kabelpanelen till höger](assets/editor-demo.webp)

*Demostammen med 50 kablar finns i appen. Du kan öppna den utan konto och redigera en egen kopia.*

## Vad du kan göra

**Rita och måttsätt.** Lägg ut punkter, segment och utstick. Ange de verkliga längderna i millimeter, oberoende av hur ritningen ligger på skärmen.

**Följ varje kabel.** Markera en kabel för att se hela vägen. Markera ett segment för att se vad som passerar. Välj vilka uppgifter som syns på informationskorten.

**Lämna över ett byggunderlag.** Exportera en måttsatt PDF-ritning med kaplistan på egna blad, CSV för kalkylblad eller hela det redigerbara projektet som `.hlab`.

## Prova på en minut

1. **[Öppna appen](https://harnesslab.zagonxx.workers.dev/)** och välj **Öppna demostam (50 kablar)**.
2. Välj en kabel i listan för att se dess väg genom stammen.
3. Öppna **PDF / utskrift** för att se ritningen och kaplistan var för sig.

Du kan arbeta **lokalt utan konto**. Med en inbjudan kan du också spara **privata onlineprojekt** och fortsätta på en annan enhet.

## Dokumentation

- **[Användarhandbok](docs/manual.md):** ritning, måttsättning, kablar, sparning, export och felsökning.
- **[Versionshistorik](CHANGELOG.md):** vad som har ändrats i appen.
- **[Rapportera ett problem](https://github.com/ZaGOnXx/HarnessLab/issues):** använd gärna demostammen när du beskriver felet.

*Det här publika repot innehåller produktinformation och dokumentation, inte appens källkod.*

## Nytt i 0.5.0

- **Redigera → Historik och revisioner:** sparad ångra/gör om med tider och ändringstyper. Återställning läggs efter det senaste arbetet, inklusive gör om-steg, och kan själv ångras. Upp till 100 ändringar inom historikbudgeten. Namngivna revisionspunkter sparas separat, upp till 25 inom projektets utrymme, och tas inte bort när vanlig historik åldras.
- **Arkiv → Materialöversikt:** verkliga segmentmått ligger till grund för kabellängd, stamlängd, kabelåtgång per färg/area och antal kablar per segment. Kapmån och inköpsspill är separata. Välj skyddsslang/skyddsrör per segment. Exportera separat CSV/PDF eller inkludera material i PDF-inställningarna.
- **Arkiv → Tillverkning:** digital kaplista med sökning, filtrering, sortering, gruppering, progress och avbockning. Välj en kabel för att visa vägen. Status hålls separat från konstruktionen och gäller den aktuella tillverkningsrevisionen; ändrade kabelmått ger en ny lista.
- **Arkiv → Dela projekt**, eller trepunktsmenyn: ägaren ger registrerade konton behörighet som redigerare, tillverkare eller läsare och kan ändra/återkalla åtkomst. Databasen kontrollerar behörigheterna. Samtidiga konstruktionsändringar ger en konflikt, utan tyst överskrivning; återställningskopian finns kvar på enheten.
- Enhetliga projektkort med status och sortering efter datum, namn eller status. Inloggat arbete använder molnprojekt och återöppnar senaste projektet. Lokala projekt hör till gästläget. Mobilens 56 px navigering och iOS safe area bevaras.


## Punkt- och kabelnummer (från 0.5.10)

N står för Node (punkt), E för Edge (segment) och W för Wire (kabel). Nya punkter, segment och automatiska kabelmärkningar har separata nummerserier. Befintliga namn och ID:n ändras inte. Ett redan upptaget punktnamn hoppas över. Kabelns interna UUID är oberoende av dess synliga märkning.


## Nytt i 0.5.43

- Säkrare lokal återställning: skadade projektposter isoleras, giltiga stammar behålls och säkerhetskopior kan laddas ned eller återställas som separata kopior.
- Ogiltiga historiska tillstånd kan inte ersätta konstruktionen via Ångra/Gör om.
- Misslyckad molnsparning behålls och försöker igen med begränsad väntetid. Utloggning och projektbyte fortsätter inte tyst efter ett misslyckat sista sparförsök.
- Förbättrade pektryck efter panorering, två rader för långa projektnamn och en kompakt menyrad på surfplatta. Mobilens 56 px navigering och iOS safe area behålls.
- 49 modelltester, 174 webbläsarflöden och produktionsbygget godkända lokalt. Faktisk iPhone/PWA behöver fortsatt kontrolleras på enheten.

PDF-exporten är en vektorfil som skapas lokalt. Förhandsvisningen visar samma fil med begränsad minnesåtgång; visningsbufferten ändrar inte PDF-filens kvalitet.
