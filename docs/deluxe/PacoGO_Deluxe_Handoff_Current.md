# PacoGO Deluxe — Current Handoff

**Datum:** 6 december 2026  
**Repository:** `huisartslasten/PAB`  
**DEV-branch:** `refactor/professional-v1`  
**LIVE:** `main` — niet aanraken.

## 1. Lees dit eerst

Deze handoff is het startpunt voor iedere volgende PacoGO Deluxe-chat. Begin niet opnieuw met brainstormen en verander geen eerder goedgekeurde besluiten op eigen initiatief.

Lees in deze volgorde:
1. Dit Current Handoff.
2. `docs/deluxe/00_MASTERPLAN.md`.
3. `docs/deluxe/01_ARCHITECTURE.md`.
4. `docs/deluxe/02_RESPONSIBILITIES.md`.
5. Relevante overige documenten uit `docs/deluxe/`.
6. `docs/deluxe/PacoGO_Deluxe_Blueprint_v0.1.md` voor de bestaande technische repo-audit en architectuurbaseline.

## 2. Verplichte repo-check vóór inhoudelijk of technisch werk

Controleer bij aanvang van iedere nieuwe chat opnieuw:
- dat repository `huisartslasten/PAB` wordt gebruikt;
- dat branch `refactor/professional-v1` bestaat en de actieve DEV-basis is;
- de actuele HEAD/commit SHA;
- de werkboom/Git-status en eventuele bestaande wijzigingen;
- relevante documentatie en bestanden;
- de actuele relevante CI-/regressiestatus.

De SHA uit een vorige handoff is uitsluitend een historische referentie. Controleer altijd de actuele HEAD. Als de repo niet kan worden gecontroleerd, doe geen wijzigingen en meld de beperking.

## 3. Harde projectregels

1. **LIVE nooit aanraken.** `main` is productie. Geen wijzigingen, experimenten, merges, resets of force-pushes als onderdeel van Deluxe-werk.
2. **Alle ontwikkeling op DEV.** Gebruik `refactor/professional-v1`.
3. **Groen is verplicht.** Relevante tests en regressies moeten werkelijk groen zijn voordat we verdergaan.
4. **Rood = STOP.** Eerst probleem isoleren, bewijs verzamelen en oorzaak vaststellen. Niet patchen op basis van symptomen. Daarna pas een gerichte oplossing bespreken en toepassen; vervolgens opnieuw testen.
5. **Geen verzonnen besluiten.** Geen architectuur, requirements, code, technologie of bestanden verzinnen. Onduidelijkheden en keuzes eerst aan de gebruiker voorleggen. Voorstellen zijn pas besluiten na akkoord.
6. **Geen grote sprongen.** Kleine, controleerbare stappen. Na iedere stap rapporteren wat is onderzocht, gewijzigd en getest.
7. **Geen onnodige databasewijzigingen.** Geen nieuw Supabase-project, geen schemawijziging of datamigratie zonder afzonderlijk ontwerp en expliciet akkoord.

## 4. Wat is vastgesteld?

