# Kjøkken

Ukemeny med ukeplanlegger, handleliste, rettebank, bokmerker med oppskrifter som lenke, bilde eller PDF, mengdekalkulator og en oversikt over hva som tåles og ikke tåles. Laget for et nettbrett på kjøkkenveggen.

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

Under Oppskrifter ligger alle retter. En rett trenger bare et navn. Ingredienser og fremgangsmåte er valgfritt, og retten kan peke på et bokmerke der oppskriften ligger.

- Hver rett har en kategori: Middag, Frokost og lunsj, Brød, Bakst, Dessert, Snacks eller Annet.
- Middager har i tillegg en type (kjøtt, kylling, fisk, grøt, vegetar eller annet), en valgfri råvare og et merke for raske retter. Typen er det ukeplanen teller med.
- Stikkord beskriver formen på retten, for eksempel gryte, suppe eller ovnsrett. Søket finner dem, og ukeplanen unngår samme stikkord to ganger i en uke.
- «Oppskriften gir» er et antall og en enhet, for eksempel 4 porsjoner eller 1 brød. Porsjoner regnes om til husstanden. Andre enheter ganges opp med knappene ×2 og ×3 eller med pluss og minus, og hele ganger gir nøyaktige mengder.
- En middag kan ha en fast variant, en annen rett som alltid følger med som rett nummer to.
- En middag kan ha en sesong, fra en måned til en annen. Utenfor sesongen trekkes den ikke av ukeplanen, men den kan fortsatt velges for hånd.
- En middag kan merkes som favoritt eller «ikke igjen», på retten eller med tommel opp og ned på dager som er passert i ukemenyen. Favoritter kommer litt oftere. Retter merket «ikke igjen» trekkes ikke av ukeplanen.
- En middag kan merkes «må tines». Da minner appen om å ta den opp av fryseren fra klokka 12 dagen før, og fram til klokka 17 samme dag. «Gjort» fjerner påminnelsen.
- «Legg inn flere» er for å skrive inn mange retter raskt.

Rettelisten vises i kolonner. Under «Alle» er rettene samlet etter kategori, og under «Middag» etter type.

### Varer og ingredienser

- Ingredienser føres som rader: antall, enhet og vare. Varen foreslås fra varelisten, og enheten følger varen, så samme vare føres likt i alle oppskrifter og slås riktig sammen i handlelisten. «Skriv eller lim inn som tekst» gir ett tekstfelt i stedet, og linjene deles i rader når du bytter tilbake.
- «Varer» under Oppskrifter viser varelisten. Hver vare har navn, fast enhet, kategori i butikken og merket «har vi som regel». Nye varenavn i en oppskrift kommer inn i listen av seg selv. «Hent inn vanlige dagligvarer» legger til en startliste.
- Varer merket «har vi som regel» legges ikke i handlelisten fra oppskrifter. Det samme gjelder varer som står i Lager med mer enn grensen for lite igjen. Meldingen sier hva som ble hoppet over. Går dere tom, legger dere varen i handlelisten selv.
- Tilberedning etter komma, som «løk, finhakket», følger ikke med til handlelisten.
- Desiliter og gram legges ikke sammen. Appen sier fra i oppskriften når en vare ellers er ført i en annen type mål.
- Vann regnes som «har vi som regel» når det kommer inn fra en oppskrift.
- En vare står i varelisten én gang. Enheten der er bare forslaget, og hver rad i en oppskrift kan ha sin egen enhet.
- Kopper regnes om til desiliter på vei til handlelisten, med 2,5 dl per kopp, så de legges sammen med resten. Oppskriften viser det kilden sier. «Cups» leses som kopper.
- I handlelisten åpner blyanten på en vare knappen «Har vi som regel». Den merker varen i varelisten og tar den ut av listen, også der den står under flere retter.

### Bytteliste

