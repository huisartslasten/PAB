# PacoGO Deluxe — Verantwoordelijkheden v0.1

**Status:** PACOGO CORE, Learning Engine, Interaction Engine, Story Engine, Quest Engine, Game Engine, Progress Engine, Event Engine, Experience Engine, Content System en World System door gebruiker akkoord; overige onderdelen nog uit te werken.  
**Belangrijk:** dit document vult geen onbesliste grenzen zelf in.

## 1. Werkwijze

Voor ieder onderdeel leggen we uiteindelijk vast:
1. Doel en verantwoordelijkheid.
2. Wat het onderdeel wel doet.
3. Wat het nadrukkelijk niet doet.
4. Welke gegevens of contracten het gebruikt.
5. Welke onderdelen het aanroept of waarvan het afhankelijk is.
6. Welke resultaten/events het levert.
7. Hoe het afzonderlijk getest kan worden.
8. Welke bestaande PacoGO-owner behouden blijft.

## 2. Bestaande canonieke eigenaars — behouden

De technische Blueprint v0.1 heeft de volgende bestaande owners in de repository geïdentificeerd. Deze mogen niet zonder bewijs en expliciet besluit worden vervangen of gedupliceerd.

| Domein | Bestaande eigenaar | Afspraak |
|---|---|---|
| Applicatiestart, routing en gedeelde runtime | `src/core/` | Bestaande Core hergebruiken |
| Leerlingidentiteit/rooster | `src/core/student-registry.js` en bestaande learner-link service | Geen tweede identiteitssysteem |
| Supabase-clientselectie | `src/services/supabase-client.js` | Bestaande clientselectie behouden |
| Lessen en lesworkflows | `src/features/lessons/` | Bestaande lesowner behouden |
| Learning-material-elementen | `src/features/learning-material/element-registry.js` | Geen parallelle registry |
| Gamecatalogus | `src/services/game-catalog.js` | Canonieke gamecatalogus behouden |
| Practice-facade en vraagcyclus | `src/features/practice/` | Bestaande owners hergebruiken |
| Challenges | `src/features/challenges/challenge-registry.js` | Challenge-domein behouden |
| Curriculumuitvoering, evidence, inference en mastery | `pacogo-engine/` en bestaande services | Niet dupliceren in Deluxe |
| Generieke UI-primitieven | `src/components/design-system.js` | Bestaande UI-primitieven inspecteren en hergebruiken |
| Generieke pagina-shell | `src/components/page-template.js` | Niet verwarren met world-scènes |

Bron: [Technical Blueprint v0.1](PacoGO_Deluxe_Blueprint_v0.1.md), repository-audit en canonical owners.

## 3. PACOGO CORE — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord.**

### 3.1 Doel

PACOGO CORE vormt de overkoepelende platformbasis waarop de bestaande PacoGO-functionaliteit en de latere Deluxe-systemen kunnen functioneren. Core is geen nieuwe monolithische module die bestaande domeinen overneemt.

De bestaande onderdelen behouden hun eigen eigenaarschap. Deluxe sluit aan op die bestaande basis.

### 3.2 Wat Core doet

- De applicatie starten en beheren.
- Gebruikersidentiteit en authenticatie beschikbaar maken via de bestaande voorzieningen.
- Leerlingen en hun bestaande registraties beschikbaar maken.
- Gedeelde applicatiestatus beheren.
- Toegang tot bestaande diensten verzorgen.
- De aansluiting tussen bestaande PacoGO-functionaliteiten en nieuwe Deluxe-onderdelen mogelijk maken.

### 3.3 Wat Core nadrukkelijk niet doet

- Zelf curriculumregels bepalen.
- Zelf mastery of leerprogress berekenen.
- Een tweede leerlingregistratie introduceren.
- Een tweede databaseclient maken.
- Lesinhoud dupliceren.
- Story-, Quest- of Game-logica overnemen.

### 3.4 Bestaande owners

| Verantwoordelijkheid | Bestaande owner |
|---|---|
| Applicatiestart, routing en gedeelde runtime | `src/core/` |
| Leerlingregistratie | `src/core/student-registry.js` en bestaande learner-link service |
| Databaseverbinding en projectselectie | `src/services/supabase-client.js` |
| Lessen en lesworkflows | `src/features/lessons/` |
| Curriculum en leerresultaten | `pacogo-engine/` en bestaande services |
| Algemene paginaopbouw | `src/components/page-template.js` |
| Gedeelde UI-elementen | `src/components/design-system.js` |

Deze lijst benoemt bestaande owners; ze creëert geen nieuwe fysieke Core-module of nieuw technisch contract.

### 3.5 Inputs en outputs — functionele afbakening

| Inputs | Outputs |
|---|---|
| Gebruikerssessie | Beschikbare gebruikersidentiteit |
| Bestaande leerlingregistratie | Beschikbare leerlinggegevens |
| Applicatieconfiguratie | Gedeelde applicatiestatus |
| Navigatieverzoeken | Beschikbare applicatieroutes |
| Verzoeken aan bestaande diensten | Toegang tot de bestaande services |

Dit is de goedgekeurde functionele afbakening, geen reeds vastgesteld technisch API-contract.

### 3.6 Afhankelijkheden

Core werkt met de bestaande voorzieningen voor:
- Authentication / Identity;
- Student Registry;
- Existing Services;
- Feature Modules;
- Curriculum Engine;
- Shared UI.

De precieze technische interfaces tussen deze onderdelen en toekomstige Deluxe-modules blijven onderwerp van latere uitwerking.

### 3.7 Testbare contracten

De verantwoordelijkheid moet uiteindelijk aantoonbaar maken dat:
1. Een bestaande gebruiker correct wordt herkend.
2. De bestaande leerlingregistratie behouden blijft.
3. Deluxe dezelfde leerlingidentiteit gebruikt.
4. De bestaande Supabase-client wordt hergebruikt.
5. De bestaande lessen en curriculumfunctionaliteit blijven werken.
6. Deluxe geen tweede bron van waarheid introduceert.

Dit zijn acceptatierichtingen voor de latere technische uitwerking; er is in deze documentatiestap geen nieuwe test of implementatie toegevoegd.

## 4. Learning Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische contracten zijn nog niet vastgesteld.

### 4.1 Doel

De Learning Engine is de centrale verbinding die ervoor zorgt dat alle leeractiviteiten — gewone lessen, oefeningen, spellen en opdrachten in de Deluxe-wereld — via de bestaande PacoGO-leerfunctionaliteit verlopen.

De Learning Engine orkestreert de start en afhandeling van een leeractiviteit. Het is geen tweede leer-, curriculum-, oefen- of beoordelingssysteem.

### 4.2 Wat de Learning Engine doet

- Een aangevraagde leeractiviteit verbinden met de juiste bestaande PacoGO-owner.
- De activiteit via de bestaande Practice- of Curriculum-functionaliteit starten.
- Antwoorden en interacties doorgeven aan de bestaande controller of runtime die daarvoor verantwoordelijk is.
- Het resultaat van de activiteit op een herkenbare manier teruggeven aan de aanvragende ervaring.
- Waar van toepassing de bestaande Curriculum Engine de leerobservaties laten verwerken.

### 4.3 Wat de Learning Engine nadrukkelijk niet doet

- Zelf SLO-doelen of curriculumstructuren definiëren.
- Zelf bepalen of een leerling een vaardigheid beheerst.
- Zelf evidence, inference, mastery, leerprogress of drempelwaarden berekenen.
- Een tweede bron voor leerlingstatus of leerresultaten introduceren.
- Lesinhoud, vragen, oefeningen of gamecatalogi dupliceren.
- Quest- of verhaalvoortgang gelijkstellen aan academische leerbeheersing.

### 4.4 Bestaande canonieke owners

| Verantwoordelijkheid | Bestaande owner |
|---|---|
| Lessen en lesworkflows | `src/features/lessons/` |
| Practice-facade en vraagcyclus | `src/features/practice/` |
| Gamecatalogus | `src/services/game-catalog.js` |
| Curriculumuitvoering, evidence, inference en mastery | `pacogo-engine/` en bestaande services |

Er is op basis van de huidige audit geen afzonderlijke fysieke Learning Engine-module vastgesteld. De Learning Engine is op dit moment een goedgekeurde verantwoordelijkheid binnen de architectuur, geen besluit over een nieuwe map, service of API.

### 4.5 Functionele werking

