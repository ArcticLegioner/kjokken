# Kjøkken

Ukemeny, handleliste, oppskrifter, mengdekalkulator, bokmerker og en oversikt over hva som tåles og ikke tåles. Laget for et nettbrett på kjøkkenveggen.

Mengdene regnes ut fra husstanden under Oppsett: antall voksne og fødselsår for barn. Aldersfaktorene bygger på Helsedirektoratets referanseverdier for energibehov, og alle tall kan endres i appen.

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

## Sikkerhetskopi

Under Oppsett kan innholdet lastes ned som en fil og hentes inn igjen, også på en annen enhet. Ta sikkerhetskopi jevnlig: slettes nettleserdataene på brettet, forsvinner innholdet.

## Oppdatere appen

Last opp nye versjoner av filene til repoet. Brettet henter den nye versjonen neste gang appen åpnes med nett. Innholdet på brettet berøres ikke.

## Filer

- `index.html` – hele appen
- `manifest.webmanifest`, `sw.js` – gjør at appen kan installeres og åpnes uten nett
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` – appikon

Skriftene Barlow og Barlow Condensed er lisensiert under SIL Open Font License 1.1.
