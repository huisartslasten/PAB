# PacoGO Deluxe — Technology Decisions v0.1

**Status:** onderzoeks- en beslisregister; er is nog geen definitieve engine- of character-tool gekozen.

## 1. Vast uitgangspunt

Technologie wordt gekozen op basis van de vastgestelde verantwoordelijkheden, bestaande repository, gewenste visuele kwaliteit, herbruikbaarheid, onderhoudbaarheid en testbaarheid.

Niet andersom: we kiezen niet eerst een populair programma en proberen daarna PacoGO daarin te persen.

## 2. Genoemde referenties uit de eerdere research

| Technologie | Genoemde mogelijke rol | Status |
|---|---|---|
| Phaser | Mogelijke 2D-rendering-, input- en scene-engine | Kandidaat; niet gekozen |
| PixiJS | Rendering, scene graph en interactieve objecten | Kandidaat; niet gekozen |
| Construct 3 | Referentie voor Objects, Behaviors en Events/Event Sheets | Onderzoeksreferentie; niet gekozen |
| H5P | Inspiratie voor educatieve interactiepatronen en drag/drop-UX | Inspiratie; geen gekozen onderlaag |
| Genially | Inspiratie voor visuele scene-interactie | Inspiratie; niet gekozen |
| Ink | Referentie voor verhaalstructuur en verhaal-logica | Inspiratie; niet gekozen |
| Twine | Referentie voor verhaalstructuur en verhaal-logica | Inspiratie; niet gekozen |

## 3. Character- en animatietechniek

Voor het Character System zijn 2D-skeletal animation, vectoranimatie en andere passende methoden mogelijke onderzoekslijnen. Er is nog geen methode of programma gekozen.

Vergelijking volgt pas nadat de character-eisen en gewenste Paco-bewegingen voldoende zijn uitgewerkt.

## 4. Beslisprocedure

Voor iedere technologiekeuze documenteren we:
1. Welk concreet probleem moet worden opgelost?
2. Welke eisen volgen uit de goedgekeurde architectuur?
3. Welke bestaande PacoGO-technologie of module kan al voldoen?
4. Welke kandidaten zijn onderzocht?
5. Wat zijn de voor- en nadelen voor PacoGO?
6. Welke keuze wordt voorgesteld en waarom?
7. Akkoord van de gebruiker.
8. Besluit, datum en eventuele gevolgen voor de repo.

Een genoemde kandidaat is geen besluit. Geen dependencies toevoegen of technische basis wijzigen voordat de keuze is besproken en goedgekeurd.

## 5. AI-first character-productieonderzoek — 8 december 2026

De gebruiker heeft als uitgangspunt vastgesteld dat de eerste aanpak AI-first is. Er is momenteel geen illustrator beschikbaar; een illustrator is geen startvoorwaarde. Onderzoek daarom eerst een workflow met AI en zelf te gebruiken software. Externe specialistische hulp is uitsluitend een terugvaloptie na concrete, gedocumenteerde proeven.

Karakterconsistentie is een harde eis: een goedgekeurd Paco- of Milo-ontwerp moet herkenbaar hetzelfde blijven over verschillende aanzichten, houdingen, scènes en animaties. Een workflow die telkens een nieuw vrij gegenereerd karakter oplevert, voldoet niet.

Voor Paco geldt bovendien dat hij een hond is met menselijke eigenschappen. De bewegingsbasis moet viervoetig lopen en rennen ondersteunen, maar ook zitten, waar passend rechtop zitten/staan en voorwerpen oppakken of vasthouden. Een menselijke biped-rig is dus geen passende uitgangsaanname.

### Onderzochte kandidaten en referenties (nog niet gevalideerd)

- **Rive:** kandidaat voor vector-/rastergebaseerde karakteropbouw, rigging, animatie, state machines en web-runtime. Nog niet praktisch getest met een viervoetige hond.
- **Spine 2D:** kandidaat voor gespecialiseerde 2D-skeletal animation en herbruikbare animaties. Vereist bruikbare losse karakteronderdelen; nog niet praktisch getest met Paco's eisen.
- **Image-to-PSD:** onderzocht als mogelijke AI-hulp om één karakterafbeelding op te delen in afzonderlijke lagen. Bruikbaarheid en kwaliteit voor een hond moeten worden getest.
- **Animate4Me:** onderzocht als mogelijke afbeelding-naar-rig/animatie-dienst. Claims en output zijn nog niet onafhankelijk gevalideerd voor Paco.
- **Iki:** vroeg open-source project rond AI-ondersteunde karakteronderdelen/rigging; huidige beperkingen voor volledige viervoetige karakters moeten nader worden gecontroleerd.
- **EvonX Character Rigger:** de geraadpleegde informatie vermeldde geen ondersteuning voor viervoetige dieren in de gratis versie; daarom geen directe kandidaat voor Paco zonder nieuwe verificatie.

Deze namen zijn onderzoeksresultaten/kandidaten, geen goedgekeurde technologiekeuzes. Controleer actuele mogelijkheden, licenties, prijzen, exportformaten, onderhoudbaarheid en PacoGO-webintegratie opnieuw voordat een keuze wordt voorgesteld.

### Verplichte proof-of-concept voor technologiekeuze

Test met een hondachtig karakter, niet alleen met een menselijk figuur. De proef moet aantonen:
1. één goedgekeurd karakterontwerp en consistente aanzichten;
2. omzetting naar afzonderlijke, bruikbare onderdelen of een gelijkwaardig animatiemodel;
3. viervoetig lopen en rennen;
4. zitten en gecontroleerd rechtop zitten/staan;
5. voorwerpen oppakken/vasthouden met voorpoten of bek;
6. kop, ogen, oren, mond en staart afzonderlijk laten reageren;
7. behoud van uiterlijk en proporties na beweging en tussen scènes;
8. herbruikbaarheid voor een tweede personage zonder het hele systeem opnieuw te bouwen.

De professionele werkwijzen van onder andere PAW Patrol en Disney zijn referenties voor het combineren van dierlijke beweging met menselijke expressie/handelingen. Ze zijn geen technische blauwdruk en geen kwaliteitsclaim voor een AI-tool.

Er is nog geen keuze gemaakt voor Rive, Spine, een AI-dienst, een 2D-/3D-aanpak of een specifieke rig. Geen dependency toevoegen en geen implementatie starten zonder afzonderlijk voorstel en akkoord.