1. Een PacoGO-onderdeel of Deluxe-ervaring vraagt om een leeractiviteit.
2. De Learning Engine verbindt dat verzoek met de bestaande owner en laat die functionaliteit de activiteit uitvoeren.
3. De bestaande oefen-, les-, spel- of toetsruntime verwerkt de activiteit en levert het resultaat.
4. De Learning Engine geeft het resultaat terug aan de aanvragende ervaring.
5. Waar het resultaat curriculumrelevante observaties bevat, verwerkt de bestaande Curriculum Engine die volgens de bestaande regels.

Een Quest kan bijvoorbeeld vragen om een rekenactiviteit om een brug vrij te spelen. De Learning Engine verbindt die opdracht met de bestaande rekenfunctionaliteit. De Quest mag vervolgens haar eigen opdrachtvoortgang bepalen, maar niet zelfstandig concluderen dat de leerling een rekenvaardigheid beheerst.

### 4.6 Open technische punten — nog geen besluit

De precieze relatie tussen Content, Activity en Task, de bestaande les- en curriculum-modellen, en het exacte resultaat-/integratiecontract moeten eerst in de bestaande code en documentatie worden gecontroleerd. Er wordt nu geen nieuw datamodel, API-contract, event-schema of fysieke module-indeling vastgelegd.

### 4.7 Testbare contractrichtingen

- Leeractiviteiten uit verschillende PacoGO-ervaringen gebruiken de bestaande leerowners.
- De Learning Engine introduceert geen tweede vraagcyclus, gamecatalogus of curriculumlogica.
- Antwoorden worden verwerkt door de bestaande controller/runtime.
- Curriculumrelevante observaties blijven door de bestaande Curriculum Engine verwerkt worden.
- Ervaring-/Quest-voltooiing wordt niet als academische mastery opgeslagen of geïnterpreteerd.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen code of tests toe.

## 5. Beoogde overige Deluxe-onderdelen — verantwoordelijkheden nog uit te werken

Onderstaande omschrijvingen zijn voorlopige domeinrichtingen op basis van de goedgekeurde architectuurboom en de technische Blueprint. Ze zijn geen definitieve implementatiecontracten.

| Onderdeel | Voorlopige focus | Nog vast te stellen |
|---|---|---|
| Learning Engine | Leeractiviteiten starten en verbinden met bestaande leerowners | Exacte facade/contracten en grenzen |
| Interaction Engine | Generieke interactielaag voor de digitale wereld én leeractiviteiten | Precieze lifecycle, triggers, event-contracten en technische ownership |
| Story Engine | Verhaalstructuur en verhaalvoortgang | Story-objecten, state en relatie met World/Quest |
| Quest Engine | Missies en doelvoortgang | Objectives, prerequisites en completion contract |
| Game Engine | Bestaande games vanuit Deluxe-context starten en resultaten teruggeven | Exacte technische samenwerking met Learning Engine en runtimecontracten |
| Progress Engine | Brede ervaringsvoortgang bijhouden en inzichtelijk maken | Ervaringsstatus gebruiken zonder Quest-status over te nemen of academische leerprogress te dupliceren |
| Event Engine | Getypeerde communicatiefeiten tussen domeinen | Event-schema, dispatch en eventuele persistence |
| Experience Engine | Presentatieprofielen en voorkeuren | Profielmodel, selectie en opslag |
| Content System | Herbruikbare content- en activiteitendefinities ordenen en contextoverschrijdend hergebruik ondersteunen | Technische relatie Content Definition, Activity Definition, Task Model/Instance en bestaande owners |
| World System | Worlds, locations, scenes, objects en environment | Model, runtime en scene state |
| Character System | Herbruikbare basis voor Paco en latere personages | Character profile, model, rigging, animation en audio |
| Authoring System | Editors voor het samenstellen van content en scènes | Welke editors eerst nodig zijn en wie ze gebruikt |
| PacoGO Design System | Gedeelde visuele taal en UI-bouwstenen | Relatie met bestaande design-system-primitieven |
| Data & Infrastructure | Opslag en technische aansluiting | Alleen concrete behoeften; geen speculatieve tabellen |

## 6. Vaste scheidingsgrenzen uit de bestaande Blueprint

- Learning progress (curriculum evidence, inference, mastery en next action) blijft bij de bestaande curriculum-engine.
- Experience progress (bijvoorbeeld bezochte scènes, storypositie en queststatus) is een ander domein en mag niet als academische beheersing worden geïnterpreteerd.
- Een Scene is een plaats/context; een Story is narratieve structuur; een Quest is een missie/objectievenstructuur.
- De Game Engine maakt geen tweede gamecatalogus.
- De Experience Engine verandert de presentatie, niet de leerinhoud, antwoordcorrectheid of masteryregels.
- Een adapter wordt alleen overwogen bij een bewezen contractmismatch, niet uit voorzorg.

## 7. Volgende uitwerking

PACOGO CORE en de verantwoordelijkheden van de Learning Engine, Interaction Engine, Story Engine, Quest Engine, Game Engine en Progress Engine zijn door de gebruiker akkoord bevonden.

De Learning Engine is vastgelegd als centrale verbinding tussen alle leeractiviteiten en de bestaande PacoGO-leerfunctionaliteit. De precieze technische contracten en relatie tussen Content, Activity en Task blijven open totdat de bestaande modellen zijn gecontroleerd.

De Story Engine (§9), Quest Engine (§10), Game Engine (§11), Progress Engine (§12), Event Engine (§13) en Experience Engine (§14) zijn door de gebruiker akkoord bevonden. Ga vervolgens verder met het volgende onderdeel van de architectuurboom. Werk steeds één onderdeel uit met doel, wel/niet-verantwoordelijkheden, bestaande canonieke owner, inputs, outputs, afhankelijkheden en testbare contracten. Markeer voorstellen als voorstel. Maak niets bindend zonder akkoord van de gebruiker.


## 8. Interaction Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische contracten en implementatievorm zijn nog niet vastgesteld.

### 8.1 Doel

De Interaction Engine is de generieke interactielaag van PacoGO Deluxe. Hij maakt herbruikbare interacties mogelijk in zowel de digitale wereld van Paco als binnen leeractiviteiten, ongeacht het schoolvak of de specifieke ervaring.

De Interaction Engine is dus niet uitsluitend bedoeld voor personages, scènes of objecten in de wereld. Ook een interactieve breukenopdracht — bijvoorbeeld een taart in gelijke stukken snijden — valt binnen dit uitgangspunt.

### 8.2 Wat de Interaction Engine doet

- Generieke interactiemechanieken beschikbaar maken die op verschillende plekken in PacoGO Deluxe gebruikt kunnen worden.
- Interacties verwerken zoals activeren/selecteren, aanraken, onderzoeken, slepen/neerzetten, oppakken/verzamelen, gebruiken/combineren, keuzes maken en gesprekken starten.
- Ook meer specifieke handelingen ondersteunen wanneer die als generieke interactie kunnen worden aangeboden, zoals een visuele snijbeweging bij een taartmodel.
- Het verloop van een interactie en de uitkomst ervan afhandelen en beschikbaar maken aan het onderdeel dat de interactie gebruikt.

### 8.3 Wat de Interaction Engine nadrukkelijk niet doet

- Zelf bepalen wat een interactie inhoudelijk betekent binnen een specifiek schoolvak of een specifieke opdracht.
- Zelf bepalen of een leerling een antwoord goed heeft of een leerdoel beheerst.
- Curriculumregels, evidence, inference, mastery of academische voortgang overnemen.
- De domeinregels van een specifiek spel, verhaal, Quest of leeractiviteit overnemen.
- Een tweede leer-, content-, game- of curriculumregistratie introduceren.

### 8.4 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Interaction Engine | De generieke handeling en het interactieverloop verwerken en de uitkomst beschikbaar maken |
| Learning Engine | De interactie verbinden met de juiste bestaande leeractiviteit en leerfunctionaliteit |
| Betreffende leeractiviteit / bestaande leerowner | De vakspecifieke betekenis en inhoudelijke juistheid bepalen |
| Bestaande Curriculum Engine | Curriculumrelevante observaties volgens de bestaande regels verwerken |

Voorbeeld: bij een breukenopdracht kan de Interaction Engine de snijhandeling op een taart verwerken. De breukenactiviteit bepaalt of de taart in vier gelijke delen is verdeeld. Curriculumrelevante observaties blijven via de bestaande curriculumvoorzieningen lopen.

### 8.5 Reikwijdte

Dezelfde generieke interactielaag kan worden gebruikt door onder meer:
- objecten, personages en scènes in de Deluxe-wereld;
- interactieve rekenopdrachten, zoals breuken visueel verdelen;
- andere interactieve leeractiviteiten, bijvoorbeeld slepen, ordenen, draaien of combineren.

