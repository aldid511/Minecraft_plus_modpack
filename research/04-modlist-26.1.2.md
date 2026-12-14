# Draft mod list: "Light 26" pack — Minecraft 26.1.2, NeoForge

Why 26.1.2 + NeoForge: of ~150 candidates checked on Modrinth (2026-12-14), 125 have a NeoForge
26.1.2 build, vs ~108 on 26.3 and ~50 on 26.4. 26.3 would cost us Refined Storage, Immersive
Aircraft, Oritech, YUNG's structures and the Undergarden.

Marks: (β) beta, (α) alpha, (CF) CurseForge only, (opt) optional / decide later.

## Performance (client + server)
Sodium · Lithium · FerriteCore · ModernFix · Entity Culling · ImmediatelyFast · Ksyxis · Chunky (pre-generate world) · spark (lag profiler)

## Shaders & visuals
- Iris (shader loader) + shader packs: Complementary Reimagined, Complementary Unbound, Bliss, BSL, Photon, MakeUp Ultra Fast (low-end), Euphoria Patches (Complementary add-on)
- Entity Model Features + Entity Texture Features (needed by Fresh Animations)
- 3D Skin Layers · Not Enough Animations · First-person Model · LambDynamicLights · Falling Leaves · Particle Rain
- Sound Physics Remastered · AmbientSounds
- Continuity: NeoForged or Fusion (connected textures) (opt)
- Resource packs: Fresh Animations, Better Leaves, Visual: Armor Trims, Fancy Crops, New Glowing Ores, Enhanced Boss Bars, Default Dark Mode (opt), Faithful 32x (opt)

## Quality of life
JEI · Jade · AppleSkin · Mouse Tweaks · Inventory Profiles Next · Controlling · Enchantment Descriptions ·
Xaero's Minimap + World Map · Waystones · GraveStone · VeinMiner · Carry On · Comforts (sleeping bags) ·
Nature's Compass · Explorer's Compass · Leaves Be Gone · Advancement Plaques · Item Highlighter · Traveler's Titles ·
Sophisticated Backpacks + Sophisticated Storage (or Traveler's Backpack)

## Multiplayer
Simple Voice Chat · Open Parties and Claims (shared claims, protects bases) · Chunk Loaders

## Tech
| Mod | What it adds |
|---|---|
| Applied Energistics 2 (β) | Digital storage + autocrafting (endgame storage) |
| Refined Storage | Simpler storage network (pick one: AE2 or RS) |
| RFTools Base, Power, Utility, Builder, Storage, Control | McJty's machine suite |
| **RFTools Dimensions** (β) | Build your own dimensions from "dimlets" |
| Oritech (β) | Modern-looking machines, lasers, power, mech suits |
| Powah! (α) | Easy power generation |
| Industrial Foregoing | Automation: mob farms, tree farms, ore laser drill |
| Functional Storage · Pipez · Iron Furnaces · Moving Elevators | Storage drawers, pipes, furnaces, elevators |
| CC: Tweaked (α) | Programmable computers and turtles |
| Immersive Aircraft + Man of Many Planes | Planes, airships, gyrodynes |

## Magic, combat & RPG
| Mod | What it adds |
|---|---|
| Better Combat | Minecraft Dungeons-style weapon combos |
| Spell Engine + Runes | Spell system used by the RPG Series |
| Wizards · Archers · Paladins & Priests · Rogues & Warriors · Jewelry | Classes, gear, spell books, village structures |
| Occultism | Ritual magic, summoned spirits that automate tasks |
| Theurgy | Alchemy-style magic |
| Apotheosis | Better enchanting, gems, affix loot, bosses |
| Artifacts | Rare equippable trinkets found in loot |
| Enchanting Infuser | Choose your enchantments |
| Immersive Armors | Unique armor sets |

## Dimensions & adventure
| Mod | What it adds |
|---|---|
| **The Undergarden** | Underground dark dimension with its own progression |
| **The Bumblezone** | Bee dimension |
| **Exotelcraft** | Alien Exotel dimension with mobs, gear |
| **RFTools Dimensions** | Player-built dimensions (see Tech) |
| Twilight Forest (CF, test build) (opt) | Best boss-progression dimension; only official test builds for 26.1.2 |
| Nullscape | End terrain overhaul |
| Incendium | Nether overhaul: biomes, structures, bosses |
| True Ending | Ender Dragon fight overhaul |
| Mutant Monsters | Tough mutant mob variants |
| Friends&Foes | Mob-vote mobs (copper golem, glare, moobloom, ...) |

## World generation & structures
Terralith · Tectonic · Lithostitched (needed by both) · Biomes O' Plenty (opt; may clash with Terralith style) ·
YUNG's API + Better Dungeons/Mineshafts/Strongholds/Nether Fortresses/Ocean Monuments/Desert Temples/Jungle Temples/Witch Huts/End Island ·
Towns and Towers · Moog's Voyager Structures · Moog's End Structures · Dungeons and Taverns · Explorify · Trek ·
Formations Overworld + Nether · Structory · Ecologics · The Lost Cities (opt, special world type)

## Considered, not available on 26.1.2 NeoForge
- Mekanism, Create, Modern Industrialization, Ars Nouveau, Iron's Spells, Botania, Aether, Alex's Mobs,
  Bosses of Mass Destruction, Farmer's Delight, EMI: no 26.1.2 builds on Modrinth.
- Mekanism has unofficial CurseForge ports ("Mekanism: Version Locked", "Modern Mekanism") (opt, risky).
- Enderscape, BetterEnd, BetterNether: Fabric-only on 26.1.2 (could try via Sinytra Connector; not recommended at first).

## Still to check
- Dependencies and exact versions (handled automatically by packwiz)
- Known incompatibilities (Terralith + Tectonic + BoP; AE2 vs RS overlap)
- Server-side vs client-side split
