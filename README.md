# Kjøkken

Ukemeny med ukeplanlegger, handleliste, rettebank med oppskrifter, mengdekalkulator, bokmerker og en oversikt over hva som tåles og ikke tåles. Laget for et nettbrett på kjøkkenveggen.

Appen har ingen innlogging og ingen server. Alt som legges inn, lagres bare i nettleseren på enheten som brukes. Filene i dette repoet inneholder ingen personlige data.

## Legge appen på GitHub Pages

1. Lag et offentlig repo, for eksempel `kjokken`.
2. Last opp alle filene i denne mappen til roten av repoet.
3. Gå til Settings, Pages. Velg «Deploy from a branch», grenen `main` og mappen `/ (root)`. Lagre.
4. Etter noen minutter ligger appen på `https://BRUKERNAVN.github.io/kjokken/`.

## Installere på nettbrettet

1. Åpne adressen i Chrome på brettet.
2. Trykk på menyen med tre prikker og velg «Legg til på startskjermen» eller «Installer app».
3. Åpne appen fra startskjermen. Den virker også uten nett etter første åpning.

## Rettebank

Under Oppskrifter ligger alle retter. En rett trenger bare et navn. Oppskrift, lenke og ingredienser er valgfritt.

- Hver rett har en kategori: Middag, Frokost og lunsj, Brød, Bakst, Dessert, Snacks eller Annet.
- Middager har i tillegg en type (kjøtt, kylling, fisk, grøt, vegetar eller annet), en valgfri råvare og et merke for raske retter.
- «Oppskriften gir» er et antall og en enhet, for eksempel 4 porsjoner eller 1 brød. Porsjoner regnes om til husstanden. Andre enheter ganges opp med knappene ×2 og ×3 eller med pluss og minus, og hele ganger gir nøyaktige mengder.
- En middag kan ha en fast variant, en annen rett som alltid følger med som rett nummer to.
- «Legg inn flere» er for å skrive inn mange retter raskt.

## Ukeplan

Under Oppsett velges hvor mange dager i uka som skal være kjøtt, kylling og fisk, og hvor mange uker som skal planlegges. Dagregler knytter retter til en ukedag, med hvor mange av åtte uker retten skal stå der.

- «Lag ukeplan» fyller ledige dager fra i dag og framover. Dager som er fylt, røres ikke.
- «Stokk om uka» bytter forslagene i uka som vises, etter en bekreftelse der ukas fordeling kan justeres. Retter dere har valgt selv, og dager som er passert, røres ikke.
- Trykk på en dag for å bytte rett. Dager med dagregler viser de andre rettene for dagen som forslag.
- En dag kan ha inntil tre retter, hver med sitt antall porsjoner.
- Planen unngår samme rett og samme råvare to ganger i en uke, og lar retter gå på omgang.

## Historikk

«Historikk» i ukemenyen viser dato og middagsrett bakover i tid. Listen kan lastes ned som en fil som åpnes i Excel, eller deles som tekst.

## Rettefil

En rettefil er en JSON-fil som legger til retter, dagregler og faste varer uten å slette noe. Den hentes inn under Oppsett, Rettebank. Retter som finnes fra før, hoppes over.

```json
{
  "app": "kjokken",
  "type": "retter",
  "dishes": [{"title": "Eksempelrett", "cat": "Middag", "type": "Fisk", "raw": "torsk", "quick": true}],
  "rules": [{"day": 4, "title": "Eksempelrett", "w": 2, "only": true}],
  "staples": ["Eksempelvare"]
}
```

`day` er ukedagen, der 0 er mandag og 6 er søndag. `w` er antall uker av åtte. Rettefiler og sikkerhetskopier inneholder husstandens eget innhold og skal ikke lastes opp til dette repoet.

## Mengder og husstand

Mengdene regnes ut fra husstanden under Oppsett: antall voksne og fødselsår for barn. Aldersfaktorene bygger på Helsedirektoratets referanseverdier for energibehov, og alle tall kan endres i appen.

## Hold skjermen på

Knappen «Skjerm på» holder skjermen tent i 1, 3 eller 5 timer. Den virker bare mens appen vises på skjermen, og krever en nettleser som støtter skjermlås, for eksempel Chrome på Android.

## Utseende

Under Oppsett velges lyst eller mørkt utseende, eller automatisk etter innstillingen på enheten.

## Sikkerhetskopi

Under Oppsett kan innholdet lastes ned som en fil og hentes inn igjen, også på en annen enhet. Slettes nettleserdataene på brettet, forsvinner innholdet. Appen minner om sikkerhetskopi når det er gått mer enn 30 dager siden sist.

## Oppdatere appen

Last opp nye versjoner av filene til repoet. Brettet henter den nye versjonen neste gang appen åpnes med nett. Innholdet på brettet berøres ikke.

## Filer

- `index.html` – hele appen
- `manifest.webmanifest`, `sw.js` – gjør at appen kan installeres og åpnes uten nett
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` – appikon

Skriftene Barlow og Barlow Condensed er lisensiert under SIL Open Font License 1.1.