Dit legt de brede verantwoordelijkheid vast, maar schrijft nog geen concrete lijst van verplichte interactietypen of implementatietechniek voor.

### 8.6 Bestaande owners en technische afbakening

De bestaande `src/components/design-system.js` bevat generieke UI-primitieven. Die zijn bouwstenen voor de interface, maar zijn niet vastgesteld als owner van de betekenis en afhandeling van generieke wereld- en leerinteracties.

Op basis van de huidige audit is geen bestaande generieke Interaction Engine-owner vastgesteld. De goedgekeurde verantwoordelijkheid beslist nog niet over een nieuwe fysieke module, map, API, event-schema of opslagmodel.

### 8.7 Open technische punten — nog geen besluit

De precieze interactie-lifecycle, het contract voor interactie-uitkomsten, de relatie met bestaande UI-primitieven en de aansluiting op de Learning Engine moeten in een volgende technische uitwerking worden onderzocht. Er worden nu geen nieuwe API's, event-payloads, databasestructuren of fysieke mappen vastgelegd.

### 8.8 Testbare contractrichtingen

- Dezelfde generieke interactiemechanieken kunnen door de wereld én door leeractiviteiten worden gebruikt.
- De Interaction Engine verwerkt de handeling, maar neemt de vakspecifieke beoordeling niet over.
- Een interactie-uitkomst kan door de juiste aanvragende owner worden geïnterpreteerd.
- Interacties veranderen niet zelfstandig curriculumstatus of mastery.
- Er wordt geen tweede bron van waarheid voor lessen, games, leerlingen of curriculum geïntroduceerd.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen code of tests toe.


## 9. Story Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische contracten en implementatievorm zijn nog niet vastgesteld.

### 9.1 Doel

De Story Engine is verantwoordelijk voor de narratieve structuur en de voortgang van het verhaal binnen PacoGO Deluxe. Hij beheert hoe een verhaal zich ontwikkelt, welke verhaalmomenten plaatsvinden en welke narratieve keuzes en gevolgen daarbij horen.

### 9.2 Wat de Story Engine doet

- Verhalen (Story) structureren en hun narratieve voortgang beheren.
- Hoofdstukken en verhaalsequenties (Chapter / Sequence) organiseren.
- Verhaalmomenten (Story Beat) beheren.
- Dialoogstappen en gespreksstructuur (Dialogue Node) beheren.
- Narratieve keuzes (Narrative Choice) aanbieden en verwerken.
- Verhaalvoorwaarden en narratieve gevolgen (Story Conditions & Consequences) toepassen.
- Een World-locatie of scène kunnen refereren zonder die locatie of scène zelf te bezitten.
- Een Quest of leeractiviteit kunnen starten/verzoeken via de daarvoor verantwoordelijke onderdelen, zonder hun werking over te nemen.

### 9.3 Wat de Story Engine nadrukkelijk niet doet

- Worlds, locaties, scènes, scene-entiteiten of objecten beheren; dat hoort bij het World System.
- Generieke handelingen en interactiemechanieken verwerken; dat hoort bij de Interaction Engine.
- Quest-definities, objectives of Quest-voortgang beheren; dat hoort bij de Quest Engine.
- Leeractiviteiten inhoudelijk uitvoeren of beoordelen; dat verloopt via de Learning Engine en de bestaande PacoGO-leerowners.
- Curriculumregels, evidence, inference, mastery of academische leerprogress bepalen; dat blijft bij de bestaande Curriculum Engine en services.
- Verhaalvoortgang gelijkstellen aan academische leerbeheersing.

### 9.4 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Story Engine | Verhaalstructuur, hoofdstukken/sequenties, verhaalmomenten, dialogen, narratieve keuzes en verhaalgevolgen |
| World System | Worlds, locaties, scènes en de omgeving waarin het verhaal zich afspeelt |
| Interaction Engine | Generieke interacties en handelingen verwerken |
| Quest Engine | Missies, objectives en Quest-voortgang beheren |
| Learning Engine | Een gevraagde leeractiviteit verbinden met de bestaande PacoGO-leerfunctionaliteit |
| Bestaande Curriculum Engine | Curriculumrelevante observaties, evidence, inference en mastery volgens bestaande regels verwerken |

Voorbeeld: tijdens een ruimtemissie kan het verhaal een ontmoeting en dialoog met een personage presenteren. De leerling kiest of hij helpt of eerst onderzoekt. De Story Engine verwerkt de narratieve keuze en het gevolg voor het verhaal. Het verhaal kan daarna een Quest of leeractiviteit aanvragen. De locatie zelf blijft eigendom van het World System; de Quest- en leerlogica blijven bij hun eigen onderdelen.

### 9.5 Voortgang en leerstatus

De positie in een verhaal en de gevolgen van narratieve keuzes behoren tot de ervaringsvoortgang. Ze zijn geen bewijs van academische beheersing en mogen de bestaande curriculumstatus of mastery niet zelfstandig wijzigen.

### 9.6 Bestaande owners en technische afbakening

In de huidige repository-audit is geen afzonderlijke bestaande Story Engine-owner vastgesteld. De Story Engine is daarom een verantwoordelijkheid in de goedgekeurde Deluxe-architectuur, maar dit besluit legt nog geen nieuwe fysieke map, module, service, API, event-schema, opslagmodel of database vast.

### 9.7 Open technische punten — nog geen besluit

De precieze technische relatie met World, Quest, Interaction en Learning Engine, de representatie van verhaalvoortgang en de manier waarop verhaalvoorwaarden en gevolgen worden geëvalueerd, moeten later worden uitgewerkt. Er worden in deze stap geen technische contracten of opslagstructuren verzonnen of vastgelegd.

### 9.8 Testbare contractrichtingen

- Verhaalstructuur en narratieve voortgang kunnen afzonderlijk worden beheerd.
- Een Story kan naar een World-locatie of scène verwijzen zonder die te beheren.
- Een Story kan een Quest of leeractiviteit aanvragen zonder de domeinlogica daarvan over te nemen.
- Narratieve keuzes en gevolgen beïnvloeden verhaalvoortgang, niet zelfstandig academische mastery.
- De Story Engine dupliceert geen World-, Interaction-, Quest-, Learning- of Curriculum-eigenaarschap.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen code of tests toe.


## 10. Quest Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische contracten en implementatievorm zijn nog niet vastgesteld.

### 10.1 Doel

De Quest Engine beheert missies (Quests) en de voortgang van de doelstellingen binnen die missies. Hij bepaalt op basis van de vastgelegde Quest-definities en voorwaarden welke missies en objectives beschikbaar, actief of voltooid zijn.

### 10.2 Wat de Quest Engine doet

- Quest-definities beheren.
- Objective-definities binnen een Quest beheren.
- Prerequisites (voorwaarden vooraf) vastleggen en toepassen.
- Activation Conditions (activeringsvoorwaarden) beheren.
- Completion Conditions (voltooiingsvoorwaarden) beheren.
- Verwijzingen naar beloningen (Reward References) beheren.
- De actuele Quest-status (Current Quest State) beheren.
- Waar nodig de Interaction Engine inschakelen voor generieke interacties.
- Waar nodig via de Learning Engine een bestaande PacoGO-leeractiviteit laten starten.
- Vaststellen of Quest-doelstellingen volgens hun eigen voorwaarden zijn afgerond.

### 10.3 Wat de Quest Engine nadrukkelijk niet doet

- Zelf leeractiviteiten of leertaken dupliceren.
- Zelf antwoorden op leeractiviteiten inhoudelijk beoordelen.
- Curriculumregels, evidence, inference, mastery of academische leerprogress bepalen; dit blijft bij de bestaande Curriculum Engine en services.
- Generieke interactiemechanieken uitvoeren; dat hoort bij de Interaction Engine.
- Verhaalstructuur, dialogen of narratieve keuzes beheren; dat hoort bij de Story Engine.
- Worlds, locaties, scènes of scene-objecten beheren; dat hoort bij het World System.
- Een tweede leerlingidentiteit of gamecatalogus introduceren.
- Quest-voltooiing gelijkstellen aan academische leerbeheersing.

