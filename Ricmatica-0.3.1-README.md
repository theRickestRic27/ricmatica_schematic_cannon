# Ricmatica 0.3.1 maintainer handoff

Ricmatica is a released Fabric 26.3 mod that builds a player’s selected Litematica placement in survival. Start from the **0.3.1 source ZIP** beside this README on the Minecraft page. The matching JAR is the playable release. Version 0.3.0 introduced the four-port cannon, material book, creative blueprint, liquid handling and boost bases. Version 0.3.1 halved the default placement speed and migrated existing configurations.

## How a build works

1. Craft a blueprint with eight paper around one bricks block. Craft the pickaxe-mineable cannon with eight bricks **blocks** around TNT. The blueprint replaces Litematica’s stick tool. Select and position an enabled schematic in the cannon’s dimension, then insert the blueprint into the left slot.
2. The inserting player’s client resolves enabled subregions, rotations and mirrors into absolute positions. The server binds that snapshot to the cannon. Subsequent schematic edits take effect on removal and reinsertion of the blueprint. Separately, client-side Mode 9 edits autosave modified native file-backed schematics and preserve the original in a sibling `.litematic.ricmatica.bak`.
3. The power arrow faces the player placing the cannon. Viewed from above, the ports run clockwise through **power arrow → TNT breech → liquid pipe → material belt**. Power the arrow directly. Insert TNT in the right slot or feed the breech with a hopper. Connect a chest to the belt and extend storage with touching chests. The server traverses loaded, unlocked, face-connected chests from that first chest.
4. The cannon stages an item on the belt and rechecks the target and supplies before placement. It uses loaded chunks, fills air, and accepts an exact existing state as complete. A mismatched occupied target stays pending. Attachments and gravity blocks wait for supports. Paired blocks such as doors and beds place together. Successful placements trigger the muzzle arc and placement sound.
5. Completion consumes the blueprint and any qualifying boost base then underneath the cannon. Paused and incomplete builds retain both. The creative-only blueprint has no recipe and requires a creative player to bind it. It bypasses materials and TNT while retaining power, support and chunk checks.

## Resource and timing decisions

| Rule | Behavior to preserve |
|---|---|
| Fuel measures work | One TNT buys 256 successful block positions by default. Air gaps, already matching states, failed attempts and the waterlogging step cost zero. Unused credit belongs to the cannon and carries into its next job. |
| Liquids have a physical supply | The pipe prefers an adjacent water or lava source or a full matching cauldron. One transfer consumes one source or leaves one empty cauldron. Filled chest buckets are a fallback and return empty buckets. Partial water cauldrons and flowing liquids are ineligible. |
| Waterlogging is resumable | Place the matching dry block first. If water runs out, keep the dry block and blueprint. A later water supply completes the target without buying the block or charging fuel again. |
| The book gives an estimate | **Item check** shows available quantities in green, missing quantities in red, TNT already spent, and estimated additional and total TNT. **Recalculate** reads current stock and progress. Unloaded target positions are estimated as air. |
| Boosts scale configured speed | At 20 TPS, default throughput is 2.5 blocks/s on an ordinary base. Copper ×1.2 gives 3, iron ×1.4 gives 3.5, gold ×1.6 gives 4, emerald ×2 gives 5, diamond ×2.5 gives 6.25, and netherite ×10 gives 25. These rates assume continuous power, eligible targets and supplies. |

Server settings live in `config/ricmatica.properties`. Defaults are `ticksPerBlock=8` and `blocksPerTnt=256`. A legacy config without `placementTimingVersion` gets its existing interval doubled once, including custom values. The migration writes `placementTimingVersion=2`. Keep this marker when tuning an upgraded server. Restart after edits.

## Where to change behavior

Java sources are in `src/main/java/dev/ricmatica/`.

| Files | Responsibility |
|---|---|
| `Ricmatica.java`, `RicmaticaClient.java`, `Plan.java` | Registration, config migration and packet validation; client selection, transforms and autosave; dimension-bound palette and position encoding. Keep Litematica and client rendering dependencies out of dedicated-server initialization. |
| `CannonBlock.java`, `Cannon.java` | Facing and port assignments, inventory, power, staging, supports, placement, fuel and completion. The block entity persists the plan, completed-position bitset, cursor, owner, inventory and fuel accounting. Its support queue and preview are rebuilt at runtime. |
| `Materials.java`, `MaterialReport.java` | Per-state item cost, quantities, buckets and waterlogging; server-side stock and TNT estimates. Change the debit and report together. The report scans up to 4,096 plan positions per batch to spread work across ticks. |
| `CannonMenu.java`, `CannonScreen.java`, `MaterialBook.java` | Slot permissions, blueprint binding, dark cannon GUI and paginated book. Recalculation requests server data. |
| `BeltRenderer.java`, `Launch.java`, `src/main/resources/` | Belt item renderer, cosmetic flight packets and sound; blockstate variants, models, textures, recipes, tags, translations and mod metadata. |

**Implementation boundaries.** A plan carries block states for up to 524,288 non-air positions within an 8 MiB payload. It omits entities and block-entity contents such as inventories and sign text. The cannon does not force-load chunks. Support handling uses vanilla survival checks plus explicit rules for cases including falling blocks, scaffolding, rails and multiface attachments. For a newly reported block failure, inspect support, material mapping and paired placement separately.

## Build and verification

Use Java 25 and Python 3. Extract the source ZIP, enter the `ricmatica/` directory, set `JAVA_HOME` to the JDK (or put its tools on PATH), and run `python build.py`. The script fetches the pinned dependencies and writes `build/ricmatica-0.3.1-fabric-26.3.jar`. Install Ricmatica and Fabric API on both server and clients. The release targets Fabric Loader 0.20.1 and Fabric API 0.169.0+26.3. Clients also use Litematica 0.29.2 and MaLiLib 0.30.3.

The 0.3.0 dedicated-server checks exercised port isolation, support-first construction, waterlogging, liquid and cauldron consumption, and booster consumption and timing. A connected client showed the brick launch and a material book changing from 30 bricks missing to 30 present after recalculation. The 0.3.1 checks covered fresh and custom settings, one-time migration, restart, manual tuning and all seven calculated rates. The release archive does not include those temporary test fixtures.

For the next placement change, start with a small survival schematic containing a support-dependent block and a waterlogged slab. Withhold the support and water separately, inspect the book, then replenish each supply. Verify the world state, chest contents, TNT credit and completion items after each step. For timing changes, a ready 20-block job at default settings takes 160 ticks on stone, 64 on diamond and 16 on netherite. For save-format changes, resume a partially built job after a world reload before releasing it.