- PacoGO Deluxe wordt een modulaire uitbreiding van PacoGO, geen vervanging.
- Leren blijft de hoofdzaak.
- Content, presentatie en engine-logica moeten gescheiden blijven.
- De conceptuele architectuurboom is door de gebruiker akkoord bevonden en staat in `01_ARCHITECTURE.md`.
- Bestaande PacoGO-owners blijven leidend waar ze de verantwoordelijkheid al bezitten.
- Het Character System wordt generiek opgezet zodat meerdere personages mogelijk zijn.
- Paco is het eerste personage.
- Milo is een mogelijke toekomstige hond/vriend; hij is nog niet ontworpen.
- De gebruiker wil eerst de structuur, daarna verantwoordelijkheden en daarna Paco ontwerpen.
- De verantwoordelijkheid van PACOGO CORE is op 23 november 2026 expliciet door de gebruiker goedgekeurd en vastgelegd in `02_RESPONSIBILITIES.md`.
- De verantwoordelijkheid van de Interaction Engine is op 5 december 2026 expliciet door de gebruiker goedgekeurd en vastgelegd: generieke interacties in zowel de digitale wereld als leeractiviteiten, met vakspecifieke betekenis en beoordeling bij de betreffende leeractiviteit.
- De verantwoordelijkheid van de Progress Engine is op 5 december 2026 expliciet door de gebruiker goedgekeurd en vastgelegd: brede ervaringsvoortgang, gescheiden van academische leerprogress.
- De verantwoordelijkheid van de Event Engine is op 6 december 2026 expliciet door de gebruiker goedgekeurd: gedeelde, getypeerde en versieerbare eventcontracten; events zijn communicatiefeiten en geen automatische opdrachten.
- De verantwoordelijkheid van de Experience Engine is op 6 december 2026 expliciet door de gebruiker goedgekeurd: presentatievoorkeuren en ervaringsprofielen, zonder invloed op leerinhoud, leerregels of mastery.
- De verantwoordelijkheid van het Content System is op 6 december 2026 expliciet door de gebruiker goedgekeurd: herbruikbare Content Definitions en Activity Definitions ordenen en hergebruik vanuit meerdere contexten ondersteunen, met behoud van bestaande canonieke owners.
- De verantwoordelijkheid van het World System is op 6 december 2026 expliciet door de gebruiker goedgekeurd: Worlds, Locations, Scenes, Scene Objects en Environment structureren en scènes op basis van definities en beschikbare ervaringsstatus laten laden en weergeven. Generieke interacties blijven bij Interaction Engine; karaktergedrag bij Character System; Story- en Quest-logica bij hun eigen engines.
- De verantwoordelijkheid van de Learning Engine is op 5 december 2026 expliciet door de gebruiker goedgekeurd en vastgelegd in `02_RESPONSIBILITIES.md`.
- De verantwoordelijkheid van de Interaction Engine is op 5 december 2026 expliciet door de gebruiker goedgekeurd en vastgelegd in `02_RESPONSIBILITIES.md`: een generieke interactielaag voor zowel de digitale wereld als interactieve leeractiviteiten, met vakspecifieke beoordeling bij de betreffende leeractiviteit.
- De bestaande technische Blueprint v0.1 blijft behouden als gedetailleerde audit/baseline.

## 5. Wat is nog niet besloten of gebouwd?

- Definitieve modulegrenzen en verantwoordelijkheden.
- Definitieve fysieke repo-indeling van toekomstige Deluxe-code.
- Definitieve technologie voor 2D-rendering, interactie, rigging en animatie.
- Definitieve visuele stijl en technische opbouw van Paco.
- Character Editor, Scene Editor en andere authoringtools.
- Concrete persistente Deluxe-data of Supabase-schema.
- Implementatie van de nieuwe Deluxe-engines.

De genoemde technologieën Phaser, PixiJS, Construct 3, H5P, Genially, Ink en Twine zijn referenties/kandidaten uit eerdere research. Geen ervan is definitief gekozen.

## 6. Waar staan we?