### 10.4 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Quest Engine | Missies, objectives, voorwaarden, voltooiing, beloningsverwijzingen en Quest-status |
| Story Engine | Narratieve structuur, dialogen, verhaalkeuzes en verhaalgevolgen |
| World System | Worlds, locaties, scènes en de omgeving |
| Interaction Engine | Generieke handelingen en interactieverloop |
| Learning Engine | Een gevraagde leeractiviteit verbinden met bestaande PacoGO-leerfunctionaliteit |
| Bestaande leerowner | De leeractiviteit en inhoudelijke beoordeling uitvoeren |
| Bestaande Curriculum Engine | Curriculumrelevante observaties, evidence, inference en mastery volgens bestaande regels verwerken |
| Progress Engine | Ervaringsvoortgang; de precieze grens met Quest-status is nog open |

Voorbeeld: een Quest kan als doel hebben dat de leerling een rekenactiviteit voltooit om de energievoorziening van een ruimteschip te herstellen. De Quest Engine controleert of aan de Quest-voorwaarde voor dat doel is voldaan. De Learning Engine start de bestaande rekenactiviteit. De bestaande leer- en curriculumvoorzieningen blijven verantwoordelijk voor de inhoudelijke beoordeling en eventuele academische mastery.

### 10.5 Ervaringsvoortgang en academische voortgang

Quest- en objective-status behoren tot het ervaringsdomein en mogen niet worden geïnterpreteerd als academische leerbeheersing. Een voltooide Quest bewijst op zichzelf niet dat een leerling een vaardigheid beheerst.

### 10.6 Bestaande owners en technische afbakening

De repository bevat al `src/features/challenges/challenge-registry.js` als bestaande canonieke owner voor Challenge-definities. De precieze relatie tussen Challenges en Quests is nog niet onderzocht en besloten. Er wordt daarom nu niet besloten om deze registry samen te voegen, te vervangen, uit te breiden of ernaast een tweede registry te maken.

De Quest Engine is als verantwoordelijkheid goedgekeurd, maar dit besluit legt nog geen nieuwe fysieke module, map, service, API, event-schema, opslagmodel of database vast.

### 10.7 Open technische punten — nog geen besluit

1. **Quest Engine en Progress Engine:** de Blueprint noemt de actuele Quest-status als verantwoordelijkheid van de Quest Engine, terwijl de Progress Engine ook Quest- en objective-status onder ervaringsvoortgang noemt. De precieze grens tussen het beheren van Quest-domeinstatus en het verwerken/tonen van bredere ervaringsvoortgang moet later worden onderzocht en met de gebruiker worden besloten.
2. **Challenges en Quests:** de relatie met `src/features/challenges/challenge-registry.js` moet eerst in de bestaande code en documentatie worden onderzocht. Er is nog geen besluit over hergebruik, uitbreiding, samenvoeging of afzonderlijke definities.
3. De precieze representatie van Quest/objective-status, voorwaarden, beloningsverwijzingen en technische integratiecontracten blijft open.

Er worden in deze stap geen technische oplossingen, API's, event-payloads, databasestructuren of fysieke mappen verzonnen of vastgelegd.

### 10.8 Testbare contractrichtingen

- Quest-definities en objectives kunnen volgens hun voorwaarden worden geactiveerd en voltooid.
- Een Quest kan generieke interacties aanvragen via de Interaction Engine.
- Een Quest kan een leeractiviteit aanvragen via de Learning Engine en de bestaande PacoGO-leerfunctionaliteit.
- De Quest Engine dupliceert geen leertaken of inhoudelijke leerbeoordeling.
- Quest-voltooiing wijzigt niet zelfstandig academische mastery.
- Er wordt geen tweede Challenge-/Quest-registry geïntroduceerd voordat de bestaande Challenge-owner is onderzocht.
- De grens tussen Quest-status en bredere ervaringsvoortgang blijft expliciet testbaar zodra die technische grens later is besloten.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen code of tests toe.


## 11. Game Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische samenwerking met de Learning Engine en de runtimecontracten zijn nog niet vastgesteld.

### 11.1 Doel

De Game Engine verbindt bestaande PacoGO-spellen met de PacoGO Deluxe-ervaring. Daardoor kunnen spellen vanuit een wereld, verhaal of Quest worden gestart en kan het spelresultaat terugkeren naar de aanvragende ervaring.

### 11.2 Wat de Game Engine doet

- Een verzoek ontvangen om vanuit een Deluxe-context een bestaand spel te starten.
- Het gevraagde spel vinden via de bestaande canonieke gamecatalogus.
- De bestaande game-runtime laten starten.
- Het resultaat van de spelsessie ontvangen en teruggeven aan de aanvragende ervaring.
- De spelervaring verbinden met de context waaruit het spel is gestart, zonder de regels van het spel over te nemen.

### 11.3 Wat de Game Engine nadrukkelijk niet doet

- Een tweede gamecatalogus, parallelle game-ID-naamruimte of kopieën van bestaande game-definities introduceren.
- Unieke spelmechanieken, scoring, beurten of winvoorwaarden van bestaande spellen overnemen.
- De bestaande Practice-functionaliteit of vraagcyclus dupliceren.
- Zelf curriculumregels, evidence, inference, mastery of academische leerprogress bepalen.
- Quest-, Story- of World-logica overnemen.

### 11.4 Bestaande canonieke owners

| Verantwoordelijkheid | Bestaande owner |
|---|---|
| Canonieke gamecatalogus | `src/services/game-catalog.js` |
| Practice-facade en gedeelde vraagcyclus | `src/features/practice/` |
| Bestaande spelruntimes en unieke spelregels | De bestaande individuele game-implementaties |
| Bestaande gedeelde practice-game-shell | `src/features/practice/practice-game-template.js` — kandidaat voor hergebruik; adoptie en dekking moeten nog worden onderzocht |
| Curriculumuitvoering, evidence, inference en mastery | `pacogo-engine/` en bestaande services |

De bestaande `src/features/practice/practice-domain.js` importeert en exporteert uit de canonieke gamecatalogus; dit is geen tweede catalogus. De catalogus `src/services/game-catalog.js` blijft de enige canonieke gamecatalogus.

### 11.5 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Game Engine | Een bestaand spel vanuit Deluxe-context starten en het resultaat teruggeven |
| Learning Engine | De centrale verbinding voor leeractiviteiten en de bestaande PacoGO-leerfunctionaliteit |
| Gamecatalogus | Bestaande spellen vindbaar maken via `src/services/game-catalog.js` |
| Bestaande game-runtime | Unieke spelmechanieken, scoring, beurten en winvoorwaarden uitvoeren |
| Quest Engine | Bepalen welke rol het spelresultaat speelt bij Quest-doelen en -voorwaarden |
| Story Engine | Narratieve context en verhaalgevolgen beheren |
| World System | De wereld, locatie of scène waaruit het spel wordt gestart beheren |
| Bestaande Curriculum Engine | Curriculumrelevante observaties volgens bestaande regels verwerken |

### 11.6 Relatie met de Learning Engine

De Learning Engine is eerder goedgekeurd als centrale verbinding voor alle leeractiviteiten, waaronder spellen. De Game Engine richt zich op het verbinden van een bestaande spelsessie met de Deluxe-context en het teruggeven van het spelresultaat.

De precieze samenwerking en volgorde tussen Game Engine en Learning Engine is nog niet besloten. Er wordt niet stilzwijgend aangenomen dat de Game Engine buiten de Learning Engine om spellen start of leerresultaten verwerkt.

### 11.7 Open technische punten — nog geen besluit

1. Het exacte start- en resultaatcontract tussen Game Engine, Learning Engine en bestaande game-runtimes.
2. Of en hoe `src/features/practice/practice-game-template.js` door de Deluxe-spelstart wordt hergebruikt; de bestaande afnemers en dekking moeten eerst worden gecontroleerd.
3. Hoe een spelresultaat aan de startende Deluxe-context wordt teruggekoppeld zonder een tweede bron van waarheid te creëren.
4. Welke spelresultaten curriculumrelevante observaties bevatten en hoe die via de bestaande Learning- en Curriculum-owners worden verwerkt.

Er wordt nu geen nieuwe fysieke module, API, event-schema, opslagmodel of database vastgelegd.

### 11.8 Testbare contractrichtingen

- Een Deluxe-context kan een bestaand spel via de canonieke gamecatalogus opvragen.
- De bestaande game-runtime blijft eigenaar van spelmechanieken en spelregels.
- Het resultaat van een spelsessie kan naar de aanvragende Deluxe-context terugkeren.
- De Game Engine introduceert geen tweede gamecatalogus of parallelle game-ID-naamruimte.
- De samenwerking met de Learning Engine dupliceert geen Practice- of curriculumfunctionaliteit.
- Spelresultaten worden niet automatisch gelijkgesteld aan academische mastery.
- De gedeelde practice-game-shell wordt alleen hergebruikt wanneer de bestaande code-audit dat ondersteunt.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.


