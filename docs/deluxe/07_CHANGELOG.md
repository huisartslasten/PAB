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