- De repository-audit en technische Blueprint v0.1 bestonden al op de DEV-branch.
- De bestaande Deluxe-documentatie bevat de index, Masterplan, architectuurboom, verantwoordelijkhedenregister, Character System-richting, Design System-scope, technologiebesluitenregister, implementatieplan, changelog en deze handoff.
- Op 23 november 2026 is PACOGO CORE uitgewerkt en akkoord bevonden.
- Op 5 december 2026 is de Learning Engine uitgewerkt en akkoord bevonden als centrale verbinding voor alle leeractiviteiten, via de bestaande PacoGO-leerfunctionaliteit. De volledige afbakening staat in `02_RESPONSIBILITIES.md`; de beslissing staat in `07_CHANGELOG.md`.
- Op 5 december 2026 is ook de Interaction Engine goedgekeurd als generieke interactielaag voor zowel de digitale wereld als leeractiviteiten (bijvoorbeeld een taart snijden bij breuken). De generieke handeling hoort bij Interaction Engine; vakspecifieke betekenis en beoordeling blijven bij de betreffende leeractiviteit. De volledige afbakening staat in `02_RESPONSIBILITIES.md`.
- Op 5 december 2026 is de Story Engine goedgekeurd als eigenaar van narratieve structuur en verhaalvoortgang.
- Op 5 december 2026 is de Quest Engine goedgekeurd als eigenaar van missies en doelvoortgang. Een Quest kan de Interaction Engine en Learning Engine inschakelen, maar neemt hun verantwoordelijkheden niet over.
- Op 5 december 2026 is de Game Engine goedgekeurd als verbinding tussen bestaande PacoGO-spellen en de Deluxe-context. De bestaande `src/services/game-catalog.js` en individuele game-runtimes blijven canoniek; er komt geen tweede catalogus. De precieze samenwerking met de Learning Engine en de start-/resultaatcontracten blijven open.
- De conceptuele verantwoordelijkheid van het Content System is op 6 december 2026 goedgekeurd en vastgelegd in `02_RESPONSIBILITIES.md`. Content Definition, Activity Definition, Task Model/Instance, Interaction en Presentation/Context zijn conceptueel onderscheiden. De precieze technische contracten en registratiestructuur blijven open; controleer eerst bestaande les-, practice-, learning-material-, game- en curriculum-modellen. Verzin of implementeer hiervoor nog geen nieuw contract.
- De verantwoordelijkheid van het World System is op 6 december 2026 goedgekeurd en vastgelegd in `02_RESPONSIBILITIES.md` §16. Het beheert de structuur en presentatie van Worlds, Locations, Scenes, Scene Objects en Environment. Het is geen eigenaar van generieke interacties, karaktergedrag, Story-/Quest-logica of curriculumprogress. De repository-audit vond nog geen afzonderlijke bestaande World-/Scene-owner of generieke world runtime. Modellen, scene lifecycle/state, rendering, opslag en authoringrelatie blijven open.
- Dezelfde Content Definition of Activity Definition mag vanuit Lesson-, Story- en Quest-contexten worden hergebruikt. Contextuele framing en presentatie mogen verschillen; maak geen onafhankelijke kopieën van onderliggende content, activiteit of curriculumtaak.
- Het bestaande `docs/curriculum/PacoGO_Exercise_Build_Protocol_v0.1.md` blijft leidend voor de stabiele, domeinoverstijgende PacoGO-oefen-ID. De technische koppeling met Activity Definition is nog niet besloten.
- De technische invulling van ervaringsvoortgang (opslag, synchronisatie, aanlevering en aggregatie) is nog open; introduceer geen nieuwe opslag of algemeen leerlingvoortgangssysteem zonder afzonderlijk ontwerp en akkoord.
- Alleen documentatiebestanden zijn gewijzigd. Er is geen applicatiecode, database, Supabase-schema of LIVE-resource gewijzigd.
- Voor deze documentatiestap zijn geen tests of regressies uitgevoerd. Er wordt geen groene teststatus geclaimd.
- De grens tussen Quest Engine-status en Progress Engine-ervaringsvoortgang is vastgesteld: Quest Engine beheert de actuele Quest/objective-status; Progress Engine mag die status alleen gebruiken voor een breder overzicht. De relatie tussen Quests en de bestaande `src/features/challenges/challenge-registry.js` is nog niet onderzocht/besloten en mag niet stilzwijgend worden ingevuld.
- De Event Engine is goedgekeurd als eigenaar van gedeelde, getypeerde en versieerbare eventcontracten. Events zijn communicatiefeiten, geen automatische opdrachten; de afzonderlijke domeinonderdelen blijven eigenaar van hun eigen status en interpretatie. De concrete event-schema's, dispatch, opslag en aflevergaranties blijven open; in de eerste prototypefase komt geen globale eventdatabase.
- De technische opslag, synchronisatie, aanlevering en aggregatie van ervaringsvoortgang zijn nog niet besloten.
- De actuele branch-HEAD moet vóór verder technisch werk opnieuw worden gecontroleerd; gebruik geen SHA uit een eerdere handoff als actuele status.

## 7. Directe volgende stap

De Character System-onderzoeksfase is gestart. De volgende chat moet niet opnieuw beginnen met de eerdere engine-analyses of reeds behandelde algemene character-onderwerpen.

**Ga verder met de concrete AI-first productieonderzoekslijn voor Paco als humanoïde hond.** De ontwerpkeuze is gewijzigd: Paco is een antropomorf/humanoïde hondenpersonage dat rechtop op twee benen loopt. Hij heeft menselijke lichaamsoriëntatie en handelingen, gecombineerd met herkenbare hondenkenmerken. Een viervoetige basis is nadrukkelijk niet meer de gekozen richting. Onderzoek hoe we met AI en zelf te gebruiken software van één vast ontwerp naar een consistent, animeerbaar humanoïde karakter komen.

De volgende proof-of-concept moet aantonen:
1. één goedgekeurd karakterontwerp met consistente aanzichten;
2. omzetting naar afzonderlijke, bruikbare onderdelen of een gelijkwaardig animatiemodel;
3. rechtop lopen en rennen op twee benen;
4. zitten en gecontroleerd rechtop zitten/staan;
5. voorwerpen oppakken en vasthouden met voorpoten of bek;
6. kop, ogen, oren, mond en staart afzonderlijk laten reageren;
7. behoud van uiterlijk en proporties tussen poses, animaties en scènes;
8. een herbruikbare basis waarmee later Milo kan worden toegevoegd zonder het volledige systeem opnieuw te bouwen.

AI-first is verplicht als startaanpak: er is momenteel geen illustrator beschikbaar en een illustrator is geen voorwaarde om te beginnen. Externe hulp is uitsluitend een mogelijke terugvaloptie na concrete, gedocumenteerde pogingen met alternatieve AI-/softwareworkflows.