## 12. Progress Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 5 december 2026.** De precieze technische contracten, opslag en synchronisatie zijn nog niet vastgesteld.

### 12.1 Doel

De Progress Engine beheert en maakt de brede ervaringsvoortgang binnen PacoGO Deluxe inzichtelijk. Dit is nadrukkelijk iets anders dan academische leerprogress. De Progress Engine introduceert geen tweede algemeen leerlingvoortgangssysteem en neemt geen bestaande curriculumverantwoordelijkheid over.

### 12.2 Wat de Progress Engine doet

- Ervaringsvoortgang bijhouden, zoals bezochte scènes/locaties.
- Verzamelde objecten binnen de Deluxe-ervaring bijhouden.
- De positie binnen een verhaal als ervaringsvoortgang verwerken.
- Deelname aan spellen binnen de ervaring registreren.
- Ervaringsbeloningen en prestaties (achievements) binnen de Deluxe-context verwerken.
- Een samenhangend overzicht van deze ervaringsvoortgang beschikbaar maken.
- Waar relevant Quest-status betrekken in een breder overzicht van de ervaringsvoortgang, zonder eigenaar van die Quest-status te worden.

Deze voorbeelden sluiten aan op de afbakening van experience progress in de bestaande Technical Blueprint v0.1.

### 12.3 Wat de Progress Engine nadrukkelijk niet doet

- Academische leerprogress, curriculumontwikkeling, evidence, inference, mastery of next learning action beheren of berekenen; dit blijft bij `pacogo-engine/` en de bestaande services.
- Een tweede leerlingidentiteit, leerlingregistratie of algemeen leerlingvoortgangssysteem introduceren.
- Quest-definities, objective-definities, voorwaarden of de actuele Quest/objective-status beheren; dit blijft bij de Quest Engine.
- Zelf bepalen of een leeractiviteit inhoudelijk correct is of een leerling een vaardigheid beheerst.
- Story-, Game-, World- of Interaction-domeinregels overnemen.
- Ervaringsbeloningen, achievements, spelresultaten of Quest-voltooiing interpreteren als bewijs van academische beheersing.

### 12.4 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Progress Engine | Brede ervaringsvoortgang verzamelen, bijhouden en inzichtelijk maken |
| Quest Engine | Quest-definities, objectives, voorwaarden en actuele Quest/objective-status beheren |
| Story Engine | Verhaalstructuur en narratieve positie/voortgang beheren |
| Game Engine en bestaande game-runtimes | Spelsessies en spelresultaten binnen hun bestaande verantwoordelijkheden afhandelen |
| World System | Worlds, locaties, scènes en objecten beheren |
| Bestaande Curriculum Engine | Academische leerprogress, curriculumobservaties, evidence, inference, mastery en next action volgens bestaande regels verwerken |
| PACOGO CORE / bestaande leerlingvoorzieningen | Bestaande leerlingidentiteit en registratie behouden |

### 12.5 Grens met Quest Engine

De Quest Engine blijft de enige eigenaar van de actuele Quest- en objective-status en van de voorwaarden waarmee die status verandert. De Progress Engine mag die status lezen of als gegeven betrekken bij een breder overzicht van ervaringsvoortgang, maar wordt niet de eigenaar die Quest-status definieert, beoordeelt of wijzigt.

Daarmee wordt de eerder opengehouden grens uit §10.7 verduidelijkt: Quest-domeinstatus hoort bij de Quest Engine; de Progress Engine is verantwoordelijk voor het bredere ervaringsvoortgangsoverzicht.

### 12.6 Grens met academische leerprogress

De Technical Blueprint v0.1 houdt learning progress en experience progress uitdrukkelijk gescheiden. Curriculum evidence, ontwikkeling/inference, mastery, next learning action en learner curriculum state blijven bij `pacogo-engine/` en bestaande persistence services.

Bezochte scènes, verzamelde objecten, verhaalpositie, Quest-status, deelname aan spellen, ervaringsbeloningen en achievements zijn ervaringsvoortgang. Ze vormen op zichzelf geen bewijs van een curriculumclaim en mogen de academische leerstatus niet wijzigen.

### 12.7 Bestaande owners en technische afbakening

De bestaande canonieke owner voor academische leerprogress blijft `pacogo-engine/` en de bestaande services. De Quest Engine blijft eigenaar van Quest/objective-status. De Story Engine, Game Engine en World System blijven eigenaar van hun eigen domeinfeiten.

In de huidige repository-audit is geen afzonderlijke bestaande Deluxe-owner voor de brede ervaringsvoortgang vastgesteld. Deze goedgekeurde verantwoordelijkheid beslist niet over een nieuwe fysieke module, API, event-schema, database, opslaglocatie of synchronisatiemechanisme. Er wordt geen nieuw algemeen leerlingvoortgangssysteem geïntroduceerd.

### 12.8 Open technische punten — nog geen besluit

- Welke bestaande ervaringsgegevens al worden bijgehouden en welke daarvan later door Progress Engine kunnen worden hergebruikt.
- Hoe ervaringsgegevens technisch worden aangeleverd door Story, Quest, Game en World.
- Of gegevens lokaal, persistent of op een andere bestaande manier worden bewaard en hoe eventuele synchronisatie werkt.
- Hoe een ervaringsvoortgangsoverzicht wordt samengesteld en gepresenteerd.

Deze punten worden pas onderzocht wanneer de technische uitwerking aan de beurt is. Er worden nu geen opslagkeuzes, nieuwe tabellen, API's of event-payloads vastgelegd.

### 12.9 Testbare contractrichtingen

- Ervaringsvoortgang blijft gescheiden van academische leerprogress.
- De Quest Engine blijft eigenaar van actuele Quest/objective-status.
- De Progress Engine kan Quest-status gebruiken voor een overzicht zonder deze status zelf te beheren of te wijzigen.
- Verhaalpositie, bezochte scènes, verzamelde objecten, speldeelname en ervaringsbeloningen worden niet als academische mastery geïnterpreteerd.
- De bestaande leerlingidentiteit en curriculumvoorzieningen blijven de enige canonieke owners voor hun domeinen.
- Er wordt geen tweede algemeen leerlingvoortgangssysteem geïntroduceerd.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.


## 13. Event Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 6 december 2026.** De precieze technische contracten, dispatch, aflevering en eventuele persistence zijn nog niet vastgesteld.

### 13.1 Doel

De Event Engine definieert de gedeelde, versieerbare gebeurteniscontracten waarmee afgebakende onderdelen van PacoGO Deluxe informatie met elkaar kunnen uitwisselen. Een event beschrijft een gebeurtenis die heeft plaatsgevonden; het is op zichzelf geen opdracht aan een ander onderdeel.

### 13.2 Wat de Event Engine doet

- Gedeelde, getypeerde gebeurteniscontracten tussen Deluxe-domeinen definiëren.
- Eventtypen en schemaversies herkenbaar vastleggen.
- Waar van toepassing contextuele gegevens in het contract ondersteunen, zoals een event-ID, actor/leerlingverwijzing, brononderdeel, tijdstip en verwijzing naar wereld-, scène-, verhaal-, Quest- of activiteitcontext.
- De contracten zo afbakenen dat producerende en consumerende onderdelen dezelfde betekenis en structuur kunnen hanteren.
- Gebeurtenissen beschikbaar maken voor onderdelen die zelf bepalen of en hoe die gebeurtenissen relevant zijn voor hun eigen domeinstatus.

De bestaande Technical Blueprint v0.1 noemt onder meer `scene.entered`, `object.inspected`, `interaction.completed`, `quest.activated`, `quest.objective.completed`, `activity.started`, `activity.completed`, `game.completed` en `story.choice.selected` als voorbeelden. Dit is geen definitieve of verplichte eventlijst.

### 13.3 Wat de Event Engine nadrukkelijk niet doet

- Zelf de domeinbetekenis of gevolgen van een gebeurtenis bepalen.
- Een event automatisch behandelen als opdracht of commando.
- Quest-, Story-, Game-, World-, Interaction-, Progress- of leerstatus van andere onderdelen beheren of wijzigen.
- De inhoudelijke juistheid van een leerantwoord bepalen of curriculumregels, evidence, inference, mastery of academische leerprogress overnemen.
- Een tweede leerlingregistratie, domeinregistry of algemene database introduceren.
- De eigen verantwoordelijkheden van producerende of consumerende onderdelen overnemen.

Een event is een communicatiefeit. Het ontvangende onderdeel beslist zelf of het event relevant is en welke domeinregels daarop van toepassing zijn.

