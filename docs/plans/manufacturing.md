# Manufacturing: production chains, factories as station modules, construction

Plan for a feature track in Limit Theory Redux (`ltheory`). Status: **approved by the owner on 2026-12-16**, with
the decisions in §15. M1 (a content test) is PR #855. M2 and later steps change how the economy runs and go in
order, one PR each. Tracking issue: Limit-Theory-Redux/ltheory#851.

Sister plan: [big-ships.md](big-ships.md) (#848). Its Industry Ship and Constructor are the ships this plan gives
work to (§6, §7).

## 1. What the game has today

All paths are in `ltheory`, from `origin/main` at 8d40e255b.

### The chain

- **Recipes are Lua tables.** `Shared/Definitions/RecipeDefs.lua` holds 20 recipes: inputs, outputs, a duration,
  an optional `income` and an `optional` flag for sidelines.
- **Station kinds are Lua tables too.** `Shared/Definitions/StationEconomyDefs.lua` gives each of 11 kinds its
  recipes, credits, starting stock, `stockCapCycles` and a radius range.
- **Four tiers, one product.**

  | Tier | Station | Makes |
  |---|---|---|
  | Energy | Power Plant | energy cells (solar; thorium sideline) |
  | Refined | Refinery, Ore Works | iron, silicon, aluminum (copper and beryl sidelines) |
  | Worked | Foundry, Fabricator | steel, glassiron, transparent aluminum (scrap smelter) |
  | Parts | Parts Factory | ship computer, ship sensor, thruster |
  | Product | Shipyard | `ShipHull,Solo`, the only constructed product |
  | Sinks | Colony, Outpost | income (the economy's only new credits), rations |

- **Each stage pays about a fifth over its inputs** at the start prices, so a station that sells near the
  market price does not bleed credits.
- **Items** (`Shared/Definitions/ItemDefs.lua`) have a name, a mass and a start price. They have no volume. The
  Equipment group (computers, sensors, engines and weapons) and the Constructs group (six hull sizes and a small
  station) exist as items, but only the Solo hull and the three parts are ever made or used.

### Who decides what is built

- **`EconomyPlanner`** (`Modules/Spawning/Managers/EconomyPlanner.lua`) plans a system's stations at
  generation. The kinds come from constants in code (`CHAIN`, `TIERS`, `PRODUCERS`, `CONSUMERS`, `ORES`).
  - Rulesets supply only counts and chances (`Config/Gen/Rulesets/EconomyDefaults.lua`: factions, stations per
    faction, `productionTiers` as a 0.5 chance, ore fields). No ruleset overrides the defaults.
  - Recipes and station kinds never go through `RuleEvaluator`.
- **Ships come from the shipyard.** `SpawnerSystem:buyHull` takes one Solo hull from a shipyard's inventory
  whatever the kind's `hullCost` (big-ships G3 fixes this). Without a shipyard, a ship costs a fixed 4,000
  credits that leave the economy.
- **Projects** (`doc/script/projects.md`, `Shared/Definitions/ProjectDefs.lua`) already decompose goals:
  Supply, Acquire, BuildShip (order at a shipyard, or Supply its parts), Fleet, BattleGroup, Secure, Guard,
  Escort, Destroy, Recover and Explore. **There is no kind for building a station or a factory.**
- **Live station construction exists only as a shortcut.** The strategy layer's `expand` directive
  (`Modules/Strategy/Systems/LiveHistorySystem.lua:288`, `effect_expand`) withdraws 250,000 credits and spawns a
  station at once through `SpawnerSystem:spawnStation`. It picks the kind as `floor(year) % #kinds` of the kinds
  the faction already owns. No goods are used and nothing is seen being built.

### How production runs

- **`ProductionSystem`** runs every `PreSim`, once a frame, over every line of every entity with `Production`
  and `Inventory` (`Modules/Economy/Systems/ProductionSystem.lua:56`). A stocked line only adds to a timer, but
  the loop still visits it. The cost is the number of lines, every frame.
- **`MarketMakerSystem`** reposts each station's bids and asks every 6 s (jittered) and opens Supply projects
  when an input falls under a quarter of its target.
- **`JobBoardSystem`** gathers trades, haul contracts, mining, salvage and security work every 2 s, and
  `JobPlanner` scores them on a worker (`Shared/Economy/JobPlanner.lua`, kinds Sale, Trade, Mining, Patrol,
  Raid, Park, Salvage and Sweep).
- **Anything that bids gets deliveries.** A station that bids for an item already gets haulers, through the
  market spread and through the Supply project's haul fee. A construction site that bids would get them the same
  way, with no planner change (§7).

### The history

- **Coarse economy.** `Shared/History/Civ/MarketProcess.lua` tracks six goods per system (ore, metals, fuel,
  food, goods, arms) with stock, price and trade along links. `EconomyProcess` turns station counts into
  earnings and tax.
- **Investment costs credits only.** `InvestmentProcess` builds stations (`rates.stationCost`), fleets
  (`rates.hullCost`) and colonies from the treasury. A system rich in metals builds no faster than a barren one.
- **Stations are a count.** A holding has no idea of what kind of industry it has. The `Seeder` scales the
  planned chain by the held station count, so a history's industrial heartland and its backwater seed the same
  chain.

### The player

- **The player owns ships and can charter a faction.** The player cannot own, buy or build a station or a
  factory. `PlayerAssets` lists player-owned stations, but nothing creates one.
- **Projects and operations** (`PlayerContracts`, `PlayerOperations`) let the player post Supply, BuildShip and
  security work and chain it into runs. Supply is the only production-shaped action: pay haulers to feed someone
  else's station.
- **No docked screen is about production.**

### Related open work

- **#577 Modules (#579 data, #584 items, #585 blueprints)**: Ship modules as data, then as items made in the economy.
  PR #756 adds 14 module types and 42 designs (mass, volume, size, maker, revision, year), as TOML in
  `res/data/fitting/`; moving them to `Shared/Definitions` `*Defs` tables, like the rest of the game's content, is
  asked on the PR.
  Its review settled that **designs are world state, not rules** (IllustrisJack and Gemberkoekje on #756): makers
  bring out revisions, factions drift and extinct factions' designs survive only in wrecks, so a universe's designs
  are saved with it. Config keeps the rules (module types, slot rules); the file's designs become only the starting
  set a new game copies into its own **design registry**, which the save holds from then on (the saves step of
  #579). Generating designs per universe is to be its own issue. Modules have no price or recipe yet.
- **#585 Blueprints, eras, wrecks**: "The right to produce" follows a blueprint; restored wrecks grant none. The
  research loop is BFett's separate proposal.
- **#848 Big ships**: Industry Ship (on-board refining, G7) and Constructor (G10, "no station-building project exists
  yet").
- **#782 Colonies**: Colonies on planets are the income source and the main consumers.
- **#780 Interdependence**: Wear and repair would become a sink for parts. Ship wear is visual only for now.
- **`StationKit` (station generators)**: A station's look already follows its kind: reactor, tank cluster, smelter
  block.

### Where the chain is thin

1. **One product.** The whole chain ends in one Solo hull. Frigates and battleships cost 3 and 8 of the same hull.
2. **No intermediates worth trading.** Parts go straight into the hull. Nothing is made once and used by many
   recipes, so routes are few and the chain cannot branch.
3. **No modules, munitions or station parts** are manufactured. The Equipment items are price-tag only.
4. **Stations never grow.** A station's kind fixes its recipes forever; capacity grows only by spawning stations.
5. **Construction is invisible and free of goods.** `expand` spends credits and pops a station.
6. **The player has no production of their own.**
7. **The history's industry is credits.** Expansion and rebuilding do not depend on what a faction can make.
8. **The chain is code.** Recipes and station kinds are content tables in `Shared/Definitions`, but the planner's
   chain (`CHAIN`, `TIERS`, `PRODUCERS`, `CONSUMERS`) is constants in `EconomyPlanner`, not ruleset rules.

## 2. Research

### The old Limit Theory forums

From the archive at https://limit-theory-redux.github.io/forum-archive-public/ (searched with its page script).
These are input, not a spec: what follows takes the ideas and changes them where they did not hold up.

**Josh's dev logs**

- **[Josh] Monday, June 11, 2018 ([t/6528](https://limit-theory-redux.github.io/forum-archive-public/t/6528/))**:
  Factories make capital spending meaningful. An economy of "mine ice, sell to colonies" gives nothing to invest in; a
  multi-commodity chain does. Choose the asset whose flows reduce a system's total net-flow pressure most. A factory is
  its own source and sink; a mobile asset is a flow along an edge.
- **[Josh] Monday, May 21, 2018 ([t/6513](https://limit-theory-redux.github.io/forum-archive-public/t/6513/))**: Capital
  expenditure as "quantum" growth: build a tiny unit, measure the flow it attracts, grow it while it is used, let it die
  if not. A badly placed station is replaced by the next, better perturbation.
- **[Josh] Monday, April 30, 2018 ([t/6491](https://limit-theory-redux.github.io/forum-archive-public/t/6491/))**: The
  economy as a flow network: each node keeps net flow per good; good decisions push flows toward zero. Correct estimated
  flows with measured trade volume.
- **[Josh] Friday, April 20, 2018 ([t/6483](https://limit-theory-redux.github.io/forum-archive-public/t/6483/))**:
  Without history, AI economies oscillate ("mass migrations"). Fix with moving averages and a spread of agents on fast
  and slow time scales.
- **[Josh] Monday, November 6, 2017 ([t/6356](https://limit-theory-redux.github.io/forum-archive-public/t/6356/))**:
  Manufacturing is the perfect sparse logic: check inputs, take them, sleep for the job time, add outputs. Scheduled
  wake-ups cost nothing while asleep, so a million jobs are cheap.
- **Week of May 4, 2014 ([t/2876](https://limit-theory-redux.github.io/forum-archive-public/t/2876/))**: Research as
  physical goods: unique prototypes (tech nodes) make consumable blueprints, a licence for one run. Reverse engineering,
  blueprint theft, and prototype theft that cripples a faction's tech.
- **Week of June 22, 2014 ([t/3173](https://limit-theory-redux.github.io/forum-archive-public/t/3173/))**: Production on
  ships, which have no market: tasks wrapped as "buy inputs and" and "and sell outputs". Production, chip minting and
  research as AI-visible opportunities.
- **Week of March 16, 2014 ([t/2544](https://limit-theory-redux.github.io/forum-archive-public/t/2544/))**: Production
  and tech labs become volume allocated in a hull: a cubic metre of lab is a cubic metre less cargo.
- **Week of February 16, 2014 ([t/2268](https://limit-theory-redux.github.io/forum-archive-public/t/2268/))**:
  Construction by drones: place a holographic build site, assign construction drones, they ferry alloys from the hold
  and the site fills up ("Build Site: 0%").
- **Week of August 25, 2013 ([t/1395](https://limit-theory-redux.github.io/forum-archive-public/t/1395/))**: Stations
  are extensible: order modules and attach them for hardpoints, storage and docks. Modules are not individually
  destructible, so a station stays one entity.
- **Week of June 29, 2014 ([t/3197](https://limit-theory-redux.github.io/forum-archive-public/t/3197/))**: Colony
  production stays fixed by colony type; owning planets comes later.
- **Limit Theory Feature List ([t/6134](https://limit-theory-redux.github.io/forum-archive-public/t/6134/))**: Promised:
  player-owned and player-constructed stations, research, industrial production lines (parts, ammo, trade goods,
  refineries), player production chains through Projects.

**Community threads**

- **specialised production units and "tiered" materials
  ([t/1894](https://limit-theory-redux.github.io/forum-archive-public/t/1894/))**: One universal fabricator kills trade.
  Specialised units and tiered materials give a reason to trade.
- **Items require technologies instead of blueprints
  ([t/1204](https://limit-theory-redux.github.io/forum-archive-public/t/1204/))**: Josh's 2013 turn from blueprints to
  tech levels; players note blueprints only make sense for rare, high-end items.
- **A Reconstruction of Production Mechanics
  ([t/2926](https://limit-theory-redux.github.io/forum-archive-public/t/2926/))**: A community rework of the 2014
  prototype and blueprint system, keeping prototypes unique.
- **Research and prototypes ([t/2897](https://limit-theory-redux.github.io/forum-archive-public/t/2897/))**: Open
  questions on copying prototypes and researching huge objects.
- **Pipelines and Resource Allocation ([t/2238](https://limit-theory-redux.github.io/forum-archive-public/t/2238/))**:
  Detail without micromanagement: show and edit commodity streams as lines between stations.
- **Building things - Simulation vs. Arcade
  ([t/2949](https://limit-theory-redux.github.io/forum-archive-public/t/2949/))**: Production on a single ship strains
  belief; big things should take real time and real facilities.
- **Visible Construction of Capital Ships
  ([t/6440](https://limit-theory-redux.github.io/forum-archive-public/t/6440/))**: Large ships should be seen growing in
  open yards.
- **Catalytic Resource Cycles ([t/6524](https://limit-theory-redux.github.io/forum-archive-public/t/6524/))**: Closed
  loops where one reaction's product catalyses the next, with special outputs only cycles make.

**What to take, and what to change**

- **Take:** factories as station modules that grow (t/1395, t/6513); manufacturing as scheduled, sleeping jobs
  (t/6356); expansion chosen by flow pressure (t/6528, t/6491) smoothed with averages (t/6483); construction as
  a visible build site fed with real goods (t/2268, t/6440); specialised units so trade matters (t/1894).
- **Change:** Josh's consumable blueprint for every run (t/2876) taxes all production with research. Here,
  generic goods need no licence at all and only named designs (modules, hulls) do, through a durable licence
  (§5). Consumable licences and theft can come later with the research loop.
- **Change:** Josh's capex probed with real tiny stations. Here the probe is cheap and abstract: a planner reads
  the measured flows each strategy tick and grows a station by one module step, so no throwaway stations clutter
  space.
- **Change:** production on any ship (t/3173, t/2544). Here only industry ships carry production modules
  (big-ships G7), so a fighter does not become a factory.

### Prior art

- **X4: Foundations**
  - What it does: Stations are built of modules (production, storage, habitat, dock). Build storage receives wares;
    builder ships assemble. A station manager trades automatically. Workforce from habitats boosts output.
  - What to take: Factories as modules; a build site with its own storage fed by traders; a manager that runs a player
    station; NPC factions building from real wares.
  - What to avoid: Station planning as a chore; module layouts the player must design.
- **EVE Online**
  - What it does: Every ship is player-built. Originals (BPO) are researched for material and time efficiency; copies
    (BPC) have limited runs; invention for tier 2. Industry jobs run in facility slots, dearer in busy systems.
  - What to take: Durable originals vs limited-run copies as a later licence model; renting a slot at a facility; cost
    rising with local load.
  - What to avoid: Spreadsheet depth; research as a long timer with no play.
- **Factorio, Satisfactory**
  - What it does: Throughput ratios, a few hub intermediates (gears, circuits) used everywhere; Satisfactory finds
    alternate recipes by exploring.
  - What to take: Hub intermediates that make chains branch; alternate recipes as data, chosen by faction or found in
    the world; rates you can read.
  - What to avoid: Belt-level layout and per-item simulation.
- **Elite Dangerous**
  - What it does: Engineering: materials from activities unlock module upgrades, with random rolls.
  - What to take: Materials from play (salvage, wrecks) feeding upgrades.
  - What to avoid: Random-roll grind.
- **Avorion**
  - What it does: Factories founded by players, production chains with sub-factories; turrets crafted from parts; ships
    built from raw materials by volume.
  - What to take: Founding a factory as a clear player goal; parts-based modules.
  - What to avoid: Factories spamming the map.
- **Starsector**
  - What it does: Colony industries are abstract (supply and demand units per market, accessibility), no hauling
    simulated.
  - What to take: The model for the history's coarse economy: industry capacity per holding, goods as units.
  - What to avoid: Abstraction in the live game, where hauling is play.
- **Distant Worlds**
  - What it does: The private sector builds freighters and mining stations on its own; the state builds the military.
  - What to take: AI expansion driven by demand, the player delegating it.
  - What to avoid: Opaque automation with no way to steer.

## 3. Design goals

1. **Everything built is made of goods.** Ships, modules, munitions, station modules and new stations come out of
   the chain. Credits only move between owners; colonies stay the source of new credits.
2. **Content in the established places.** Items, recipes, production modules and station templates are `*Defs`
   tables in `Shared/Definitions`; which a system and faction get is chosen by rulesets through `RuleEvaluator`.
   No chain in code.
3. **A chain that branches.** A few hub intermediates feed many products, so routes multiply and a shortage
   ripples.
4. **Stations grow by modules.** A station is a set of production modules that can be added and upgraded,
   visibly.
5. **Construction is play.** A build site, real deliveries, a constructor ship and a growing look.
6. **The player can own production**, hands-on at first and automated as they grow.
7. **Cheap at any scale.** Production costs per completed cycle, never per frame, and nothing per ship.
8. **The history agrees with the live game.** A faction's industry limits what it builds in both.

## 4. The production chain

### Tiers

A **deep chain** (owner's decision): near Flatfingers' legacy content (`script/Legacy/GameObjects/Elements/Economy/
Content.lua`: about 60 items and 30 recipes in tiers P0–P4, with gases, elements, petroleum and plastics) and
beyond, about 60–80 items and 50 or more recipes, added in content waves (M5a, M5b, ...) so each wave can be
balanced in the EconomySim before the next. Today: 20 recipes. Most of today's items keep their names and recipe
keys, so saves keep working. Names in bold are new; all are starting values. The five tiers stay the frame:

- **T0 Raw**
  - Examples: iron, silicate, aluminum, copper, beryllium, thorium ore; water ice; gases
  - Made at (production module): mined, skimmed (no module)
- **T1 Refined**
  - Examples: iron, silicon, aluminum, copper, energy cells, water, polymers; from the legacy set **hydrogen**,
    **helium**, **oxygen**, **carbon**, **lithium**, **boron**, **petroleum**, **plastics**
  - Made at (production module): smelter, ore works, power, ice works
- **T2 Worked (hubs)**
  - Examples: steel, glassiron, transparent aluminum, **circuitry**, **structural alloy**, **superconductor**
  - Made at (production module): foundry, fabricator, electronics works
- **T3 Components**
  - Examples: **hull plating**, **power core**, **drive coil**, sensor package, computer core, **weapon assembly**,
    **life support**
  - Made at (production module): component works
- **T4 Products**
  - Examples: hulls by size class, ship modules, munitions, **station module kits**
  - Made at (production module): drydock, module works, munitions works, kit yard

- **Hub intermediates** are the Factorio lesson: circuitry and structural alloy go into most components, so a
  circuitry shortage slows modules, hulls and kits together, and their routes carry the most traffic.
- **Hull classes** replace `hullCost`: a drydock module of a size class makes `ShipHull,Solo`, `ShipHull,Small`
  up to `ShipHull,VeryLarge` (already items). A frigate takes a Medium hull, not three Solo hulls. Big-ships G3
  reads the class instead of a multiplier.
  As built (M5c, PR #955): one drydock module type runs a recipe per class. The light kinds stay on the solo
  hull, so `ShipHull,Small` has no drydock yet. The frigate takes a medium hull; freighter, tanker, mining
  barge and industry ship a large one; battleship, container ship and bulk freighter a very large one. The
  larger drydocks are shipyard sidelines (`optional`). A class's weight (its hull's start price in solo
  hulls: 1, 3, 5, 9) prices a ship from outside and counts it in the history fleet. Production saves v4.
- **Modules from bills, not one recipe each.** A module design in the universe's design registry (type, size,
  mass) gets its recipe from its type's bill of materials, scaled by its mass: for example a shield generator is
  mostly power cores, superconductor and circuitry per tonne. The bills are rules (one per module type); the
  recipe is worked out from the saved design when a factory needs it, never written to a file. So a new revision,
  a generated design or a mod's design gets a recipe without anyone writing one. **Ship modules wait for #584**
  (owner's decision): until modules are items, manufacturing makes no modules and a hull's recipe carries no
  loadout; ships keep their default loadouts as today.
- **Munitions** (missiles and other expended ammunition) become goods from a munitions works.
- **Station module kits** are the goods a construction site consumes (§7): a kit per production module type and
  size, made from structural alloy, plating and the module's own parts.
- **Sidelines stay.** Optional recipes on rare ores keep their role: player-mined ores with a market.
- **Alternate recipes.** An item may have several recipes (steel from iron and energy, or from scrap; circuitry
  with copper or with superconductor). A faction's type and its system's resources pick which its modules run,
  through rulesets. Some old-era recipes are only found in the world (ruins, wrecks), tying into the
  discoverable past.

### Prices from the chain

As built: `Shared/Economy/StartPrices.lua` already prices every made item from its cheapest recipe (inputs plus
a fifth), and markets start there; M5b made `RecipeChainTest` check each stage at those prices.

Today each item's start price is typed by hand. Instead each made item's start price is derived, when the definitions
load, from its cheapest recipe: inputs at their start prices, plus the stage margin (about a fifth) and a time cost. Raw
items keep hand-set prices. A validation test checks every stage's margin, so adding a recipe never silently makes a
loss-making tier.

### Where the content lives

The established structures, as the rest of the game uses them; no new data tree. The split between rules and
world state follows the one settled on #756.

- **Content in `script/Shared/Definitions/`**, as `*Defs.lua` tables in the shape of `RecipeDefs` (a table of
  named entries, items referenced through the `Items` registry). Mods extend these tables:
  - `ItemDefs`: the new items, in today's groups;
  - `RecipeDefs`: recipes for generic goods, keyed by today's names (inputs, outputs, duration, income,
    optional), plus `era` and `tags` for alternate recipes;
  - `ProductionModuleDefs` (new): production module types (which recipes a type can run, sizes, footprint, kit,
    look piece);
  - `StationEconomyDefs`: station templates, each kind a starting module set with credits, stock and radius
    (M3 kept the existing file and its name, which saves know, instead of adding a `StationTemplateDefs`);
  - `BillDefs` (new): bills of materials per fitting module type and per hull class.
- **Tuning in `script/Config/Economy/`**, beside `EconomyConfig` and `StrategyConfig`: stage margins, the
  industry planner's cadence and limits, construction rates, slot rent.
- **Choices in the rulesets** (below), next to `EconomyDefaults` in `Config/Gen/Rulesets/`.
- **World state, in the save:**
  - named designs (module designs in fitting's design registry; hull designs beside them), so new revisions and
    lost designs live with the universe;
  - who holds which licence (§5) and which alternate recipes a faction has found;
  - each station's modules and sizes, and every construction site.

  A new game seeds the world state from the definitions and the rulesets; after that the save owns it, and a
  change to the definitions does not rewrite a running universe.
- **Choices through rulesets.** A new `industry` section in the rulesets, evaluated by `RuleEvaluator`, replaces
  `EconomyPlanner`'s constants:
  - which station templates a system plans, weighted by faction type, system resources and era (Weighted rules
    with conditions);
  - which alternate recipe a faction's modules run (Weighted by faction type);
  - the starting module sizes (Count or Range by economy density).

  `EconomyDefaults` keeps the counts it has, and the default `industry` section reproduces today's chain, so M4
  changes no seed's economy until content is added.

  As built (M4): `Config/Gen/Rulesets/IndustryDefaults.lua` holds `chain`, `tiers`, `shipyardAt`, `producers`,
  `consumers`, `firstSmall`, `restSmall` and `recipes`; a ruleset's `industry` section replaces them rule by rule.
  The kind lists are Fixed rules, so they draw nothing and every seed keeps its layout. Each faction draws its
  alternate recipes from its own seed after the rest of the plan, conditioned on its type through a new
  `FactionType` condition; its stations' modules run them (`ProductionModules.withAlternates`: an alternate must
  make what the recipe makes). Two choices wait for M5, where layouts change anyway: weighting templates by
  faction type (kinds are chosen for the whole system before stations are dealt to factions, so it changes every
  seed) and starting module sizes by economy density.

  As built (M5a): the planner deals stations to their factions before it picks their kinds, so a further
  station's `consumers` draw sees its owner's type (`FactionType`; kingdoms keep the old weights). A new
  `moduleSize` rule, conditioned on the galaxy's `density`, gives how many times its template's size a station
  starts at: its modules (up to their type's largest), credits and stock, counted in the planner's rates. The
  industry rules and the sizes draw from seeds of their own, so no kind or size moves a place, a field or a
  ship. This changed the layouts that drew a consumer, once; later content waves leave places where they are.

  M4 moves `EconomyPlanner`'s `CHAIN` and `TIERS` into this section, so it changes the economy planner
  (`Modules/Spawning/Managers/EconomyPlanner.lua`). That planner lays out a system's stations at generation; it
  does not call `JobPlanner`, `SystemPlanner`, `NavEstimate` or the nav code, so it is not in HaronK's area as it
  stands. Should the PR end up touching any of those, it @-mentions @HaronK and requests his review.

## 5. Factories as station modules

### A station is a set of production modules

- **`ProductionComponent` lines become modules** (M3). A module has a type (`ProductionModuleDefs`), a size step (1 up
  to the type's `maxSize`, at most 4) and the recipe it runs; every recipe is run by exactly one type. Size multiplies
  a cycle's inputs and outputs, so a size-4 smelter is one scheduled job, not four lines. One module, one line, one
  timer.
- **Station kinds become templates.** "Foundry" is the template "a foundry module and a scrap smelter module";
  it names the station and seeds it. After that the station is what its modules are.
- **A station grows up to the limit its own modules set** (owner's decision), as a ship's fitting does
  (#577; #756 already gives stations internal slots and a reactor slot). A production module takes a station slot
  and draws on the station's reactor (the power budget of #580); storage modules hold its stock. A station grows by
  adding modules and upgrading its reactor and other station modules, up to its hull's slots. Past that, a **new
  station** is needed. The industry planner and the history see this limit as a station's cap.
- **Non-production modules** (storage, habitat, docking berths, defence) are module types too, but only storage
  is in the first wave. Berths come with big-ships G4. **No workforce for now** (owner's decision); habitats and
  crews come later with stations' crews and colonies.
- **Not individually destructible** (as t/1395): a station is one entity. Damage can idle modules, which is a
  repair job later (#780), never a split station.

### Seeing it

`StationKit` already draws a reactor, a tank cluster and a smelter block by kind. The station generator takes the
module list instead of the kind: each module type names its look piece (in its rule), and its size scales it.
Adding a module regenerates the station's mesh from the same seed with one more piece, so a station's industry is
readable from outside and you see it grow. New pieces: an assembly hall, a drydock gantry (open frame, with a hull
inside while it builds), a kit yard, a storage drum.

### Licences: who may produce what

The owner chose **B, durable licences**. The three options were:

- **A. Open recipes.** Any module can run any recipe of its type. Simplest; no research hook.
- **B. Durable licences for named designs.** Generic goods (T0–T3, munitions, kits) need no licence. A named
  design (a module design in the registry, a hull design of a style) can be produced only by an owner holding its
  licence. A faction holds the licences of its own makers' designs. Licences are bought from the maker faction at
  standing (like EVE's durable originals), found in the discoverable past (old designs in ruins and archives), or
  won. Restored wrecks grant none (#585). The research loop later raises revisions and adds licences.
- **C. Consumable blueprints per run** (Josh 2014): research labs make blueprint goods that each production run
  uses up. The strongest research demand and the theft play, but it makes every factory depend on a research
  chain from day one.

B keeps factories working without a research loop, gives #585's "right to produce" a home, and leaves room for C
as a limited-run licence item once BFett's research proposal lands.

## 6. AI factions build from real goods

### Ships

- **Today's path stays the shape.** `BuildShip` orders at a shipyard, or supplies the parts to the owner's yard.
  It now orders the hull class of the kind (big-ships G3), and the shipyard's drydock module of that class builds
  it.
- **Loadouts from goods** once modules are items (#584): a new ship's default loadout is bought from module
  works' asks, or a Supply sub-project for the missing modules. Until then ships keep today's default loadouts.
- **Rebuilding is limited by industry.** A faction that loses ships rebuilds as fast as its yards and their
  suppliers allow, not as fast as its treasury allows.
- **Big ships get work.** Industry Ships run refinery modules (G7, the same scheduled modules as a station) and
  carry bulk; freighters move the hub intermediates and kits, which come in bulk (G2).

### Stations and expansion

- **`BuildStation` and `ExpandStation` project kinds** (data in `ProjectDefs`): target a place (or a station) and
  a template (or a module and size). Methods: build with own constructor, hire a constructor (a contract), or
  buy the kits and do either. They decompose into Supply projects for the kits.
- **The industry planner** replaces `effect_expand`'s `year % #kinds`. Each strategy tick (600 s of game time,
  coarse), per system, it reads what the economy measures:
  - each item's net flow: what modules make minus what modules and colonies use (`ProductionComponent:getRates`);
  - smoothed shortages: unfilled bids, Supply projects given up, stock trends (moving averages, after t/6483);
  - the system's module budget and the faction's treasury.

  It picks the step that cuts the most pressure per credit (t/6528): first **grow** an existing module by one
  size step, else **add** a module to a station with room, else **found** a station where the flow is (near the
  ore field, next to its consumer). A faction opens at most one construction per system at a time. A history
  `expand` directive becomes a request to this planner.
- **The planner is pure** (snapshot in, decision out), like `JobPlanner`, so it can run on a worker and is unit
  testable. It is not the job planner and does not change it.

## 7. Construction

- **A construction site** is a light entity at the build position: a holographic outline of the target station
  (or a module ghost on a station), an `Inventory` and a market that only bids for the kits it needs. Haulers
  bring kits through the Supply project's haul contract and the market spread, the existing path. **No new job
  kind.**
- **A constructor works it.** Progress needs a constructor on site: a Constructor ship (big-ships G10), assigned
  to the project the way battle-group ships are assigned (no planner job), or construction drones from a drone
  bay at a much slower rate (t/2268), so a small owner can still build. Each tick, progress converts delivered
  kits into built share; the station's look grows piece by piece (t/6440).
- **When done,** the site becomes the station (`SpawnerSystem:spawnStation` with the module list) or the module is
  added. A cancelled site refunds unspent kits to its owner's account by their value, or leaves them as cargo
  to collect.
- **Where.** Inside a faction's governed space only that faction, or others with its permit (standing); outside,
  anyone. Not inside a planet, a field's rocks or another station's keep-out (the docking volume).
- **Visible capital ships.** A drydock module building a Large or Very Large hull shows the hull taking shape in
  its gantry over the cycle (look only).

## 8. Player-owned production

From hands-on to automated, so a player can start small:

1. **Rent a slot** (EVE's facility job). At a station with a free module of the right type, the player orders runs
   of a recipe: brings or buys the inputs, pays a fee by time, and collects the outputs at that station. A docked
   **Production** screen lists modules, recipes, inputs on hand and the queue. This is the first hands-on step and
   needs no player-owned station.
2. **Own a station.** Buy a station licence (or a module on a faction's station, as a tenant), place a
   construction site, haul kits yourself or post Supply, build with your constructor or drones. Then pick each
   module's recipe.
3. **The station manager.** A player station runs its market maker by the player's policy: which items to buy and
   sell, price bounds, who may trade (faction, allies, anyone), stock targets. Default: like an NPC station's.
4. **Own logistics.** `PlayerOperations` already chains Supply and haul tasks; player fleets on standing orders
   feed the player's own stations (the Produce method, own ships only). The Pipelines idea (t/2238) becomes a map
   overlay of the player's flows, read-only first.
5. **Mobile production.** A player Industry Ship (big-ships G7, G9) with refinery or munitions modules.

Hands-on: placing sites, choosing modules and recipes, hauling the first kits, setting the manager's policy, renting
slots. Automated: cycles, market orders, resupply by contracts or own fleets, NPC expansion. The player is never
asked to babysit a line.

## 9. How it meets the economy, haulers and the JobPlanner

- **Bids are the interface.** Factories, sites and the player's stations post bids through the market maker.
  Haulers find them through today's trade routes and haul contracts. Nothing in `JobPlanner` changes for M1–M11.
- **More items, more routes.** Every hub intermediate adds routes to the job board; big freighters take the bulk
  ones (G2).
- **Changes that touch the planner** come only if chosen later: a constructor as a planner job (instead of an
  assignment), ship-to-ship delivery to an industry ship (big-ships G6), or a minimum fill for bulk (G2, owned by
  big-ships). Any PR touching `JobPlanner`, `NavEstimate`, `SystemPlanner`, `PlanFlight` or nav **@-mentions
  @HaronK and requests his review.**
- **Sinks and sources stay balanced.** New sinks: station construction, more ship kinds, modules, munitions. New
  credits still come only from colony recipes; the EconomySim summary must show no runaway prices or stock.

## 10. The history's coarse economy

- **Industry per holding.** A holding keeps capacity per sector instead of one station count: extraction,
  refining, components, shipyard (hull classes it can build), plus colonies. A few numbers per holding.
- **Investment spends goods.** `InvestmentProcess` buys a station with metals and goods from the system's market
  stock (importing at price if short), and a hull with metals and arms, at the shipyard sector's rate. A faction
  with no shipyard sector buys hulls from a neighbour at the market price, or not at all in an embargo.
- **Shortages bite.** Metal-poor systems expand slowly; a war that cuts the links to a faction's shipyard limits
  its rebuilding. `MarketProcess` keeps its six goods (components count as goods, munitions as arms), so the model
  stays coarse.
- **The seeder reads the sectors.** A holding's sectors become station templates and module sizes in the live
  layout, so an industrial heartland seeds large yards and refineries and a backwater seeds outposts.
- **Budget.** A few multiplications per holding per step; the first-load budget (thousands of years in ≤ 5 min)
  is checked over several seeds in the PR, with numbers in the PR, not the docs. Rates are calibrated from
  EconomySim runs, as `CivRates` is now.

## 11. Save compatibility

- **Names are stable.** Items, recipes, station kinds and ship kinds are saved by name. Today's recipe and kind
  keys stay; renames go through `SaveContent.alias`.
- **M1 changes no saved data.** It only checks the definitions and derives prices.
- **Station kinds keep their saved names.** A saved station names its kind (`spawner.station`); M3 reads that
  name as a `StationTemplateDefs` entry, with `SaveContent.alias` for any template that is renamed.
- **M3 bumps `Economy.Production` to version 2** with a migration: each saved line becomes a module of size 1
  of the type that runs its recipe, with its progress and timers. Module types are saved by key, with
  `SaveContent.alias("productionModule", ...)` for renames.
- **Construction sites** are a new archetype; old saves have none.
- **Designs** are fitting's design registry (the saves step of #579); manufacturing reads it and adds no copy.
- **Licences** are a new section, optional: a save without it gives each faction the licences of its own
  makers' designs in the registry.
- **History** gets new fields with defaults; an old history derives sectors from its station counts.
- **`SaveMigrationTest`** gets a v1 production save as a fixture.

## 12. Performance

The scale is 1–2k ships per live system and thousands of systems in the history.

- **Waiting lines sleep (M2).** Today every waiting line (stocked, starved, blocked) looks at its stock every
  frame, and the stocked look builds tables and walks its market's asks. In M2 a waiting line looks again only
  every `waitCheckS` (1 s of simulated time) and adds the time between to what it waits for, so a frame costs a
  number compare per waiting line (Josh's sleeping jobs, t/6356). A running line already costs only two adds a
  frame. A timer queue that skips running lines too comes only if profiling at module scale asks for it.
- **Size, not count.** A bigger factory is a bigger size step on one module, so capacity grows without entities or
  timers.
- **Coarse planning.** The industry planner runs per strategy tick, per system, on a snapshot; the market maker
  keeps its 6 s cadence. A station's items stay bounded (its modules' inputs and outputs), so a repost stays short.
- **Job board growth** is the risk: more items mean more candidate routes. The board keeps the top routes per item
  by margin; M5 measures board build time and planner time with the larger chain.
- **Nothing per ship.** Production adds cost only to industry ships, through the same scheduled modules.
- **Unloaded systems** run no live production; the history model covers them. On re-entry the seeder lays them
  out from the history's sectors, so there is no catch-up loop.
- **Checks.** `FrameTimeLog` on a scene of 1,500 ships and 60 stations of 6–8 modules each: p95, p99 and hitches
  against the same scene before the change. Numbers go in the PR.

## 13. Tests

- **`Economy/RecipeChainTest` (M1)**: Every input is mined, salvaged or made (by the chain, for recipes it counts
  on); every stage pays at the start prices; everything made is used or an end product; every recipe has one key and
  runs at some station kind. From M9: every fitting module type has a bill.
- **`Economy/ProductionWaitTest` (M2)**: The same station, fed and sold from on a schedule for an hour, makes the
  same cycles (within a few) looking every step and with spaced looks; each line's time adds up; far fewer looks.
- **`Economy/StationModulesTest` (M3)**: Templates make and use what the kinds' recipe lists did; a module's size scales
  a cycle; saves round-trip and version 1 migrates. From M3b: the look gains a piece per module.
- **`Save/SaveMigrationTest` (M3)**: A v1 production save loads as size-1 modules with progress kept.
- **`Economy/IndustryRulesTest` (M4)**: The default `industry` section gives every seed of a sample the same layout as
  the planner before the rules (kept in the test); overrides, a system condition and alternates by faction type.
  From M5a: kinds by owner type change only kinds, sizes follow density and never move places; layout diffs logged.
- **`Testbeds/EconomySim` (M5 on)**: Hours of the larger chain: prices bounded, no runaway stock, ships built from
  hulls, idle share and route counts logged.
- **`Projects/ConstructionTest` (M6)**: A site gets kits through Supply, a constructor builds it, the station appears
  with its modules; save and load mid-build.
- **`Economy/IndustryPlannerTest` (M7)**: Unit cases: a scripted shortage grows the right module; no construction past
  the budget; smoothing stops flip-flopping.
- **History over several seeds (M8)**: Expansion follows goods; the first-load budget holds; seeded layouts follow
  sectors.
- **`Player/ProductionTest` (M10, M11)**: Rent a slot, run a recipe, collect; place a site, build, set a policy, earn.
- **Performance (M2, M5, M7)**: `FrameTimeLog` scene above; numbers in the PR.

## 14. Steps, one PR each

The owner approved the plan on 2026-12-16 (§15). M1–M3 change nothing in play.

- **M1**
  - PR: Chain check: `RecipeChainTest` over the definitions; docs. Start prices derived from recipes come with
    the content wave (M5), where new items need them
  - Depends on: —
  - Planner?: no
- **M2**
  - PR: Waiting lines sleep: spaced looks for stocked, starved and blocked lines; `ProductionWaitTest`
  - Depends on: —
  - Planner?: no
- **M3**
  - PR: Station modules: `ProductionModuleDefs`; lines become modules with size steps, `StationEconomyDefs`
    kinds become templates of modules, `Production` v2 migration
  - Depends on: M1
  - Planner?: no
- **M3b**
  - PR: Look from modules: the station generator reads a station's modules (after the open `StationKit` PRs
    land); station slots and reactor draw once #756 gives stations slots
  - Depends on: M3, #756
  - Planner?: no
- **M4**
  - PR: Ruleset `industry` section: `EconomyPlanner`'s `CHAIN`/`TIERS` as ruleset data through `RuleEvaluator`;
    alternate recipes by faction type (defaults reproduce today). PR #867, stacked on M3 (#865)
  - Depends on: M1, M3
  - Planner?: the economy planner only; @HaronK if it reaches JobPlanner, SystemPlanner or nav
- **M5**
  - PR: Content waves (M5a, M5b, ...; one PR each): the deep chain's items and recipes, hub intermediates,
    components, hull classes, munitions; start prices derived from recipes; hull classes in `BuildShip` (with
    big-ships G3); EconomySim balance per wave; station templates weighted by faction type and starting module
    sizes by density (left from M4). M5a (PR #878, stacked on #867): kinds by owner type and sizes by density.
    M5b (PR #880, on #878): circuitry and structural alloy as hub intermediates at the fabricator, production
    saves v3. Start prices from recipes were already in the game (`StartPrices`). M5a and M5b merged
    2026-12-17, with the fleet-buying fix #918 (factions bought no ships while the yard had no hull). Station
    pricing #919: PR #956 caps a station's ask at what the chain downstream bids, so every chain item with
    stock has a route; starvation by input supply (energy cells, ore) moved to #994. M5c (PR #955): hull
    classes, drydock recipes per class, big kinds buy their class hull. #956 and #955 merged 2026-12-20.
    Then the other waves
  - Depends on: M4
  - Planner?: no
- **M6**
  - PR: Construction: site entity, `BuildStation` and `ExpandStation` projects, kits through Supply, constructor
    assignment and drones, growing look
  - Depends on: M3, M5
  - Planner?: no
- **M7**
  - PR: Industry planner: flow-based growth replacing `effect_expand`'s kind pick; factions expand with goods
  - Depends on: M6
  - Planner?: no
- **M8**
  - PR: History: sectors per holding, investment in goods, seeder from sectors; first-load budget
  - Depends on: M5
  - Planner?: no
- **M9**
  - PR: Modules as products (after #584): `BillDefs`, recipes from bills, module works, licences (option B),
    loadouts from goods
  - Depends on: M5, #584
  - Planner?: no
- **M10**
  - PR: Player: rent a slot, the docked Production screen
  - Depends on: M3
  - Planner?: no
- **M11**
  - PR: Player stations: licence, site placement, station manager policy, own logistics overlay
  - Depends on: M6, M10
  - Planner?: no
- **—**
  - PR: Big-ships G7 (industry ship on scheduled modules) and G10 (the constructor's work is M6)
  - Depends on: big-ships plan
  - Planner?: G2, G6: yes (@HaronK)

M1 and M2 are independent and can go in parallel. M1 → M3 → M4 → M5 stack; M6–M11 follow in order.

## 15. Decisions (owner, 2026-12-16)

Asked in this session as questions with options; the owner's answers:

1. **Chain depth:** "Deep chain": near the legacy content and beyond, in content waves (§4).
2. **Licences:** "Durable licences": generic goods need none; named designs need a lasting licence (§5).
3. **Workforce:** "Not yet": added later with stations' crews and colonies.
4. **How stations grow:** "A and B - Stations can grow up to a certain limit (decided by station modules e.g.
   reactor and other values (similar to ships) then new stations are needed - see module PR" (§5).
5. **Who builds:** "Constructor or drones": a Constructor ship builds fast, drones from any drone bay slowly (§7).
6. **Ship modules:** "Wait for #584": no module manufacturing, and no loadout in hull recipes, until modules
   are items (§4, M9).
7. **Player depth:** "Slots, then stations": rent production slots first, then own stations with a manager (§8).
8. **Where players may build:** "Permit inside claims": freely outside governed space, inside with the governing
   faction's permit by standing (§7).
9. **Approval and order:** "Approve, M2 next": the plan is approved; M2 goes up after EconomyDemoTest is rerun
   against main, then M3 onward in order.
