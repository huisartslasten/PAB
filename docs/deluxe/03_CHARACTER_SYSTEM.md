# PacoGO Deluxe — Character System v0.1

**Status:** conceptuele richting vastgesteld; character design en technische methode nog niet gekozen.  
**Eerste personage:** Paco.  
**Tweede personage in de karakterduo-visie:** Milo (verdere uitwerking nog open).

## 1. Doel

We bouwen niet alleen één Paco-avatar. We willen een generiek PacoGO Character System waarmee meerdere personages op een gedeelde technische basis kunnen bestaan.

Paco is het eerste personage dat we ontwerpen en uitwerken. Paco en Milo vormen in de verhaalvisie een duo van beste vrienden. Hun karakteridentiteiten zijn verschillend en moeten ook afzonderlijk herkenbaar worden uitgewerkt. Milo's uiterlijk, ras, precieze eigenschappen en animaties zijn nog niet ontworpen of vastgesteld.

## 2. Conceptuele onderdelen

De door de gebruiker goedgekeurde Character System-boom bevat:

- Character Profiles
  - Identity
  - Appearance
  - Personality
  - Attributes
- Character Models
  - Body
  - Head
  - Face
  - Eyes
  - Ears
  - Legs & Paws
  - Tail
- Character Rigging
  - Skeleton
  - Bones
  - Controls
- Animation Library
  - Idle
  - Walk
  - Run
  - Jump
  - Wave
  - Sit
  - Stand Up
  - Reactions
- Facial Expressions
  - Happy
  - Sad
  - Angry
  - Surprised
  - Thinking
- Character Behaviour
- Character Audio / Voice

Dit is een functionele indeling. Het is nog geen definitief technisch datamodel of asset-specificatie.

## 3. Paco als eerste character

De eerste ontwerpcyclus voor Paco moet onder andere aandacht besteden aan:
- herkenbaar definitief uiterlijk;
- lichaamsverhoudingen en volledig lichaam;
- hoofd, gezicht, ogen, oren, poten en staart;
- aanzichten en consistentie vanuit verschillende hoeken;
- natuurlijke bewegingen;
- gezichtsuitdrukkingen en reacties;
- bruikbaarheid in verschillende scènes en presentatievormen.

De gebruiker heeft specifiek genoemd: lopen, rennen, zwaaien en bewegingen van het hele lichaam. De boom noemt daarnaast onder meer idle, springen, zitten, opstaan en reacties.

## 4. Goedgekeurde karakterbasis: Paco en Milo

Paco en Milo zijn beste vrienden, maar hebben duidelijk verschillende persoonlijkheden. Dit is de eerste inhoudelijke karakterbasis; het is nog geen volledig karakterdossier of definitief ontwerp.

### Paco

- IJverig en vriendelijk.
- Vol passie om zijn droom waar te maken.
- Zijn gedrevenheid en passie horen herkenbaar bij zijn karakter.

### Milo

- Ondeugend en speels.
- Haalt graag grappen uit en doet soms expres iets verkeerd voor de grap.
- Veroorzaakt regelmatig chaotische situaties.
- Zijn grappen kunnen onbedoeld of bewust problemen veroorzaken die Paco en Milo vervolgens samen moeten oplossen.

### Hun vriendschap en gezamenlijke rol

- Paco en Milo zijn de beste vrienden.
- Als het erop aankomt, hebben ze het beste met elkaar voor.
- Samen willen ze de wereld beschermen.
- Hun verschillen vormen een bron voor humor, onverwachte situaties, uitdagingen en samenwerking.
- Geen van beiden is alleen een bijfiguur: ieder personage moet een eigen identiteit en een eigen bijdrage aan het verhaal hebben.

### Ontwerpregel

De gedeelde technische basis mag de individuele karakteridentiteit niet uitwissen of beperken. Persoonlijkheid moet later herkenbaar worden in gedrag, beweging, houding, gezichtsuitdrukkingen en — wanneer uitgewerkt — stemkarakter. De precieze invulling daarvan blijft open.

## 5. Herbruikbaarheid