### 13.4 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Event Engine | Gedeelde, getypeerde en versieerbare eventcontracten |
| Producerend domeinonderdeel | Vaststellen dat een gebeurtenis binnen het eigen domein heeft plaatsgevonden en de bijbehorende gebeurtenis beschikbaar maken |
| Consumerend domeinonderdeel | Bepalen of een ontvangen gebeurtenis relevant is en deze volgens de eigen domeinregels verwerken |
| Quest Engine | Eigen Quest- en objective-status beheren |
| Story Engine | Eigen narratieve structuur en verhaalvoortgang beheren |
| Interaction Engine | Generieke interactie en interactieverloop afhandelen |
| Learning Engine en bestaande PacoGO-leerowners | Leeractiviteiten en leerresultaten via de bestaande leerfunctionaliteit afhandelen |
| Progress Engine | Brede ervaringsvoortgang beheren zonder andere domeinstatus over te nemen |
| Bestaande Curriculum Engine | Curriculumrelevante observaties, evidence, inference en mastery volgens bestaande regels verwerken |

### 13.5 Bestaande owners en technische afbakening

De huidige repository-audit heeft geen bestaande afzonderlijke Event Engine-owner vastgesteld. De Event Engine is daarom een goedgekeurde architectuurverantwoordelijkheid, maar dit akkoord legt geen fysieke map, service, dispatcher, API, event-payload of opslagmodel vast.

De bestaande domeinowners blijven verantwoordelijk voor hun eigen feiten en status. De Event Engine definieert de gedeelde communicatiecontracten; zij wordt geen centrale eigenaar van alle domeinstatus.

### 13.6 Open technische punten — nog geen besluit

- De definitieve eventtypen, namen en payloadvelden.
- De precieze manier waarop events worden gepubliceerd en door andere onderdelen worden ontvangen.
- Of een centrale dispatcher nodig is en hoe die zich verhoudt tot bestaande applicatievoorzieningen.
- Hoe schemawijzigingen en compatibiliteit tussen eventversies worden beheerd.
- Of events tijdelijk of duurzaam worden opgeslagen.
- Eventuele retry-, foutafhandelings- en aflevergaranties.

Conform de Technical Blueprint v0.1 wordt in de eerste prototypefase geen globale eventdatabase geïntroduceerd. Persistence, retries en delivery guarantees blijven latere ontwerpbesluiten, afhankelijk van aangetoonde behoeften.

### 13.7 Testbare contractrichtingen

- Producerende en consumerende onderdelen hanteren dezelfde expliciete eventtypen en schemaversies.
- Een event beschrijft een gebeurtenis en wordt niet zonder domeinbesluit als automatische opdracht uitgevoerd.
- Een consumer verwerkt een event uitsluitend volgens de eigen domeinverantwoordelijkheid.
- Eventverwerking neemt geen Quest-, Story-, Game-, Progress-, Interaction- of curriculumstatus over.
- De bestaande leerlingidentiteit en bestaande curriculumvoorzieningen blijven canoniek.
- De eerste prototype-uitwerking introduceert geen globale eventdatabase of niet-onderbouwde opslaginfrastructuur.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.


## 14. Experience Engine — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 6 december 2026.** De precieze profielnamen, profielselectie, technische toepassing en opslag zijn nog niet vastgesteld.

### 14.1 Doel

De Experience Engine beheert presentatievoorkeuren en ervaringsconfiguratie voor PacoGO Deluxe. Het bepaalt hoe de ervaring wordt gepresenteerd en aanvoelt, niet wat de leerling leert of inhoudelijk kan.

### 14.2 Wat de Experience Engine doet

- Ervaringsprofielen en bijbehorende presentatievoorkeuren beheren.
- Visuele stijl en informatiedichtheid configureren.
- De gewenste zichtbaarheid/prominentie van Paco configureren.
- De intensiteit van animaties en verhaal-/avontuurbeleving configureren.
- De hoeveelheid spelachtige vormgeving configureren.
- De complexiteit van de interface configureren.
- De toon en presentatie van feedback configureren.
- De presentatie van voortgang en beloningen configureren.
- Een expliciet gekozen profiel toepassen en wisselen mogelijk maken zonder bestaande leer- of ervaringsgegevens te verliezen.

Deze scope volgt de bestaande Technical Blueprint v0.1, §4.10.

### 14.3 Wat de Experience Engine nadrukkelijk niet doet

- Een tweede leerlingidentiteit of leerlingregistratie introduceren.
- De identiteit, leeftijd, curriculumpositie, vaardigheid of het leervermogen van een leerling vaststellen.
- Op basis van een profiel leerinhoud, beschikbare leeractiviteiten of leerregels wijzigen of beperken.
- Antwoordcorrectheid, evidence-eisen, curriculumregels, inference of mastery veranderen.
- Lessen, leerresultaten, evidence, leerprogress of wereldstatus wissen of vervangen wanneer een profiel wordt gewijzigd.
- De bestaande gedeelde UI-bouwstenen overnemen of dupliceren.
- Domeinlogica van Story, Quest, Game, World, Interaction, Learning of Progress Engine overnemen.

### 14.4 Profielprincipes

- De voorkeur van de leerling is expliciet en kan worden gewijzigd.
- Leeftijd kan hoogstens een suggestie beïnvloeden, maar dwingt nooit een profielkeuze af.
- Een profielwissel mag geen lessen, voortgang, evidence of wereldstatus verliezen.
- Dezelfde activiteit en leerregels blijven beschikbaar in alle profielen.
- Een Experience Profile is een presentatieconfiguratie, geen leerlingidentiteit, curriculumlevel of inschatting van vaardigheid.

### 14.5 Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid |
|---|---|
| Experience Engine | Ervaringsprofielen en presentatievoorkeuren/configuratie beheren |
| Bestaand Design System (`src/components/design-system.js`) | Gedeelde UI-bouwstenen leveren |
| World Model | Wereld- en scène-inhoud en -structuur beheren |
| Story Engine | Narratieve structuur en verhaalvoortgang beheren |
| Progress Engine | Ervaringsvoortgang beheren en inzichtelijk maken |
| Learning Engine en bestaande leerowners | Leeractiviteiten en leerregels behouden |
| Bestaande Curriculum Engine (`pacogo-engine/` en services) | Curriculumregels, evidence, inference, mastery en academische leerprogress beheren |
| PACOGO CORE / bestaande leerlingvoorzieningen | Bestaande leerlingidentiteit en registratie behouden |

### 14.6 Bestaande owners en technische afbakening

De bestaande `src/components/design-system.js` bevat gedeelde UI-primitieven. Deze blijven bouwstenen; zij worden niet automatisch de owner van ervaringsprofielen of profielkeuze. De Experience Engine beheert de configuratie die de Deluxe-presentatie gebruikt.

De bestaande repository-audit heeft geen afzonderlijke bestaande Experience Engine-owner vastgesteld. Dit akkoord bepaalt geen nieuwe fysieke map, service, profielmodel, API, opslaglocatie of synchronisatiemechanisme.

### 14.7 Open technische punten — nog geen besluit

- Welke concrete ervaringsprofielen worden aangeboden en of leerlingen eigen profielen kunnen samenstellen.
- Of profielvoorkeuren per leerling, apparaat of op een andere bestaande manier worden bewaard.
- Hoe profielkeuze en profielwijziging technisch worden toegepast.
- Hoe de Experience Engine samenwerkt met het bestaande Design System en de bestaande pagina-/componentstructuur.
- Hoe profielinstellingen beschikbaar zijn voor World, Story, Learning en andere presentatieconsumenten.

De voorbeelden en categorieën uit de Blueprint zijn scopevoorbeelden, geen definitieve profielnamen of voorgedefinieerde profielcatalogus.

### 14.8 Testbare contractrichtingen

- Een Experience Profile bevat presentatievoorkeuren en geen leerlingidentiteit of vaardigheidsoordeel.
- De leerling kan een profiel expliciet kiezen en wijzigen.
- Een profielwissel wijzigt geen leerinhoud, activiteitbeschikbaarheid, antwoordcorrectheid, evidence-eisen of masteryregels.
- Dezelfde leeractiviteiten en leerregels blijven beschikbaar ongeacht het gekozen profiel.
- Een profielwissel veroorzaakt geen verlies van lessen, leerprogress, evidence of wereldstatus.
- Leeftijd dwingt geen profiel af.
- De Experience Engine hergebruikt bestaande UI-bouwstenen en introduceert geen tweede Design System.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.


## 15. Content System — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 6 december 2026.** De conceptuele verantwoordelijkheid en grenzen zijn vastgesteld; de precieze technische contracten, registratiestructuur en implementatievorm blijven open.

