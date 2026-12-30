# Warhammer 40,000 8.5E Homebrew — Player Changelog

- **NewRecruit Repository:** `https://github.com/skaalking-design/85E`
- **Display System Name:** `Warhammer 40,000 8.5E`

This changelog summarizes the homebrew updates, new factions, ported units, custom units, and balance changes currently implemented in the 8.5E data files.

---

## 1. System & Army Selector Cleanup
- Renamed the system to **Warhammer 40,000 8.5E** in NewRecruit.
- Merged smaller/redundant Imperium and Chaos sub-catalogues into their main army books so the selector only shows playable factions:
  - Hidden standalone libraries: *Fallen*, *FW Death Korps of Krieg*, *FW Elysians*, *Sisters of Silence*, *Adeptus Astra Telepathica*, *Officio Assassinorum*, *Blackstone Fortress*, *Servants of the Abyss*, and *Gellerpox Infected*.
- Fixed Space Marine branch grouping under **Imperium**:
  - *Space Marines*, *Space Marine Deathwatch*, *Space Marine Grey Knights*, and *Space Marine Legion of the Damned* now sort cleanly together under Imperium.
- Fixed unresolved IDs across *Astra Militarum* and *Leagues of Votann*.

---

## 2. House Core Rules Reminder (8.5E Tabletop)
- **Alternating Activations:** Players alternate activating units rather than taking full I-Go-U-Go army turns.
- **Merged Phase Structure:**
  1. **Action Phase** (Move → Shoot → Psychic, resolved in that order per unit)
  2. **Assault Phase** (Charge → Fight)
  3. **Morale Phase**
- **Blast** rule active from the 8.5E homebrew ruleset.

---

## 3. Imperium

### Space Marines
- Consolidated all Space Marine chapters and custom sub-factions into a single Space Marines book (picked inside **Chapter Configuration**).
- **The Risen (Dark Angels Exiles — No Primaris):**
  - Added under Dark Angels Successors with access to *Cypher* (unique Warlord Trait: *The Whispering Enigma*), *Lion El'Jonson*, *Inner Circle Companions*, *Risen Veteran Squad*, *Risen First Legion Praetor*, *Risen Dreadwing Destroyers*, and *Risen Librarius Exile*; hides Primaris and modern Fallen-hunter units.
- **Loyalist Homebrew Successors:**
  - Selecting a Loyalist Founding Chapter + **Successor / Homebrew Chapter** with `-- None (Build Custom Chapter via Tactics/Mutations) --` keeps your Founding Chapter's **1st ability**, hides its **2nd Founding ability** (now fixed across all 9 Founding Chapters, including Blood Angels, Ultramarines, Dark Angels, and White Scars), locks Founding-specific units and named characters (while keeping Relics, Warlord Traits, and Stratagems), and unlocks **1 pick** from Custom Tactics or Custom Mutations.
  - **Custom / Unknown Founding** keeps **2 picks** from Custom Tactics/Mutations.
- **Expanded Shared Custom Tactics (+7) & Custom Mutations (+6):**
  - **New Tactics:** *Armoured Spearhead*, *Disciplined Overwatch*, *Shock Assault Vanguard*, *Relentless Marksmen*, *Masters of Flame*, *Feigned Retreat*, *Sapper Doctrine*.
  - **New Mutations:** *Digitigrade Limbs*, *Chitinous Plating*, *Rending Claws*, *Corrosive Ichor*, *Spore-Shroud*, *Psychic Conduit*.
- **Raptors Buff:** *Coordinated Fire* now grants unit-wide re-rolls of 1 to wound and Ignores Cover against pre-targeted enemies.

### Grey Knights *(8.5E Balance Pass)*
- Rebalanced points, Deny modifiers, Smite, and Tides of the Warp to tone down over-tuned 8e interactions; fixed missing entry labels.

### Astra Militarum
- Merged *FW Death Korps of Krieg* and *Elysian Drop Troops* into Astra Militarum (unlocked when selecting the matching regiment).
- Merged *Rough Riders* into **Attilan Rough Riders**.
- Added post-8e units & characters: *Lord Marshal Dreir*, *Artillery Team*, *Ursula Creed*, *Cadian Castellan*, *Minka Lesk*, *Cadian Shock Troops* (Cadia), *Kasrkin* (Cadia only), *Tempestus Aquilons* (Tempestus / Harakoni Warhawks), plus expanded Death Korps options.