«Bytteliste» under Oppskrifter, Varer holder faste bytter for husstanden: en vare i en oppskrift byttes med en annen. Byttet legges i handlelisten i stedet for varen, med samme mengde, og oppskriften viser «Bytt til …» på linjen. Navnet må være likt varen i oppskriften. Merkingen mot listen over det som ikke tåles, sjekker byttet og ikke den opprinnelige varen. En liste fra fil under Tåler kan ta med bytter i feltet `swaps`, med `from` og `to`.

### Rester

En middag kan merkes «Gir rester». Ukeplanen setter da «Rester av …» dagen etter, når den dagen er ledig og ikke har egne dagregler. Etter et eget valg tilbyr appen det samme med ett trykk. Dagen med retten lages med dobbel porsjon, også i handlelisten, så lenge «Rester» står dagen etter. Byttes retten, fjernes «Rester». I en rettefil settes det med `"left": true`.

### Kokemodus

«Lag nå» i en oppskrift viser den over hele skjermen: ingrediensene til venstre, regnet om og med bytter, og ett trinn om gangen til høyre. Tider i teksten, som «15–20 minutter» eller «1,5 time», blir tidtakerknapper. For et spenn brukes den korteste tiden, og «+5 min» forlenger. En ferdig tidtaker piper ti ganger og blir stående til den kvitteres. Tidtakerne følger med ut av kokemodus og vises nederst på siden, men de huskes ikke hvis appen lastes på nytt. Skjermen holdes på så lenge kokemodus er åpen eller en tidtaker går.

### Mengde til bords

For retter det går mer av enn vanlig, velges «Litt ekstra» (25 % mer) eller «Mye ekstra» (50 % mer) under «Mengde til bords» på retten. Porsjonene rundes opp til nærmeste halve. Valget gjelder både når oppskriften åpnes og når ukas ingredienser legges i handlelisten, og virker på oppskrifter som er oppgitt i porsjoner. Mangler det jevnt over av én råvare, økes standardmålet for råvaren under Oppsett i stedet.

## Bokmerker

Hvert bokmerke er et kort med navn, stikkord og en kilde: en lenke til en nettside, ett eller flere bilder, en PDF eller bare tekst. Bilder kan tas rett med kameraet, for eksempel av en bokside. Søket ser i navn og stikkord.

- Lenker åpnes i en ny fane, bilder vises i appen, og PDF-er åpnes i enhetens PDF-visning.
- Alle bokmerker kan få et forsidebilde som vises på kortet i oversikten, også lenker og PDF-er.
- Ingredienser og fremgangsmåte kan skrives inn på bokmerket. Da vises teksten ved siden av bildet, så oppskriften kan leses uten å zoome.
- Word-filer kan ikke vises. Lagre dokumentet som PDF, eller ta et bilde av siden.
- En rett kan peke på et bokmerke. Da åpner «Se oppskriften» i ukemenyen bokmerket.
- Ingredienser som er skrevet inn, på retten eller på bokmerket den peker på, fyller handlelisten og regnes om til husstanden. Rettens egne ingredienser går foran.
- Bilder og PDF-er lagres på enheten og tas med i sikkerhetskopien.

## Ukeplan

Under Oppsett velges hvor mange dager i uka som skal være kjøtt, kylling og fisk, og hvor mange uker langtidsplanen skal rekke. Dagregler knytter retter til en ukedag, med hvor mange av åtte uker retten skal stå der.