### 15.1 Doel

Het Content System ordent de herbruikbare content- en activiteitendefinities die PacoGO Deluxe vanuit verschillende ervaringen kan gebruiken. Het zorgt ervoor dat dezelfde onderliggende content of activiteit vanuit bijvoorbeeld een Lesson-, Story- of Quest-context kan worden aangeroepen, zonder afzonderlijke kopieën van die inhoud of activiteit te maken.

Het Content System is een functionele verantwoordelijkheid binnen de goedgekeurde architectuurboom. Dit akkoord besluit niet tot een nieuwe fysieke module, centrale database, universele registry of monolithisch contentsysteem.

### 15.2 Conceptuele scheiding

De volgende begrippen blijven onderscheiden:

| Begrip | Betekenis | Canonieke verantwoordelijkheid |
|---|---|---|
| Content Definition | Wat de inhoud is, bijvoorbeeld een vraag, antwoord, tekst, afbeelding of uitleg | De bestaande domeinowner van die inhoud |
| Activity Definition | Wat de leerling met de inhoud doet en welke activiteit wordt uitgevoerd | Learning-domein en de betreffende bestaande activiteit-/runtime-owner |
| Task Model | De curriculumtaak en de relatie met skill, development, claim en beoogde evidence | Bestaande Curriculum Engine |
| Task Instance | Een concrete uitvoering/instantie van een curriculumtaak | Bestaande Curriculum Engine en bijbehorende runtimecontracten |
| Interaction | De generieke handeling en het interactieverloop | Interaction Engine |
| Presentation / Context | Hoe en vanuit welke ervaring de inhoud of activiteit wordt aangeboden | De betreffende Experience-, Story-, Quest- of andere presentatie-owner |

Deze scheiding is conceptueel vastgesteld. Zij definieert nog geen nieuw technisch objectmodel, API, event-payload of opslagstructuur.

### 15.3 Wat het Content System doet

- De samenhang tussen herbruikbare Content Definitions en Activity Definitions bewaken.
- Contextoverschrijdend hergebruik van dezelfde content of activiteit ondersteunen.
- Duidelijk houden welke bestaande domeinowner de inhoud, activiteit of uitvoering beheert.
- De inhoudelijke activiteit onderscheiden van de curriculumtaak die eraan gekoppeld kan zijn.
- Voorkomen dat Lessons, Stories, Quests of andere ervaringen eigen kopieën van dezelfde onderliggende content of activiteit gaan beheren.
- De bestaande stabiele PacoGO-oefenidentiteit en het bouwprotocol als uitgangspunt respecteren wanneer het om oefeningen gaat.

### 15.4 Wat het Content System nadrukkelijk niet doet

- Een tweede Lessons-, Questions & Answers-, Flashcards-, Tests-, Practice- of Game-systeem introduceren.
- De bestaande inhoudelijke owners vervangen of hun inhoud dupliceren.
- Zelf curriculumdoelen, Skills, Developments, Claims, Task Models, Task Instances, Evidence, Inference of Mastery beheren.
- De Learning Engine, Interaction Engine, Story Engine, Quest Engine, Game Engine of Experience Engine overnemen.
- Verhaalstructuur, dialogen, Quest-objectives, spelregels of generieke interactiemechanieken beheren.
- Alle bestaande inhoud vooraf omzetten naar één nieuw universeel formaat.
- Zonder aangetoonde noodzaak een centrale database, registry, API of fysieke module introduceren.

### 15.5 Bestaande canonieke owners

| Inhoud / verantwoordelijkheid | Bestaande owner |
|---|---|
| Lessen, lesvragen, antwoorden en lesworkflows | `src/features/lessons/` |
| Practice-facade, vraagcyclus en bestaande oefenruntimes | `src/features/practice/` |
| Learning Material-elementen en leerstofkaarten | `src/features/learning-material/`, `src/services/learning-content-service.js` en bestaande learning-topic-services |
| Canonieke gamecatalogus | `src/services/game-catalog.js` |
| Bestaande Challenges | `src/features/challenges/challenge-registry.js` |
| Curriculumtaken, Task Models/Instances en curriculumuitvoering | `pacogo-engine/` en bestaande curriculumservices |
| Verhaalinhoud, dialogen en narratieve structuur | Story Engine-verantwoordelijkheid |
| Quest-definities en objectives | Quest Engine-verantwoordelijkheid |
| Generieke interacties | Interaction Engine-verantwoordelijkheid |
| Presentatie en contextuele vormgeving | De betreffende Experience-/domeinowner |

Deze owners blijven leidend. De tabel introduceert geen nieuwe technische eigenaar en beslist niet dat alle genoemde domeinen één fysieke registry moeten delen.

### 15.6 Hergebruik vanuit meerdere contexten

Dezelfde Content Definition of Activity Definition mag vanuit meerdere contexten worden gebruikt, waaronder:

- Lesson-context: de activiteit wordt aangeboden als onderdeel van een gewone les of oefenroute.
- Story-context: de activiteit wordt ingebed in een narratieve situatie.
- Quest-context: de activiteit wordt ingezet als onderdeel van een missie of objective.

De context mag eigen framing, introductie, instructie, presentatie en gevolgen toevoegen. De onderliggende content, activiteit en eventuele curriculumtaak worden niet als onafhankelijke kopieën geforkt.

De aanroepende context blijft eigenaar van haar eigen voortgang:
- Story Engine beheert verhaalstructuur en verhaalvoortgang.
- Quest Engine beheert Quest-definities, objectives en Quest-status.
- De bestaande leerowner voert de activiteit uit en verzorgt de inhoudelijke beoordeling.
- De bestaande Curriculum Engine verwerkt curriculumrelevante observaties volgens de bestaande regels.

Niet iedere dialoog, verhaalelement of wereldinteractie is automatisch een leeractiviteit of curriculumtaak.

### 15.7 Stabiele oefenidentiteit

Het bestaande `docs/curriculum/PacoGO_Exercise_Build_Protocol_v0.1.md` vereist voor PacoGO-oefeningen een stabiele, domeinoverstijgende PacoGO-oefen-ID. Die ID is onafhankelijk van kerndoel, tussendoel, skill, groep, oefentype en Learning Interface. Curriculumrelaties kunnen veranderen zonder dat de stabiele oefenidentiteit verandert.

Deze bestaande protocolregel blijft leidend. Dit besluit bepaalt niet hoe de ID technisch wordt gegenereerd, waar deze wordt geregistreerd of hoe zij precies correspondeert met een toekomstige Activity Definition.

### 15.8 Open technische punten — nog geen besluit

1. De precieze technische relatie tussen Content Definition, Activity Definition, Task Model en Task Instance.
2. Hoe de bestaande stabiele PacoGO-oefen-ID wordt verbonden met een Activity Definition, zonder een tweede ID- of registry-systeem te introduceren.
3. Welke bestaande centrale registratiestructuren en modellen hiervoor daadwerkelijk herbruikbaar zijn.
4. Hoe verwijzingen tussen content, activiteit en curriculumtaak technisch worden vastgelegd.
5. Welke minimale uitbreiding eventueel nodig is voor starten vanuit Lesson-, Story- en Quest-contexten.
6. Hoe resultaten terugkeren naar de aanvragende context via de goedgekeurde Learning Engine-verantwoordelijkheid.

Deze punten vereisen eerst een gerichte controle van de bestaande code en contracten. Er wordt nu geen nieuw datamodel, API-contract, event-schema, fysieke module, database of migratie besloten.

### 15.9 Testbare contractrichtingen

- Dezelfde onderliggende Content Definition of Activity Definition kan vanuit meerdere contexten worden gebruikt zonder inhoudelijke kopieën te creëren.
- Een context kan eigen presentatie en framing toevoegen zonder de canonieke inhoud of activiteit te wijzigen.
- Bestaande les-, practice-, learning-material-, game- en curriculumowners blijven canoniek.
- Een Activity Definition wordt niet gelijkgesteld aan een curriculum Task Model of Task Instance.
- Curriculumrelevante observaties en mastery blijven uitsluitend via de bestaande Curriculum Engine lopen.
- Story- en Quest-voortgang blijven bij hun eigen domeinowners.
- Een bestaande stabiele PacoGO-oefen-ID blijft onafhankelijk van curriculumdoelen, skill, groep, oefentype en Learning Interface.
- Er wordt geen universele registry, tweede bron van waarheid of nieuwe opslaglaag geïntroduceerd zonder afzonderlijk onderzoek en akkoord.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.