Vergelijk Rive, Spine en AI-ondersteunde afbeelding-naar-lagen/rigginghulpmiddelen op deze hond-specifieke proef. Controleer actuele mogelijkheden, licenties, kosten, exportformaten en webintegratie. Geen tool, rig, visuele stijl, 2D-/3D-aanpak of technische architectuur is definitief gekozen. Geen code, assets, dependencies of implementatie zonder afzonderlijk voorstel en akkoord.

Milo blijft inhoudelijk en visueel nog niet ontworpen. Onderzoek wel hoe een tweede personage later aan dezelfde herbruikbare basis kan worden toegevoegd, met behoud van een eigen identiteit.

De eerder goedgekeurde drie presentatieniveaus blijven leidend: uitgebreide verhaal scènes, lichte karakterinteracties tijdens leeractiviteiten en gewoon oefenen waarbij personages minimaal of niet aanwezig hoeven te zijn. De Character System-basis moet deze verschillende toepassingen ondersteunen zonder dat Paco telkens een ander uiterlijk krijgt.

Alleen documentatie is in deze fase gewijzigd. Er zijn geen tests/regressies uitgevoerd; claim geen groene status.

## 8. Communicatiestijl

De gebruiker wil concrete, kleine stappen en geen eindeloze analyse. Leg kort uit wat je gaat doen, voer alleen de afgesproken stap uit, rapporteer precies wat is gebeurd en houd deze handoff actueel.

**Hoofdregel: eerst begrijpen, dan bouwen. Nooit verder op een rode basis.**

### Aanvullende vastgestelde eisen (8 december 2026)

- **Paco is een humanoïde hond (antropomorf hondenpersonage).** Hij loopt en rent rechtop op twee benen. Zijn lichaamsbouw en bewegingsbasis zijn humanoïde, met behoud van zijn vaste hondenidentiteit en herkenbare hondenkenmerken. Hij kan zitten, staan, lopen, rennen, voorwerpen oppakken en vasthouden, communiceren en emoties uitbeelden. De oude keuze voor viervoetige voortbeweging is vervallen en mag niet meer als actuele eis worden gebruikt.
- **AI-first:** de gebruiker heeft momenteel geen illustrator. Begin met AI en zelf te gebruiken software; een illustrator is geen voorwaarde en alleen een mogelijke terugvaloptie als concrete proeven aantonen dat iets noodzakelijks niet haalbaar is.
- **Karakterconsistentie is een harde eis:** Paco en Milo moeten over scènes, poses, aanzichten en animaties herkenbaar hetzelfde blijven. Per personage is een vaste goedgekeurde visuele referentie nodig. Niet voor iedere scène een nieuw vrij gegenereerd karakterontwerp maken.
- Professionele antropomorfe dierenanimatie, waaronder PAW Patrol en Disney, is als referentie besproken voor de combinatie van dierlijke beweging en menselijke expressie/handelingen; geen stijl of bestaand personage kopiëren.
- Rive, Spine en AI-tools voor afbeelding-naar-lagen/rigging zijn kandidaten. Geen keuze is gemaakt en er is nog geen praktische proof-of-concept uitgevoerd.
- Volgende proef moet Paco als humanoïde hondenpersonage testen: rechtop lopen en rennen op twee benen, zitten, staan, voorwerpen hanteren, expressies en behoud van karakteridentiteit. Gebruik een humanoïde rig als uitgangspunt; geen viervoetige locomotion als basis.
- Deze chat heeft onderzoek en documentatie voorbereid; er zijn geen applicatiecode, character-assets, dependencies, database, Supabase-schema of LIVE-resources gewijzigd. Er zijn geen tests/regressies uitgevoerd en er wordt geen groene status geclaimd.


### Besluitwijziging Paco-character — 18 december 2026

- **Definitieve actuele richting: Paco is humanoid.** Paco is een antropomorf hondenpersonage met een humanoïde lichaamsbouw en rechtopstaande houding.
- **Paco loopt en rent op twee benen.** Dit is de gekozen standaardlocomotie.
- De eerdere documentatie waarin Paco als viervoetig personage werd beschreven, is verouderd en wordt door dit besluit vervangen.
- Ontwerp, model, rig, referentiebeelden, poses en animaties moeten voortaan op de humanoïde vorm worden gebaseerd. Niet terugvallen op een viervoetige hond of een hond die hoofdzakelijk op vier poten beweegt.
- Paco blijft duidelijk een hond; humanoid betekent niet dat hij een mens met alleen hondenoren/-kop is. Zijn goedgekeurde karakteridentiteit en herkenbare hondenkenmerken moeten behouden blijven.
