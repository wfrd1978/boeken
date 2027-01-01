# CLAUDE.md — Boeken (de deelbare app)

Lees dit bestand en `SPEC.md` aan het begin van elke sessie.

## Wat dit is

Een deelbare versie van de boeken-app (repository `boeken-app`), voor vrienden en familie.
Adres: https://wfrd1978.github.io/boeken/. Gestart als kopie; de persoonlijke onderdelen van de
eigenaar zitten er niet in. Iedereen begint met een lege lijst; alle gegevens blijven op de eigen
telefoon en in de eigen backups.

## Werkafspraken

1. **Kleine stappen.** Eén stap = één zichtbaar resultaat dat de eigenaar op zijn telefoon kan testen. Begin elke stap met één zin: wat we bouwen en hoe hij het test.
2. **De eigenaar test zelf** (maximaal drie handelingen). Pas als hij zegt dat het werkt, is de stap klaar.
3. **Git-commit na elke werkende stap**, in duidelijk Nederlands.
4. **Uitleg in gewoon Nederlands**, zonder vakjargon.
5. **Data is heilig.** Nooit iets aan de opslag wijzigen zonder te waarschuwen.
6. **Spec bijhouden** in `SPEC.md`, in dezelfde commit.
7. **Geen metadata onder antwoorden.**
8. **Anoniem committen.** De repository is openbaar. Commits altijd als `boeken-app <345948944+wfrd1978@users.noreply.github.com>`. Geen namen, mailadressen of persoonlijke gegevens in de code of de bestanden.
9. Geen betaalde diensten of API-sleutels zonder expliciete toestemming.

## Samenwonen met de boeken-app

Beide apps staan op wfrd1978.github.io en delen dus dezelfde browseropslag. Daarom:

- eigen database: `boeken-gedeeld` (de boeken-app gebruikt `boeken`);
- eigen voorkeuren: alles via `src/lokaal.js` met voorvoegsel `boeken:` (nooit rechtstreeks `localStorage`);
- eigen service-worker-opslag: namen beginnen met `deel-`, en de app ruimt alleen `deel-…` op;
- nieuws en reeksen komen uit de boeken-app (`/boeken-app/nieuws.json`, `/boeken-app/reeksen.json`): die zijn algemeen, zo is er één dagelijkse taak.

## Tiplijst (`public/tips.json`)

Eén algemene lijst voor iedereen. Velden zoals in de boeken-app, met `soort`: `nieuw`, `parel` of `koboplus`.
De telefoon kiest zelf: tips uit de categorieën in het profiel vooraan, boeken die je al hebt vallen weg.
`koboplus`-tips staan in een eigen rij en alleen bij wie Kobo Plus heeft. Kobo blokkeert automatisch
controleren; neem alleen titels op die een uitgever, boekhandel of Kobo zelf als nieuw in Kobo Plus noemt,
en zet de bron in `reden`. Verzin geen samenvattingen: liever geen `synopsis` (de app haalt die zelf op).

## Stappenplan

| Stap | Resultaat om te testen |
|------|------------------------|
| 1 | ~~Kopie online op wfrd1978.github.io/boeken, naast de boeken-app~~ — getest en klaar (30 okt) |
| 2 | ~~Welkomstscherm in vier stappen: naam en foto (niet verplicht), hoe je leest, e-reader en Kobo Plus, favoriete categorieën~~ — getest en klaar (30 okt) |
| 3 | ~~Opruimen: profiel alleen naam en foto; recensiehulp, Excel-import en statistieken eruit; teksten herschreven~~ — getest en klaar (30 okt). Op verzoek van de eigenaar zitten statistieken, maandanalyse, jaarterugblik, leesdoel, Excel-import en 'Over jou' met lezersprofiel er sinds 8 nov weer in (getest en goed); de recensiehulp blijft eruit |
| 4 | ~~Tips per persoon gekozen uit één algemene lijst, plus rij 'Nieuw in Kobo Plus'; Kobo-onderdelen alleen bij een e-reader, Kobo Plus-onderdelen alleen bij Kobo Plus~~ — getest en klaar (30 okt) |
| 5 | ~~Eigen Google-sleutel in een eigen project, beperkt tot wfrd1978.github.io (Safari stuurt alleen het domein mee)~~ — getest en klaar (31 okt) |
| 6 | ~~Wekelijkse taak voor de algemene tips (`tips.json`), met proefrun~~ — getest en klaar (31 okt) |
| 7 | Delen met een proefgroep van twee of drie mensen |