### Talons of the Emperor *(Custodes + Sisters of Silence)*
- Merged *Sisters of Silence* into *Adeptus Custodes* as **Talons of the Emperor**.
- Added descriptions to all Custodes Shield Hosts and added **Sisters of Silence Shield-Host** options for Sisters-heavy lists.
- Added official/custom units: *Shield-Captain Valerian*, *Knight-Centura Aleya*, *Knight-Centura*, *Prosecutors*, *Vigilators*, *Witchseekers*, *Null-Maiden Rhino*, *Eyes of the Emperor*, *Hetaeron Companion Guard*, and *Sisters Pursuers + Cyber-Mastiffs*.

### Inquisition
- Expanded into a full playable faction with Ordo Creeds, Conclaves, and Chamber Militant Requisitions.
- Restructured **Inquisitorial Stormtroopers** and **Inquisitorial Agents** to Troops, and **Adeptus Arbites Squad** to Elites.
- Added new units & vehicles: *Inquisitor Gideon Ravenor*, *Interrogator*, *Crusaders*, *Death Cult Assassins*, *Pariah Operative*, *Chrono-Gladiator*, *Imperial Bounty Hunter*, *Sanctioned Xenos-Tech Mercenary*, *Gun-Servitor Maniple*, *Razorback*, *Repressor*, *Taurox Prime*, and *Land Raider (Crusader/Redeemer)*.

### Rogue Traders *(formerly Elucidian Starstriders)*
- Renamed and expanded into a full faction combining Elucidian Starstriders, Blackstone Fortress explorers, and original Rogue Trader units.
- Added **Profit Factor** token mechanics, **Warrants of Trade**, custom Relics & Warlord Traits, Psyker options (*Sanctioned Primaris Psyker*, *Astropath*, *Wyrdvane Conclave*, *Unsanctioned Diviner*), customisable HQs (*Lord-Captain*, *Seneschal*, *Explorator Magos*, *Senior Navigator*, *Cold Trader*), *Navy Breachers*, *Void-Exo Pioneers*, *Void-Skiffs*, *Privateer Armoured Carrier*, *Armed Arvus Lighter*, and *Archeotech Exploration Crawler*.
- Added **Hiring Contracts** (max 3 normally): Guard Vets, Errant Astartes Kill-Team (all Founding Chapters), Adepta Sororitas, Abhumans, Kroot, Aeldari Corsairs & Rangers, Drukhari, Orks, and Votann Yaegirs.

### Imperial Knights
- Added *Knight Defender* plus optional *Code Chivalric & Bondsman* rules.

---

## 4. Chaos

### Chaos Space Marines
- Added Plague Company descriptions (Death Guard), Thousand Sons Cult descriptions, and sub-company/cult abilities for all 7 Chaos Legions.
- Added **The Fallen (First Legion Renegades)** warband with *Cypher* (*The Whispering Enigma*), *Marbas* (Daemon Prince of the Fallen + *Scourge of the Unforgiven*), and Fallen units (excluding Chaos Cult/Daemon units).
- Added the same **7 new Custom Tactics** and **6 new Custom Mutations** listed under Space Marines (25 Tactics and 21 Mutations total).

### Chaos Traitor Guard
- Consolidated *Renegades & Heretics*, *Servants of the Abyss*, *Gellerpox Infected*, and Chaos-corrupted Astra Militarum units into **Chaos - Traitor Guard**, with Chaos God dedications and Guard regiments (fixed-size Traitor Guardsmen removed in favour of customisable Militia/Traitor squads).
- Capped free Relic selection at 1 per roster.

### Chaos Daemons
- Reworked *Be'lakor* and added Warp Storm, Legion traits, Exalted Boons, plus new custom and AoS/Old World-inspired units (*Syll'Esske*, *Blue & Brimstone Horrors*, *Dexcessa*, *Synessa*, *Gaunt Summoner*, *Ogroid Thaumaturge*, *Warpfire Dragon*, *Khorgorath*, *Slaughterbrute*, *Maggoth Lord*, *Pusgoyle Blightlords*, *Slaangor Fiendbloods*).

### Chaos - Dark Mechanicum *(New Faction)*
- Full custom Dark Mechanicum catalogue featuring Forge-Fanes, Stalkers, Automata, and Daemon Engines: *Vashtorr the Arkifane*, *Anacharis Scoria*, customisable *Dark Archmagos Prime*, *Dark Magos Cybernetica / Warpsmith*, *Lord Discordant*, *Tech-Thralls*, *Corrupted Skitarii*, *Negavolt Electro-Priests*, *Heretek Myrmidons*, *Obliterator-Grafted Kataphrons*, and custom Relics (max 1).

