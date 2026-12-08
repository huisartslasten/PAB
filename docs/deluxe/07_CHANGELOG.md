# PacoGO Deluxe — Changelog

## 2026-11-23 — Documentatiestructuur v0.1

- Centrale documentatie-index voor `docs/deluxe/` toegevoegd.
- Masterplan met visie, fasering en vaste repo-/kwaliteitsregels toegevoegd.
- De door de gebruiker akkoord bevonden architectuurboom vastgelegd.
- Verantwoordelijkhedendocument toegevoegd; open grenzen expliciet als nog uit te werken gemarkeerd.
- Generiek Character System vastgelegd met Paco als eerste personage en Milo als mogelijke latere toevoeging.
- Design System-scope vastgelegd zonder voortijdige visuele keuzes.
- Technologie-opties uit eerdere research opgenomen als kandidaten/inspiratie, niet als besluiten.
- Gefaseerd implementatieplan toegevoegd.
- Current Handoff toegevoegd voor overdracht tussen chats.
- Bestaande Technical Blueprint v0.1 behouden als gedetailleerde technische baseline; niet overschreven.
- Geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.

## 2026-11-23 — PACOGO CORE-verantwoordelijkheid akkoord

- De gebruiker heeft de voorgestelde verantwoordelijkheid en afbakening van PACOGO CORE expliciet goedgekeurd.
- In `02_RESPONSIBILITIES.md` vastgelegd: doel, wat Core wel en niet doet, bestaande owners, functionele inputs/outputs, afhankelijkheden en testbare acceptatierichtingen.
- Vastgelegd dat Core geen nieuwe monolithische module is en geen bestaande domeinowners dupliceert of overneemt.
- Volgende uitwerking: Engine Layer, te beginnen met de Learning Engine.
- Alleen documentatie gewijzigd; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt dus geen groene teststatus geclaimd.