- Langtidsplanen ruller: nye uker fylles av seg selv når appen åpnes. Det kan slås av under Oppsett.
- «Planlegg uka» øverst i ukemenyen gjelder uka som vises. Der kan ukas fordeling justeres, ledige dager fylles og forslagene stokkes om. En uke som er planlagt slik, lar langtidsplanen være.
- «Lag plan for 2 uker» fyller ledige dager fra uka som vises og framover.
- «Tøm uka» fjerner rettene fra i dag og ut uka, etter to bekreftelser. Dager som er passert, står igjen som historikk, og uka blir stående tom til den planlegges på nytt.
- Retter dere har valgt selv, og dager som er passert, røres aldri av planleggeren.
- Trykk på en dag for å bytte rett. Dager med dagregler viser de andre rettene for dagen som forslag.
- «Voksne til bords denne dagen» står øverst når en dag åpnes, også før middagen er valgt. Sett færre når noen er borte og flere når dere får gjester. Oppskriften og handlelisten regnes om for den dagen. Med ingen til bords planlegger ukeplanen ingen middag den dagen.
- Søket på en dag ser i retter og bokmerker, på navn, stikkord og råvare. Et bokmerke som velges, lagres som en rett i rettebanken og peker på bokmerket. Uten type teller den ikke som kjøtt, kylling eller fisk, og trekkes ikke av ukeplanen. Sett type på retten under Oppskrifter hvis den skal med.
- Teksten på dagens rett kan endres for den ene dagen, for eksempel fra Pai til Skinkepai.
- En dag kan ha inntil tre retter, hver med sitt antall porsjoner.
- Planen unngår samme rett og samme råvare to ganger i en uke, og lar retter gå på omgang.

## Inspirasjon

Inspirasjon viser fire retter om gangen fra det som ligger inne: rettene i rettebanken, og bokmerker som ingen rett peker på. Den første får stor plass. Retter med bilde viser bildet, og retter uten bilde vises som skilt med navnet.

En rett kan ha sitt eget bilde, eller bruke bildet på bokmerket den peker på. Rettens eget bilde går foran. «Legg til bilde» på et skilt lar deg ta et bilde eller velge ett. Har retten et bokmerke, legges bildet der, så det også vises under Bokmerker. Ellers legges det på retten. Bildet kan byttes eller fjernes under «Endre» på retten eller bokmerket, og følger med i sikkerhetskopien.

- Kategoriene øverst følger innholdet. «Uten kategori» er bokmerker som ikke har fått en rett ennå.
- «Vis andre» blar videre. Alle retter vises før noen kommer igjen.
- Utvalget trekkes tilfeldig, med større vekt på retter som ikke har stått på menyen på lenge, favoritter, retter med bilde og oppskrifter som er lagt inn de siste 30 dagene. De siste får merket «Ny». Retter som alt står på menyen framover, kommer sjeldnere.
- Retter merket «ikke igjen» og retter utenfor sesong vises ikke.
- Et trykk på bildet åpner oppskriften. «Legg i ukemenyen» legger retten på en dag. Et bokmerke uten rett får da en rett i rettebanken.
- Utvalget står til noen trykker «Vis andre», dagen skifter eller innholdet endres.
- «Kan lages nå» viser retter der høyst to varer mangler, ut fra Lager og varene som er merket «har vi som regel». Kortet sier hva som mangler, og retter der dere har alt, kommer først. Retter uten ingredienser er ikke med.

## Aktiviteter

Dialogen for en dag i ukemenyen har to faner, Middag og Aktiviteter. Under Aktiviteter føres hva, hvem og eventuelt klokkeslett. Et trykk på linjen med aktiviteter i ukemenyen åpner dagen rett på aktivitetene. En aktivitet gjelder den dagen, eller hver uke på samme ukedag. Dagen i ukemenyen viser aktivitetene på én linje, og hvilevisningen viser dagens og morgendagens under middagen. Navn som er brukt før, foreslås. Enkeltdager eldre enn to måneder ryddes bort. Aktivitetene lagres bare på enheten og følger med i sikkerhetskopien.

## Handleliste

Raden «Retter i listen» viser rettene som har varer i handlelisten. Et trykk på en rett tar ut alle varene dens, også de avkryssede, og «Angre» i meldingen legger dem tilbake. Listen kan vises «Etter butikk» eller «Etter rett». Etter rett står alt som hører til en rett samlet under rettens navn, med en linje om hva dere som regel har. Det passer for å se over listen hjemme. Etter butikk er slik: varene sorteres i kategorier, og på brede skjermer ligger kategoriene side om side i kolonner. Kategorien gjettes ut fra navnet og kan endres med blyanten. Appen husker valget til neste gang.