### Chaos - Leagues of Hashut *(New Faction)*
- Chaos Dwarf-inspired Votann army featuring *Urak Taar*, customisable *Sorcerer-Prophet / Daemonsmith*, *War Despot*, *Ashen Elder*, *Bull-Centaur Taur'ruk*, *Infernal Iron-Master*, *Arkanyst Warp-Evaluator*, *Cthonian Doom-Slayer*, *Infernal Hearthkyn & Razers*, *Ork Collar-Slaves*, *Hobgrot & Grot Vandalz*, *Sky-Pioneers*, and custom Relics (max 1).

### Chaos Knights
- Added *Knight Abominant*, *Knight Ruinator*, *War Dog Karnivores*, *Brigands*, and *Stalkers*, plus optional *Harbingers of Dread* rules.

---

## 5. Aeldari

### Craftworld Aeldari
- Added 9e/10e units: *Lhykhis (The Whispering Web)*, *Autarch Wayleaper*, *Shroud Runners*, *Blades of Khaine*.
- Added custom 8.5E units: *Drastanta (Tempest of Starlight)*, *Vaul-Smith Bone-Artificer*, *Wraith-Revenant*.
- Refreshed *Avatar of Khaine*, foot *Autarch*, *Storm Guardians* (*Serpent's Scale*), *Guardian Defenders*, *Asurmen*, *Illic Nightspear*, *Maugan Ra*, and *Fuegan*, plus optional *Strands of Fate* army rule.
- Removed duplicate Corsair entries (Corsairs remain in their own army book).

### Harlequins
- Added 9e **Saedaths** (*Light: Laughing Wind*, *Twilight: Dusk-Weavers*, *Dark: Grim Tragedy*) under Masque Form.
- Polished *Death Jester* (60 pts, Lone Operative, *Cruel Amusement*), *Troupe Master* (*Cegorach's Favour*), and *Solitaire* (95 pts, Lone Operative + *Blitz*).
- Added 5 new units: *Great Harlequin (High Avatar)*, *Harlequin Mimes*, *White Seer of the Black Library*, *Harlequin Sky-Chariot*, and *Wraith-Marionette of Cegorach*.

### Corsairs & Exodites *(Balance Pass)*
- **Corsairs:** Capped Minor Fleet Traits (max 2, hidden unless Free/Custom Fleet), capped Recruitment Charters (max 1), gated 0-pt Free Relic to Warlord (extras 1 CP + 10 pts), adjusted Felarch HQ (40 → 50 pts) & Voidscarred (12 → 14 pts), and priced 61 formerly 0-pt upgrade groups.
- **Exodites:** Capped Custom Clan Traditions (max 2, hidden unless Custom Clan) and priced 58 formerly 0-pt unit upgrade groups.

---

## 6. Xenos & Tyranids

### Orks
- Added **Bomb Squigs** unit (with *Mega Bomb Squig* and customisation; excluded from Ork Kulturs).
- Priced custom armour/equipment/breed options across *Boingrot Bounderz*, *Grot Vetrunz*, *Grot Alien Dog Riders*, *Squighog Boyz*, and *Bomb Squigs*.

### T'au Empire
- Added post-8e & custom auxiliary units: *The Twin Lance (Sunsear & Scatterflare)*, *XV26 Stealth Battlesuit Kill Team*, *Crisis Specialist Cadres (Fireknife / Starscythe / Sunforge)*, *Gue'vesa Auxiliaries* (Commander, Squad, Sentinels, Leman Russ), Samurai-inspired *Shas'o Blade-Master* & *Goken'ja Honor-Blades*, and *Nicassar Dhow-Caster Psyker*.

### Tyranids *(8.5E Buff Pass)*
- Buffed Monsters, Warriors, Hive Fleets, Synaptic Imperatives, and Shadow in the Warp.

### Genestealer Cults
- Added post-8e & custom units: *Reductus Saboteur*, *Benefictus*, *Brood Brothers Kill Team*, *Goliath Siegemaster*, *Malstrain Alpha-Hulk*, and *Goliath Mole-Drill Breacher*.
- Buffed *Aberrants* (`T5 W3 Sv4+`), *Purestrain Genestealers* (`W2 A4 4+/5++`), and *Achilles Ridgerunners*, plus optional *Crossfire* and *Cult Ambush* rules.