## 2026-12-05 — Learning Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Learning Engine goedgekeurd als centrale verbinding voor alle leeractiviteiten: gewone lessen, oefeningen, spellen en opdrachten in de Deluxe-wereld.
- Vastgelegd dat de Learning Engine bestaande PacoGO-leerfunctionaliteit orkestreert en geen tweede leer-, curriculum-, oefen- of beoordelingssysteem vormt.
- Bestaande owners blijven leidend: `src/features/lessons/`, `src/features/practice/`, `src/services/game-catalog.js`, `pacogo-engine/` en bestaande services.
- Expliciet vastgelegd dat Quest-/ervaringsvoortgang niet gelijkstaat aan academische mastery.
- De precieze technische contracten en de relatie tussen Content, Activity en Task blijven open totdat de bestaande modellen zijn gecontroleerd.
- Alleen documentatie gewijzigd; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-05 — Interaction Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Interaction Engine goedgekeurd als generieke interactielaag voor PacoGO Deluxe: zowel voor Paco en de digitale wereld als voor interacties binnen leeractiviteiten, waaronder bijvoorbeeld het verdelen/snijden van een taart bij breuken.
- Vastgelegd dat de Interaction Engine de generieke handeling en het interactieverloop verwerkt; de betreffende leeractiviteit blijft verantwoordelijk voor vakspecifieke betekenis en inhoudelijke beoordeling.
- De Interaction Engine neemt geen curriculumregels, evidence, inference, mastery of academische leerprogress over.
- De bestaande UI-primitieven in `src/components/design-system.js` zijn niet aangemerkt als owner van generieke interactiesemantiek.
- De precieze lifecycle, technische contracten, event-schema's en fysieke implementatie blijven open; er is geen nieuwe module of API besloten.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-05 — Story Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Story Engine goedgekeurd als eigenaar van de narratieve structuur en verhaalvoortgang.
- Vastgelegd: Story, Chapter/Sequence, Story Beat, Dialogue Node, Narrative Choice en Story Conditions & Consequences.
- De Story Engine kan naar World-locaties/scènes verwijzen en Quest- of leeractiviteiten aanvragen, maar neemt hun eigenaarschap en werking niet over.
- Verhaalvoortgang blijft ervaringsvoortgang en wordt niet gelijkgesteld aan academische mastery.
- De precieze technische contracten, fysieke module, API's en opslag blijven open; er is geen implementatiebesluit genomen.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-05 — Quest Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Quest Engine goedgekeurd als eigenaar van missies en doelvoortgang.
- Vastgelegd: Quest-definities, objective-definities, prerequisites, activeringsvoorwaarden, voltooiingsvoorwaarden, verwijzingen naar beloningen en actuele Quest-status.
- Een Quest kan generieke interacties aanvragen via de Interaction Engine en leeractiviteiten starten via de Learning Engine, zonder die verantwoordelijkheden over te nemen.
- Vastgelegd dat Quest-voltooiing ervaringsvoortgang is en geen academische mastery.
- Twee technische grenzen zijn expliciet opengehouden: de verhouding tussen Quest Engine-status en Progress Engine-ervaringsvoortgang, en de relatie met de bestaande `src/features/challenges/challenge-registry.js`. Er is geen besluit genomen om bestaande Challenge-functionaliteit te vervangen, samen te voegen of te dupliceren.
- Geen nieuwe fysieke module, API, event-schema, opslagmodel of database besloten.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-05 — Game Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Game Engine goedgekeurd als verbinding tussen bestaande PacoGO-spellen en de PacoGO Deluxe-ervaring.
- Vastgelegd dat Deluxe-contexten bestaande spellen kunnen starten en het spelresultaat terug kunnen ontvangen.
- `src/services/game-catalog.js` blijft de canonieke gamecatalogus; bestaande game-runtimes blijven eigenaar van unieke spelmechanieken, scoring, beurten en winvoorwaarden.
- De Game Engine introduceert geen tweede gamecatalogus of parallelle game-ID-naamruimte en dupliceert geen Practice-functionaliteit.
- De Learning Engine blijft de centrale verbinding voor alle leeractiviteiten, waaronder spellen. De precieze samenwerking en start-/resultaatcontracten tussen beide engines blijven open.
- Hergebruik van `src/features/practice/practice-game-template.js` blijft afhankelijk van een nadere controle van bestaande afnemers en dekking.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-05 — Progress Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Progress Engine goedgekeurd als eigenaar van de brede ervaringsvoortgang binnen PacoGO Deluxe.
- Vastgelegd: bezochte scènes/locaties, verzamelde objecten, verhaalpositie, deelname aan spellen, ervaringsbeloningen en achievements.
- De Quest Engine blijft eigenaar van de actuele Quest- en objective-status. De Progress Engine mag die status gebruiken voor een breder ervaringsvoortgangsoverzicht, maar neemt het beheer niet over.
- Academische leerprogress — curriculum evidence, inference, mastery, next learning action en learner curriculum state — blijft bij `pacogo-engine/` en bestaande services.
- Expliciet vastgelegd dat geen tweede algemeen leerlingvoortgangssysteem wordt geïntroduceerd.
- Technische opslag, synchronisatie, aanlevering en aggregatie blijven open; er is geen nieuwe module, API, event-schema of database besloten.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-06 — Event Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Event Engine goedgekeurd als eigenaar van gedeelde, getypeerde en versieerbare gebeurteniscontracten tussen afgebakende PacoGO Deluxe-onderdelen.
- Vastgelegd dat events communicatiefeiten zijn, geen automatische opdrachten; producerende en consumerende domeinonderdelen blijven verantwoordelijk voor hun eigen feiten, interpretatie en status.
- De Event Engine neemt geen Quest-, Story-, Game-, World-, Interaction-, Progress- of curriculumverantwoordelijkheden over en introduceert geen tweede leerlingregistratie of algemene database.
- De bestaande Technical Blueprint v0.1-voorbeelden van eventtypen zijn als voorbeelden behouden, niet als definitieve eventlijst.
- Definitieve event-schema's, dispatch, dispatcher, payloads, opslag, retries en aflevergaranties blijven open. Conform de Blueprint wordt in de eerste prototypefase geen globale eventdatabase geïntroduceerd.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.


## 2026-12-06 — Experience Engine-verantwoordelijkheid akkoord

- De gebruiker heeft de Experience Engine goedgekeurd als eigenaar van presentatievoorkeuren en ervaringsconfiguratie voor PacoGO Deluxe.
- Vastgelegd: ervaringsprofielen, visuele stijl en informatiedichtheid, Paco-prominentie, animatie- en verhaalintensiteit, spelachtige vormgeving, interfacecomplexiteit, feedbacktoon en presentatie van voortgang/beloningen.
- Een Experience Profile is een presentatieconfiguratie, geen leerlingidentiteit, curriculumlevel of vaardigheidsoordeel. Leerlingvoorkeur is expliciet en wijzigbaar; leeftijd dwingt geen profiel af.
- Profielwisseling mag geen lessen, leerprogress, evidence of wereldstatus verliezen en mag leerinhoud, activiteitbeschikbaarheid, antwoordcorrectheid, evidence-eisen of masteryregels niet wijzigen.
- Bestaande UI-bouwstenen in `src/components/design-system.js` blijven behouden; concrete profielen, selectie, toepassing en opslag zijn nog open.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.

## 2026-12-06 — Content System-verantwoordelijkheid akkoord