- De gedeelde basis moet meerdere personages kunnen ondersteunen.
- Een Character Profile beschrijft een afzonderlijk personage.
- Paco en Milo krijgen ieder hun eigen identiteit en uiterlijk.
- Gedeelde animatiesystematiek betekent niet dat alle personages exact hetzelfde moeten bewegen.
- Het toevoegen van Milo mag geen herbouw van het volledige Character System vereisen.

De precieze mate waarin rigs, animaties, expressies en audio gedeeld kunnen worden, moet tijdens ontwerp en technisch onderzoek worden vastgesteld.

## 6. Verschillende presentatieniveaus

**Goedgekeurd ontwerpprincipe:** de visuele en interactieve uitgebreidheid van Paco en Milo is afhankelijk van de functie van de ervaring. Verhaalontwikkelingen mogen rijk en cinematografisch worden uitgewerkt; leeractiviteiten moeten vooral helder, snel en functioneel blijven.

Dit betekent dat PacoGO niet overal dezelfde animatiekwaliteit, hoeveelheid detail of aanwezigheid van personages nodig heeft. PacoGO blijft in de eerste plaats een leeromgeving. Verhalen en personages ondersteunen de leerervaring; ze mogen het oefenen niet onnodig vertragen of ingewikkelder maken.

Als praktisch uitgangspunt zijn drie presentatieniveaus te onderscheiden:

1. **Uitgebreide verhaal scènes**
   - Voor belangrijke verhaalontwikkelingen en scènes.
   - Paco en Milo kunnen volledig in beeld komen, bewegen, met elkaar interageren en dialogen voeren.
   - Uitgebreidere animaties, expressies, audio/voice en omgevingen zijn hier passend.

2. **Lichte karakterinteracties bij leeractiviteiten**
   - Een personage kan bijvoorbeeld een korte aanwijzing geven of op een antwoord reageren.
   - Een beperkte animatie, kleine expressie of korte audio-reactie kan voldoende zijn.
   - Geen uitgebreide scène is nodig wanneer die niets toevoegt aan het leren.

3. **Gewoon oefenen**
   - De oefening en de leerinhoud staan centraal.
   - Personages zijn optioneel en kunnen afwezig blijven of slechts minimaal zichtbaar zijn.
   - Snelheid, duidelijkheid en focus op de taak gaan voor visuele aankleding.

Deze drie niveaus zijn een functionele ontwerpindeling, geen vastgelegde technische modes, kwaliteitsnormen of verplichte UI-layouts. De concrete invulling kan per ervaring verschillen.

### Grens tussen Character System en Experience System

Het Character System blijft verantwoordelijk voor de identiteit en karaktergebonden mogelijkheden van Paco, Milo en eventuele latere personages. Het feit dat een personage in een verhaal uitgebreid of tijdens een oefening minimaal wordt getoond, verandert zijn karakteridentiteit niet.

De keuze hoe uitgebreid een ervaring wordt gepresenteerd raakt aan de presentatie- en ervaringsconfiguratie. De precieze verdeling van technische verantwoordelijkheid tussen Character System, Experience System en eventuele andere onderdelen moet nog worden getoetst aan de bestaande architectuur en verantwoordelijkhedendocumentatie. Met deze ontwerpregel wordt dus nog geen nieuw technisch contract of eigenaarschap besloten.

## 7. Technische opties — nog geen keuze

Mogelijke technieken zoals 2D-skeletal animation, vectoranimatie of andere character-animationmethoden zijn nog niet geselecteerd. Ook een specifieke tool of editor is nog niet gekozen.

Vergelijk opties pas nadat de gewenste karakterstijl, bewegingen, benodigde aanzichten, runtime-eisen en herbruikbaarheid duidelijk zijn. Geen tool installeren of architectuur vastleggen op basis van een aanname.

## 8. Ontwerpvolgorde

1. De Character System-verantwoordelijkheden en grenzen vaststellen.
2. De gewenste visuele richting voor Paco bepalen.
3. Paco's volledige karakterontwerp vaststellen.
4. Bewegingen en animatiebehoeften specificeren.
5. Technische animatiemethode en geschikte programma's onderzoeken.
6. Een herbruikbare character-basis ontwerpen.
7. Pas na akkoord een eerste Paco-implementatie plannen.