- Like varer vises som én rad med summen, for eksempel 2 løk og 1 løk som 3 løk. Gram og kilo, og desiliter og liter, regnes sammen. Blyanten på en slik rad viser varene den består av.
- «QR-kode til telefonen» viser en kode som telefonens kamera kan lese. Listen åpnes da i appen på telefonen, klar til å krysse av. Listen ligger i selve koden, etter `#` i adressen, og sendes ikke til noen server. Telefonen får en kopi: det som krysses av der, krysses ikke av på brettet.
- «Send som tekst» deler listen som vanlig tekst, for eksempel i en melding.
- Legges samme vare til for hånd en gang til, eller trykkes samme faste vare to ganger, økes antallet: Rømme blir 2 rømme. Varer som kom fra en rett, røres ikke.
- «Tøm listen» tømmer med ett trykk når alt er krysset av. Står noe igjen uten kryss, spør appen om noe ikke ble handlet. Kryss av det som skal stå igjen til neste handel. For varer som telles i stykk eller pakker, velges hvor mange som mangler: av 2 rømme kan 1 bli stående. «Fjern avkryssede» fjerner bare det som er krysset av.

## Lager

Oversikt over det som står på lager, for eksempel i kjeller, fryser eller bod.

- Hver vare har et antall på lager, et antall for fullt lager, og kan ha et sted. Varer med samme sted vises samlet.
- Oversikten viser varene tett i kolonner, med antall på lager og fullt lager. Et trykk på en vare åpner den: pluss og minus justerer antallet, «Ta ut 2» til «Ta ut 6» tar flere på én gang.
- «Fyll opp» setter varen tilbake til fullt lager. «Endre varen» endrer navn, fullt lager, grense og sted.
- «Lite igjen ved» er grensen for når varen merkes. Da kan den legges i handlelisten, med antallet som mangler opp til fullt lager. «Legg det som er lite i handlelisten» tar alle på én gang.
- «Varetelling» går gjennom alle varene, så antallene kan rettes etter det som faktisk står der. Datoen for siste varetelling står øverst i Lager.
- Lageret ligger på enheten det føres på, som resten av innholdet. Telefonen og brettet har hvert sitt.

## Historikk

«Historikk» i ukemenyen viser dato og middagsrett bakover i tid. Listen kan lastes ned som en fil som åpnes i Excel, eller deles som tekst.

## Rettefil

En rettefil er en JSON-fil som legger til retter, oppskrifter, dagregler og faste varer uten å slette noe. Den hentes inn under Oppsett, Rettebank, med «Hent inn retter fra fil».

- En rett som ikke finnes fra før, legges til.
- En rett som ligger inne uten oppskrift, får oppskriften fra filen. Type, råvare og andre valg på retten endres ikke.
- En rett som alt har oppskrift eller bokmerke, hoppes over. Navnet avgjør, uten hensyn til store og små bokstaver.

Følger det med ingredienser, fremgangsmåte, lenke eller bilde, legges det på et bokmerke som retten peker på. Da ligger innholdet ett sted: kortet under Bokmerker viser det, og retten under Oppskrifter bruker det til handleliste og omregning. Finnes lenken alt som bokmerke, brukes det bokmerket.

```json
{
  "app": "kjokken",
  "type": "retter",
  "dishes": [
    {"title": "Eksempelrett", "cat": "Middag", "type": "Fisk", "raw": "torsk", "quick": true},
    {"title": "Eksempelgryte", "cat": "Middag", "type": "Kjøtt", "raw": "pølser", "tags": "gryte",
     "yieldN": 4, "yieldU": "porsjoner",
     "ingredients": "400 g pølser\n1 løk, finhakket\n3 dl ris\n2 ts paprikapulver",
     "steps": "Stek pølser og løk.\nKok risen.",
     "notes": "Valgfri merknad.",
     "url": "https://eksempel.no/oppskrift",
     "thaw": false, "seaFrom": 0, "seaTo": 0,
     "image": "data:image/jpeg;base64,..."}
  ],
  "rules": [{"day": 4, "title": "Eksempelrett", "w": 2, "only": true}],
  "staples": ["Eksempelvare"]
}
```