## Werklijst (ideeën van de eigenaar, nog niet ingepland)

- **Uitleg 'Zet op beginscherm' in het welkomstscherm** (31 okt, gebouwd, getest en goed): wie de app voor het eerst in Safari opent, krijgt in het welkomstscherm uitgelegd hoe je hem op het beginscherm zet (deelknop → Zet op beginscherm), met de waarschuwing dat Safari en de app op het beginscherm elk hun eigen gegevens hebben. Eventueel herkennen of de app al vanaf het beginscherm draait en de uitleg dan overslaan.

- ~~**Zoekveld boven het toetsenbord**~~ (28 nov): overgenomen uit de boeken-app, daar getest en klaar.

- ~~**Boeken Wrapped**~~ (4 dec): overgenomen uit de boeken-app, getest en klaar.

- ~~**Wrapped rijker**~~ (5 dec): overgenomen uit de boeken-app, daar getest en goed: stapelhoogte, eerste en laatste boek, genre-race, dunste boek, leesleeftijd en quiz.

- ~~**Startpagina Actueel en pagina Boeken**~~ (4 dec): overgenomen uit de boeken-app, getest en klaar.

- ~~**Nieuw ontwerp en naam 'Uitgelezen'**~~ (5 dec): overgenomen uit de boeken-app, daar getest en goed. Archivo-letter (zelf gehost), kop UITGELEZEN met 'Uit' in groen, covers als boeken, gouden legger, groen-zwarte koppen, nieuwe profielpagina met potloodje op de foto, startscherm met getypte naam, nieuws met beeld, 'Net uit', grote terugknop. Naam op het beginscherm Uitgelezen; welkomstscherm met de payoff 'Het verhaal blijft.' (eerst 'Boek uit, het verhaal blijft.', ingekort op 5 dec). De klasse `proef` op de pagina zet het ontwerp aan (`public/thema.js`), er is geen proefknop.

- ~~**Nieuwsartikel met beeld**~~ (5 dec, in de boeken-app getest en goed): cover of schrijversfoto klein naast de eerste alinea (de brede cover bovenaan is teruggedraaid).

- ~~**Aantekeningen, opmaak en profiel**~~ (5 dec): overgenomen uit de boeken-app, daar getest en goed: aantekeningen, opmaak (vet/cursief/onderstreept), lezersprofielpagina met bewerken, leesdoel met leeslijst, profiel inrichten, profielonderdelen op Actueel, nieuwe kop boekpagina, delen met afbeelding, rij Gelezen. Leesvoorkeuren ingeklapt op het profiel.

- **Verrijkingen en foto's van schrijvers** (5 dec): overgenomen uit de boeken-app, getest en goed: aantekeningen-overzicht mooier (sorteren op datum, schrijver, serie of titel; 'Om te onthouden' weer weg; Deel en Wijzig als icoonknopjes, verwijderen door te vegen), Vandaag jaren geleden, Volgende deel, Meer van deze schrijver, herlezen, schrijverspagina met foto, aantekening en leesmaand delen, aanmoediging bij het leesdoel, foto's van schrijvers betrouwbaarder (5 dec), Leen bij de bibliotheek. In deze app vraagt het welkomstscherm (stap 2) of je lid bent van de bibliotheek; wijzigen kan in Instellingen (inklapbaar). In Instellingen kun je het welkomstscherm opnieuw doorlopen (getest en goed, 5 dec). Startscherm: in het logo slaat een bladzijde om (getest en goed, 5 dec).

- **Deelkaarten in één stijl** (5 dec): overgenomen uit de boeken-app, getest en goed: richting A 'Zaterdagkrant' voor boek, aantekening, leesmaand en leesjaar (Wrapped).

- **Payoff getypt en tip bij delen** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): op het startscherm staat na de naam de payoff er in één keer, rechts uitgelijnd (eerst getypt); delen als afbeelding stuurt een korte tip mee ('Hier een leuke tip, ik lees nu …') met een link naar bol.com, en naar Kobo alleen bij wie een e-reader heeft. De tekst staat ook op het klembord.

- **Overzicht van alle schrijvers** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): schakelaar Boeken | Schrijvers bovenaan Boeken, met foto's, aantal boeken, sterren, zoeken en sorteren; link 'Alle schrijvers ›' op het profiel.