## 16. World System — verantwoordelijkheid vastgesteld

**Status: door gebruiker akkoord op 6 december 2026.** De functionele verantwoordelijkheid en domeingrenzen zijn vastgesteld. De technische modellen, runtime, rendering, opslag en scene-state-contracten blijven open.

### 16.1 Doel

Het World System beheert de structuur, ruimtelijke organisatie en presentatie van de digitale werelden van PacoGO Deluxe. Het omvat Worlds, Locations, Scenes, Scene Objects en Environment. Het kan scènes op basis van definities en beschikbare ervaringsstatus laten laden en weergeven.

Het World System is een functionele verantwoordelijkheid binnen de goedgekeurde architectuurboom. Dit akkoord besluit niet tot een nieuwe fysieke module, renderer, framework, database of opslagstructuur.

### 16.2 Wat het World System doet

- De structuur van Worlds en de daarin opgenomen Locations organiseren.
- Scenes binnen locaties beschrijven en beheren als afzonderlijke omgevingen.
- Vastleggen welke scene-elementen en objecten in een scène aanwezig zijn.
- De omgevingscontext van een scène verzorgen.
- Scènes op basis van definities laten laden, betreden, verlaten en weergeven.
- De beschikbare ervaringsstatus gebruiken om de juiste scènepresentatie te tonen.
- Verwijzingen naar personages, content en interacties in een scène ondersteunen, zonder de domeinlogica van die onderdelen over te nemen.

### 16.3 Wat het World System nadrukkelijk niet doet

- Verhaalstructuur, dialogen of verhaalvoortgang beheren; dit blijft bij de Story Engine.
- Missies, Quest-objectives of Quest-status beheren; dit blijft bij de Quest Engine.
- Generieke interactiemechanieken uitvoeren; dit blijft bij de Interaction Engine.
- Karakterprofielen, karaktergedrag, rigging, animaties of karakteraudio beheren; dit blijft bij het Character System.
- Leeractiviteiten uitvoeren of inhoudelijk beoordelen; dit blijft bij de bestaande leerowners en de Learning Engine-verantwoordelijkheid.
- Curriculumdoelen, evidence, inference, mastery of academische leerprogress berekenen; dit blijft bij `pacogo-engine/` en bestaande services.
- Brede ervaringsvoortgang of Quest-status als eigen bron van waarheid beheren; dit blijft bij de Progress Engine respectievelijk Quest Engine.
- Een specifieke renderingbibliotheek, fysiek repositorium, database of persistent opslagmodel voorschrijven.

### 16.4 Conceptuele onderdelen

| Begrip | Betekenis | Verantwoordelijkheid |
|---|---|---|
| World | Een grotere digitale wereld die locaties groepeert | World System |
| Location | Een plaats of gebied binnen een World | World System |
| Scene | Een afzonderlijke omgeving/context binnen een Location | World System |
| Scene Object / Element | Een object of element dat in een Scene aanwezig is | World System beheert aanwezigheid en plaatsing; eigen gedrag/interactie blijft bij de betreffende owner |
| Environment | De omgevingscontext en visuele/ruimtelijke kenmerken van een Scene | World System |
| Interaction | Een generieke handeling met een object of element | Interaction Engine |
| Character | Een personage dat in een Scene kan voorkomen | Character System |
| Story Context | Narratieve betekenis en verhaalpositie van een Scene | Story Engine |
| Quest Context | Missie- en objectivebetekenis van een Scene | Quest Engine |

Deze tabel legt conceptuele eigenaarschap vast en is geen technisch datamodel of schema.

### 16.5 Bestaande canonieke owners en huidige repositorybevindingen

| Onderdeel | Bestaande owner / bevinding |
|---|---|
| Generieke applicatieruntime en routing | `src/core/` |
| Generieke UI-primitieven | `src/components/design-system.js` |
| Generieke pagina-shell | `src/components/page-template.js`; dit is geen World- of Scene-runtime |
| Generieke interacties | Interaction Engine-verantwoordelijkheid; bestaande interactiecontracten in `pacogo-engine/` zijn leerinterfacegericht en bewijzen geen algemene scene-runtime |
| Leerinterface-renderers | Bestaande onderdelen in `pacogo-engine/`, waaronder getallenlijn-, hoeveelheid- en breukrepresentaties; deze zijn geen algemene wereldrenderer |
| Worlds, Locations en Scenes | Tijdens de repository-audit is geen afzonderlijke bestaande World-, Location- of Scene-owner vastgesteld |
| Scene-objecten en omgeving | Tijdens de repository-audit is geen generiek World-object- of Environment-model vastgesteld |
| Renderingtechnologie | Er is geen definitieve renderingbibliotheek gekozen; de bestaande SVG/DOM-renderers zijn geen bewijs van een algemene 2D/2.5D-world runtime |

De huidige codebevindingen zijn een repository-audit op de DEV-branch en geen besluit om bestaande UI- of leerinterfacecode te vervangen.

### 16.6 Inputs en outputs — functionele afbakening

| Inputs | Outputs |
|---|---|
| World-, Location- en Scene-definities | Beschikbare wereld-, locatie- en scènebeschrijvingen |
| Verzoek om een scène te openen of te verlaten | Geladen, betreden of verlaten scène |
| Referenties naar scene-objecten, personages en content | Scène met de bijbehorende elementen |
| Beschikbare ervarings- en contextstatus | Scènepresentatie die bij die status past |
| Scene lifecycle-verzoeken | Resultaten/feiten over de scene lifecycle |

Dit zijn functionele beschrijvingen, geen vastgesteld technisch API- of eventcontract.

### 16.7 Afhankelijkheden en domeingrenzen

- PACOGO CORE levert de bestaande applicatie- en leerlingcontext.
- Interaction Engine verwerkt generieke interacties met scene-elementen.
- Character System levert personages die in scènes kunnen voorkomen.
- Story Engine kan scènes gebruiken als narratieve context en blijft eigenaar van verhaalstructuur en verhaalvoortgang.
- Quest Engine kan scènes gebruiken als missiecontext en blijft eigenaar van Quest-definities, objectives en Quest-status.
- Progress Engine kan ervaringsfeiten over bezochte scènes of locaties gebruiken, maar neemt scene- of Quest-beheer niet over.
- Content System ondersteunt verwijzingen naar herbruikbare content en activiteiten; de scène wordt geen kopie-eigenaar van die inhoud.
- Experience Engine kan presentatievoorkeuren leveren; die voorkeuren veranderen geen wereldinhoud, leerregels of mastery.

### 16.8 Testbare contractrichtingen

- Een World kan meerdere Locations bevatten en een Location kan meerdere Scenes bevatten.
- Een Scene kan op basis van een definitie worden geladen, zonder als een eenmalige pagina hard gecodeerd te zijn.
- Scene Objects kunnen aanwezig zijn in een Scene zonder dat het World System hun generieke interactielogica overneemt.
- Interacties met Scene Objects verlopen via de Interaction Engine.
- Story- en Quest-contexten kunnen naar Scenes verwijzen zonder Scene-eigenaarschap over te nemen.
- Personages worden vanuit het Character System betrokken; het World System dupliceert geen karakterprofielen of animatielogica.
- Een scène kan op basis van beschikbare ervaringsstatus anders worden weergegeven zonder zelf de eigenaar van Story-, Quest- of Progress-status te worden.
- Het World System introduceert geen curriculum-, evidence- of masterylogica.
- De functionele verantwoordelijkheid blijft onafhankelijk van een nog te kiezen renderingbibliotheek.

Dit zijn acceptatierichtingen voor latere technische uitwerking; deze documentatiestap voegt geen applicatiecode of tests toe.

### 16.9 Open technische punten — nog geen besluit

1. De precieze structuur en relatie tussen World Definition, Location Definition en Scene Definition.
2. De manier waarop Scene Objects ruimtelijk worden beschreven en gepositioneerd.
3. De definitie en samenstelling van Environment.
4. Hoe de scènepresentatie wordt opgebouwd uit World-, Story-, Quest-, Character- en Experience-context.
5. De lifecycle en overgang tussen scènes.
6. Welke scene-/wereldstatus tijdelijk is en welke eventueel persistent moet worden opgeslagen.
7. De renderingtechnologie en de benodigde 2D/2.5D-capaciteiten.
8. De relatie tussen scènebeschrijvingen, eventuele authoringtools en de bestaande PacoGO-runtime.

Deze punten vereisen afzonderlijk onderzoek en overleg. Er is geen datamodel, API, event-schema, renderer, framework, fysieke module, opslagmodel, database of migratie besloten.