## 9. Buiten scope op dit moment

- Milo ontwerpen of uiterlijk invullen.
- Een definitieve stem kiezen.
- Een specifieke rigging- of animatietool selecteren.
- Een Character Editor bouwen.
- Character-assets of animaties produceren voordat de ontwerpafspraken duidelijk zijn.

## 10. Aanvullende karakter- en productie-eisen — 8 december 2026

### Paco is een humanoïde hond — actuele ontwerpkeuze

Paco is een antropomorf/humanoïde hondenpersonage. Hij heeft een humanoïde lichaamsbouw en beweegt rechtop op twee benen: **hij loopt en rent op twee benen**. De eerdere beschrijving waarin viervoetig lopen en rennen als natuurlijke basis werden genoemd, is vervallen.

Paco moet kunnen staan, lopen, rennen, zitten, voorwerpen oppakken en vasthouden, communiceren en emoties uitbeelden. Zijn ontwerp moet duidelijk herkenbaar een hond blijven; humanoid betekent niet een menselijk figuur met alleen een hondenkop of hondenoren. De vaste hondenidentiteit, kop, oren en andere goedgekeurde herkenningskenmerken blijven essentieel.

Model, rig, poses, referentiebeelden en animaties moeten deze humanoïde keuze volgen. Gebruik een humanoïde rig als uitgangspunt. Een viervoetige locomotion-basis is niet langer de gewenste richting.

### AI-first als productie-uitgangspunt

De gebruiker heeft expliciet aangegeven dat we met AI beginnen. Er is momenteel geen illustrator beschikbaar en een illustrator is geen voorwaarde om te starten. Ontwerpontwikkeling, karakterreferenties en het onderzoeken van de omzetting naar animatie moeten daarom eerst met AI en zelf te gebruiken software worden onderzocht.

Een illustrator of andere externe specialist is uitsluitend een mogelijke terugvaloptie als uit concrete proeven blijkt dat een noodzakelijk onderdeel met de beschikbare AI- en softwareworkflow niet voldoende kan worden gerealiseerd. Trek die conclusie niet op basis van één mislukte poging; onderzoek eerst alternatieve workflows.

### Karakterconsistentie is een harde kwaliteitseis

Paco en Milo moeten in alle scènes, houdingen, afbeeldingen en animaties herkenbaar hetzelfde personage blijven. Hun uiterlijk mag niet telkens enigszins veranderen. Na goedkeuring moet voor ieder personage een vaste visuele bron/referentie worden bijgehouden (onder andere model sheet, verhoudingen, kleuren en herkenbare kenmerken). Nieuwe scènes en poses moeten aan die referentie worden getoetst; niet telkens een nieuw, vrij gegenereerd ontwerp van het personage maken.

AI mag worden ingezet voor ontwerpvarianten en productiehulp, maar consistentie moet aantoonbaar worden gecontroleerd. De exacte workflow en hulpmiddelen zijn nog open.

### Professionele dierenanimatie als referentie

De gebruiker heeft gevraagd te kijken naar hoe professionele animatiestudio's antropomorfe dieren animeren, met PAW Patrol en Disney als voorbeelden. De relevante ontwerpuitgangspunten zijn: behoud van herkenbare dierlijke anatomie en viervoetige beweging, gecombineerd met menselijke expressie en handelingen. Dit is een onderzoeksreferentie, geen opdracht om een bestaande stijl of personage te kopiëren.


## 11. Besluitwijziging — humanoïde Paco (18 december 2026)

- Paco is humanoid: een antropomorf hondenpersonage met humanoïde lichaamsbouw.
- Hij loopt en rent rechtop op twee benen.
- Deze keuze vervangt de eerdere viervoetige ontwerpomschrijving uit §10.
- Alle toekomstige character sheets, modelbouw, rigging, poses en animaties moeten deze keuze volgen.
- Behoud Paco's herkenbare hondenidentiteit en vaste uiterlijke kenmerken; maak er geen generieke menselijke avatar met hondenaccessoires van.