- **Schrijversfoto's en 'Nog niet in je kast'** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): foto's uit meer bronnen (Wikipedia in meer talen, Wikidata, Open Library), anders een groen bolletje met gouden initialen; op de schrijverspagina andere boeken van de schrijver met '+ Wil ik lezen'. Je eigen Wil ik lezen-boeken als kaarten in 'Op je leeslijst', niet in de lijst. In de boeken-app getest en goed; daarna nog meer foto's gezocht ('Achternaam, Voornaam' omgedraaid, meer beroepen). Zelf een foto kiezen is op verzoek weer weggehaald; in plaats daarvan tellen ook personen die geen schrijver van beroep zijn (sporters, presentatoren), mits Wikidata bevestigt dat het een persoon is — getest en goed (5 dec). Ook niet-vrije foto's van Wikipedia (5 dec, getest en goed). Foto's van schrijvers worden op de telefoon bewaard (`deel-fotos-v1`) en het extra zoeken gaat rustiger (hooguit 25 per keer) — getest en goed (5 dec). Bio bij meer schrijvers (ook personen die geen schrijver van beroep zijn, anders Open Library of de omschrijving van Wikidata) en de link 'Meer over [naam]' — getest en goed (5 dec). De app vult schrijversinformatie zelf regelmatig aan op de achtergrond (hooguit 12 per keer; zonder tekst of foto elke week opnieuw) — getest en goed (5 dec). Engelse schrijverstekst wordt bij het bekijken vertaald naar het Nederlands en bewaard; tekst tussen sterretjes wordt vetgedrukt — getest en goed (5 dec). 'Nog niet in je kast' toont Nederlandse uitgaven eerst (andere talen alleen bij weinig Nederlandse, en dan alleen Engels) — getest en goed (5 dec). Tik op een boek bij 'Nog niet in je kast' voor een venster met cover, gegevens, synopsis (Engels vertaald), '+ Wil ik lezen', bol.com en Kobo (alleen bij een e-reader); vertalingen van hetzelfde boek staan er maar één keer in (via de KB) — getest en goed (5 dec).

- **Pagina Boeken rustiger** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): zoekveld met vergrootglas, kleinere tabjes, Sorteer en Toon als knopjes op één regel met het aantal; Toon groen bij een filter; scheidingslijnen vanaf de tekst.

- **Letterbalk zoals Contacten** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): A–Z rechts bij Boeken op Titel/Auteur en Schrijvers op achternaam, vanaf 12 regels.

- **Leesdoel op 1 januari** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): in januari één keer de vraag naar een leesdoel voor het nieuwe jaar (niet tijdens het welkomstscherm), omgerekend naar boeken per maand en bladzijden per dag (per week weggelaten: twee staat mooier), met een frisse aanmoediging; dezelfde omrekening bij het leesdoel op het profiel (`src/leesdoel.js`); de vraag zelf verschijnt pas in januari.

- **Ontbrekende schrijvers en gelijktrekken** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): schrijver aanvullen via de KB (bij ISBN en nieuwe boeken), knop 'Zoek de ontbrekende schrijvers' in Instellingen; backup in één tik (klaargemaakt zodra Instellingen opent; alleen `boeken:`-voorkeuren tellen mee); aantal vijfsterrenboeken in de profielkop; `bieb` gaat mee in de backup.

- **Knop Boeken onthoudt de weergave** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): de knop Boeken in de balk opent Boeken of Schrijvers, waar je het laatst was (`boeken:boekenWeergave`).

- **Backupblok opnieuw opgemaakt** (5 dec): overgenomen uit de boeken-app, getest en goed (5 dec): één brede knop, status en aantal boeken op een eigen regel, terugzetten als link; inklapbaar zoals de andere blokken, open als een backup nodig is.

- **Wrapped: verfilmingen en laadscherm** (6 dec, verfilmingen getest en goed; laadscherm ter test): overgenomen uit de boeken-app: kaart 'Ook op het scherm' (verfilmde boeken van dit jaar), laadscherm met opverende covers en een wisselende regel, hooguit tien seconden wachten, in december/januari vooraf opgehaald (`boeken:wrappedVoorbereid`). De landenkaart is op verzoek weer weggehaald (herkende te weinig landen).