- De gebruiker heeft de voorgestelde verantwoordelijkheid en afbakening van het Content System goedgekeurd.
- Vastgelegd dat het Content System herbruikbare Content Definitions en Activity Definitions ordent en hergebruik vanuit meerdere contexten ondersteunt, zonder een nieuw monolithisch systeem, universele registry of centrale database te besluiten.
- De begrippen Content Definition, Activity Definition, Task Model, Task Instance, Interaction en Presentation/Context zijn conceptueel van elkaar onderscheiden.
- Bestaande canonieke owners blijven behouden: lessons, practice, learning material, games, challenges, curriculum, story, quest, interaction en experience.
- Dezelfde onderliggende content of activiteit mag vanuit Lesson-, Story- en Quest-contexten worden gebruikt; contextuele framing en presentatie mogen verschillen, maar de onderliggende content, activiteit en eventuele curriculumtaak worden niet als onafhankelijke kopieën geforkt.
- Het bestaande PacoGO Exercise Build Protocol blijft leidend voor de stabiele, domeinoverstijgende oefen-ID. De technische relatie met Activity Definition en de bestaande registratiestructuur blijft open.
- De precieze technische relatie tussen Content, Activity en Task, de bestaande centrale registratiestructuren en het start-/resultaatcontract via de Learning Engine blijven onderwerp van nader onderzoek. Er is geen nieuw datamodel, API-contract, event-schema, fysieke module, database of migratie besloten.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.

## 2026-12-06 — World System-verantwoordelijkheid akkoord

- De gebruiker heeft de voorgestelde verantwoordelijkheid en afbakening van het World System goedgekeurd.
- Vastgelegd dat het World System de structuur, ruimtelijke organisatie en presentatie van Worlds, Locations, Scenes, Scene Objects en Environment beheert.
- Vastgelegd dat het World System scènes op basis van definities en beschikbare ervaringsstatus kan laten laden en weergeven.
- Scene Objects kunnen in scènes aanwezig zijn; generieke interacties blijven bij de Interaction Engine. Karakterprofielen en karaktergedrag blijven bij het Character System; verhaal- en Quest-logica blijven bij Story Engine en Quest Engine.
- Progress Engine kan ervaringsfeiten over bezochte scènes/locaties gebruiken, maar neemt scene- of Quest-beheer niet over. Curriculum, evidence, inference en mastery blijven bij de bestaande Curriculum Engine.
- De repository-audit vond geen afzonderlijke bestaande World-, Location- of Scene-owner en geen generiek World-object- of Environment-model. Bestaande DOM/SVG-leerinterface-renderers zijn geen algemene world renderer.
- De technische modellen, scene lifecycle, scene state, renderingtechnologie, opslag en authoringrelatie blijven open. Er is geen nieuwe fysieke module, renderer, framework, API, event-schema, database of migratie besloten.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.

## 2026-12-07 — Presentatieniveaus voor Paco en Milo vastgesteld

- De gebruiker heeft het ontwerpprincipe goedgekeurd dat de visuele en interactieve uitgebreidheid van Paco en Milo afhangt van de functie van de ervaring.
- Vastgelegd dat belangrijke verhaalontwikkelingen rijk en cinematografisch mogen worden uitgewerkt, terwijl leeractiviteiten helder, snel en functioneel blijven.
- Drie functionele presentatieniveaus beschreven: uitgebreide verhaal scènes, lichte karakterinteracties bij leeractiviteiten en gewoon oefenen waarbij personages minimaal of niet aanwezig hoeven te zijn.
- Vastgelegd dat dit functionele ontwerpindelingen zijn en nog geen technische modes, kwaliteitsnormen of verplichte UI-layouts.
- De grens tussen Character System en Experience System expliciet opengehouden; de precieze technische verantwoordelijkheidsverdeling moet nog worden getoetst.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, assets, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.

## 2026-12-08 — Character-productierichting verduidelijkt (AI-first, viervoetige hond)

- De gebruiker heeft verduidelijkt dat Paco een hond is met menselijke eigenschappen: viervoetige voortbeweging is de basis; zitten, rechtop zitten/staan en voorwerpen oppakken/vasthouden moeten eveneens worden onderzocht.
- AI-first is als productie-uitgangspunt vastgelegd. Er is momenteel geen illustrator beschikbaar; een illustrator is geen voorwaarde om te starten en is uitsluitend een mogelijke terugvaloptie na concrete proeven.
- Karakterconsistentie is als harde kwaliteitseis vastgelegd: Paco en Milo moeten herkenbaar hetzelfde blijven over aanzichten, houdingen, scènes en animaties. Een vaste goedgekeurde visuele referentie per personage is vereist.
- Professionele antropomorfe dierenanimatie (onder meer PAW Patrol en Disney) is als onderzoeksreferentie besproken; er is geen bestaande stijl of karakter gekozen om te kopiëren.
- Rive, Spine en AI-ondersteunde afbeelding-naar-lagen/rigging-tools blijven kandidaten; geen tool of animatiemethode is gekozen.
- De proof-of-concept moet een viervoetig hondenkarakter testen, inclusief lopen, rennen, zitten, rechtop handelen, voorwerpen hanteren en consistente identiteit.
- Alleen documentatie gewijzigd op `refactor/professional-v1`; geen applicatiecode, character-assets, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd; er wordt geen groene teststatus geclaimd.