| Felt | Innhold |
| --- | --- |
| `title` | Navnet på retten. Påkrevd. |
| `cat` | Middag, Frokost og lunsj, Brød, Bakst, Dessert, Snacks eller Annet. Uten verdi: Middag. |
| `type`, `raw`, `quick` | Gjelder middager: typen ukeplanen teller (Kjøtt, Kylling, Fisk, Grøt, Vegetar eller Annet), råvaren som fri tekst, og merket «rask». |
| `yieldN`, `yieldU` | Hva oppskriften gir, for eksempel 4 og «porsjoner». |
| `ingredients` | Én ingrediens per linje: antall, enhet og vare. Tilberedning kan stå etter komma. |
| `steps`, `notes` | Fremgangsmåte og merknad. Linjeskift skiller trinnene. |
| `url` | Lenke til oppskriften på nett. |
| `thaw` | `true` når retten må tines dagen før. |
| `more` | 25 eller 50 for retter det går mer av. 0 er vanlig mengde. |
| `seaFrom`, `seaTo` | Sesong som månedsnummer 1 til 12. 0 betyr hele året. |
| `image` | Bilde til bokmerket som data-URL (JPEG, PNG eller WebP). Krympes og lagres på enheten. |

`day` er ukedagen, der 0 er mandag og 6 er søndag. `w` er antall uker av åtte. Rettefiler og sikkerhetskopier inneholder husstandens eget innhold og skal ikke lastes opp til dette repoet.

## Tåler og tåler ikke

### Liste fra fil

«Hent inn fra fil» under Tåler legger til varer fra en JSON-fil. Varer som finnes fra før, hoppes over, og en vare som alt står på den motsatte listen, flyttes ikke. Ingenting slettes. Se over listen etter innhenting, og sammenlign med originalen.

```json
{
  "app": "kjokken",
  "type": "taaler",
  "no": [{"name": "Eksempelvare", "group": "Annet", "note": "Valgfri merknad"}],
  "yes": [{"name": "Eksempelvare to", "group": "Grønnsaker"}]
}
```

`group` er en av varegruppene i appen. Uten gyldig verdi blir den «Annet». Slike filer inneholder personlige opplysninger og skal ikke lastes opp til dette repoet.

Varene sorteres på varegruppe og ligger i kolonner. En vare kan ha bilder, for eksempel av pakken i butikken. Knappen øverst til høyre åpner listen over det som ikke tåles, og teksten på knappen velges under Oppsett. En komplett liste kan i tillegg legges inn som PDF-vedlegg og åpnes fra samme panel.

Ingredienser i oppskrifter og bokmerker som står på listen over det som ikke tåles, får et lite merke med navnet fra listen. Det kommer ingen varsler. Merkingen sammenligner bare ord: den kan både overse noe og merke noe som ligner, så den erstatter ikke å lese ingredienslisten. Står noe mer presist på listen over det som tåles, faller akkurat det treffet bort, for eksempel søtpotet mot potet. Andre treff på samme linje blir stående. Merkingen kan slås av under Oppsett.

## Mengder og husstand

Mengdene regnes ut fra husstanden under Oppsett: antall voksne og fødselsår for barn. Aldersfaktorene bygger på Helsedirektoratets referanseverdier for energibehov, og alle tall kan endres i appen.

## Hold skjermen på

Knappen «Skjerm på» holder skjermen tent i 1, 3, 5, 12 eller 24 timer, eller et eget antall timer under «Velg selv» (1 til 48). Den virker bare mens appen vises på skjermen, og krever en nettleser som støtter skjermlås, for eksempel Chrome på Android.

### Skjermplan