- **Terugblikken op het profiel** (6 dec, getest en goed; jaren paginabreed getest en goed): boven de vijfsterrenboeken, laatste drie maanden als kaarten met covers, laatste drie jaren als groene kaarten; geen lange lijst meer. Daarbij opgelost: Mijn vijfsterrenboeken bleef op het profiel van deze app altijd leeg.

- **Scannen bij Meerdere boeken en Nederlandse boeken van schrijvers** (6 dec, ter test): uitleg via de Camera-app met knoppen Plak en Leegmaken; 'Nog niet in je kast' haalt eerst alle Nederlandse uitgaven bij de KB (via de schrijver in het KB-register), hooguit 18. Overgenomen uit de boeken-app.

- **Kobo-keuzes bij Meerdere boeken** (6 dec, getest en goed): onder Zet ze op het blok Kobo en boek (zonder e-reader: Gekocht, alleen Papieren boek gekocht), alleen bij Wil ik lezen en Aan het lezen, voor alle aangevinkte boeken.

- **Oplichtend vlak bij laden** (6 dec, ter test): overgenomen uit de boeken-app: een cover die nog laadt licht zacht op (`img.laadt`). Ook het kaartje 'Je leesmaand' in de kleur van de covers van die maand (anders groen).

- **Geen dubbele foto bij het nieuws** (19 dec, goedgekeurd 1 jan 2027): overgenomen uit de boeken-app: twee berichten onder elkaar met dezelfde schrijversfoto, dan een andere schrijver uit het bericht of geen beeld.

- **Startscherm één keer per dag** (20 dec, goedgekeurd 1 jan 2027): overgenomen uit de boeken-app: de animatie bij het openen alleen de eerste keer op een dag (`boeken:startschermDag`).

- **Startdatum en leestempo** (1 jan 2027): overgenomen uit de boeken-app, daar getest en goed: 'Begonnen op' op de boekpagina (vanzelf bij Aan het lezen, of zelf invullen), duur van het lezen, en Leestempo bij de statistieken (`startdata`, `src/leestijd.js`).

- **Aantekeningen schrijven zoals Notities, prullenbakje en sorteerknopjes** (1 jan 2027, ter test): overgenomen uit de boeken-app, daar getest en goed: schrijven en wijzigen op een eigen scherm (`src/notitie.js`, met Deel naast Bewaar), opmaakstrook vast boven het toetsenbord met Klaar, prullenbakje ook op de telefoon (eerst een vraag), sorteren met knopjes Nieuwste | Schrijver | Serie | Titel. Zonder de Bijbelonderdelen.

- **Schrijvers en synopsis bijgewerkt** (1 jan 2027, ter test): overgenomen uit de boeken-app, daar getest en goed: tabjes bij Schrijvers (`boeken:schrijverTab`), foto's van schrijvers meteen zichtbaar (`bewaardeFotos`), knop 'Zoek de ontbrekende foto's van schrijvers' en knop 'Zoek de ontbrekende synopsissen' in Instellingen bij Covers en synopsis, Apple Books als extra synopsisbron (`appleGeprobeerd`), synopsis en schrijverstekst ook uit andere talen vertaald (`vreemdeTaal`, label 'Automatisch vertaald'), schrijversnaam zonder lage streepjes.

- **Aantekeningen naast Boeken en Schrijvers** (1 jan 2027, ter test): overgenomen uit de boeken-app, daar goedgekeurd: brede schakelaar met icoontjes (boek, persoon, notitie), de gekozen knop groen; Aantekeningen via Boeken zonder terugknop en met Boeken in de balk, via het profiel met terugknop.

- **Wat is nieuw** (sinds dec 2026): nieuwe ronde in `src/watisnieuw.js` (`UITGAVE` = jjjj-mm), samen met de boeken-app, hooguit één per maand en alleen als het relevant is. Bovenaan Instellingen een knop naar alle rondes per maand (getest en goed, 5 dec); rondes met `eigen: true` (van vóór de start van deze app) vallen hier weg via `archief({ deelbaar: true })`.

## Wekelijkse taak

'Wekelijkse tips app Boeken' (zaterdag 07:12, Amsterdamse tijd) maakt elke week een nieuwe algemene `public/tips.json`. De opdracht staat in de account bij Routines. Is de bouwsessie weg: de taak opzoeken (list_triggers), opnieuw aan een nieuwe sessie met deze repository koppelen en een proefrun doen.