«Skjermplan» under Oppsett holder skjermen på i faste perioder, og lar den slukke av seg selv ellers. Hver periode har fra og til og gjelder alle dager, mandag til fredag, eller lørdag og søndag. En periode kan gå over midnatt. Det er plass til åtte perioder, og planen slås av og på med én bryter. Knappen «Skjerm på» viser «Til 08.00» mens en periode gjelder, og manuell tid kan legges oppå.

Appen kan ikke tenne en skjerm som er av. Brettet vekkes med av/på-knappen. Mange brett tenner også skjermen når laderen får strøm, så en tidsbryter på laderen kan gjøre vekkingen. Da må brettet stå uten skjermlås (skjermlås «Ingen», ikke «Sveip»), slik at appen vises med en gang. Sett skjermsparingen på brettet kort, for eksempel ett minutt, så slukker skjermen raskt når en periode er over.

Skjermplanen hører til enheten. Den følger ikke med når en sikkerhetskopi hentes inn på en annen enhet.

## Utseende og hvilevisning

På brett og større skjermer står menyen til venstre fast. Bare innholdet til høyre ruller.

Under Oppsett velges lyst eller mørkt utseende, eller automatisk etter innstillingen på enheten. Fargen velges samme sted: blå, grønn, plomme eller honning. Hver farge har en lys og en mørk utgave.

Knappen «Fullskjerm» øverst til høyre, og bryteren med samme navn under Oppsett, skjuler statuslinjen øverst og knappene nederst på enheten. Valget huskes. Nettleseren krever en berøring, så appen går i fullskjerm ved første trykk etter at den er åpnet. Valget gjelder bare enheten det slås på.

Når et brett har stått urørt i 2, 5 eller 15 minutter, vises klokka og middagen i dag og i morgen på en rolig flate. Et trykk på skjermen tar deg tilbake. Hvilevisningen vises ikke på telefon, og kan slås av under Oppsett. Den holder ikke skjermen tent selv. Bruk «Skjerm på» til det.

## Sikkerhetskopi

Under Oppsett kan innholdet lastes ned som en fil og hentes inn igjen, også på en annen enhet. Filen tar med bilder og PDF-er. Slettes nettleserdataene på brettet, forsvinner innholdet. Appen minner om sikkerhetskopi når det er gått mer enn 30 dager siden sist.

### Daglig kopi

- Appen tar selv vare på innholdet slik det var første gang den ble brukt hver dag, sju dager tilbake. «Gå tilbake til en tidligere dag» under Oppsett setter innholdet tilbake, og det kan angres. Disse kopiene har ikke med bilder og PDF-er som er slettet etterpå.
- «Velg mappe» lar appen skrive en fullstendig sikkerhetskopi til en mappe på enheten, én fil per dag innholdet er endret, mens appen er åpen. De sju siste filene beholdes, og andre filer i mappen røres ikke. Det krever en nettleser som kan skrive til mapper, for eksempel Chrome 132 eller nyere på Android. Noen nettlesere ber om tilgang til mappen på nytt etter en omstart. Da sier appen fra, og «Gi tilgang» er nok.
- Begge deler ligger på samme enhet som appen. De hjelper mot feil og sletting, ikke mot at enheten går i stykker eller blir borte. Last ned en sikkerhetskopi og legg den et annet sted av og til.
- Sikkerhetskopier inneholder alt som er lagt inn, også bilder og PDF-vedlegg. Oppbevar dem deretter.

## Oppdatere appen

Last opp nye versjoner av filene til repoet. Brettet henter den nye versjonen neste gang appen åpnes med nett, og sier fra når den er klar. Under Oppsett står versjonen som kjører, og «Se etter ny versjon» henter den nyeste med en gang. Innholdet på brettet berøres ikke.

## Filer

- `index.html` – hele appen
- `manifest.webmanifest`, `sw.js` – gjør at appen kan installeres og åpnes uten nett
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` – appikon

Skriftene Barlow og Barlow Condensed er lisensiert under SIL Open Font License 1.1. QR-koden lages med qrcode-generator av Kazuhiko Arase, under MIT-lisensen. Lisensteksten står i `index.html`.
