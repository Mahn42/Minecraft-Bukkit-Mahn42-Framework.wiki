Klassifikation von Welten ist die Definition von Einstellungen zu einer Welt. Diese können dann als Vorlage zur Erstellung von Welten genutzt werden.

## Eigenschaften
* name
* generateStructures
 * true, false
 * default : true
* generator
* seed
 * default: 0
* type
 * NORMAL, FLAT, VERSION_1_1, LARGE_BIOMES
 * default: FLAT
* environment
 * NORMAL, NETHER, THE_END
 * default: NORMAL
* spawnMonsters
 * true, false
 * default : false
* spawnAnimals
 * true, false
 * default : false
* entitySpawnCheck
 * überprüfen des Spawnens von Mobs/Entities, sollte true sein wenn customEntityTypes oder naturalEntityTypes gesetzt wird
 * true, false
 * default: false
* naturalEntityTypes
 * Liste der Entities/Mobs die natürlich gespawnt werden können
 * Bsp. ist entitySpawnCheck:true und  naturalEntityTypes:[CREEPER] so können natürlich nur Creeper spawnen
 * Am besten ist eine negative Liste: naturalEntityTypes:[all,-CREEPER] bedeutet alles ausser Creeper
* customEntityTypes
 * Liste der Entities/Mobs die durch Plugins gespawnt werden können (z.B. Quest Plugin)
 * ähnlich wie naturalEntityTypes
* difficulty
 * PEACEFUL, EASY, NORMAL, HARD
 * default: NORMAL
* ownInventory <-- deprecated, bitte nicht mehr benutzen
 * default: false
* noInventory
 * true, false
 * default: false
* inventoryName
 * Name des InventoryStacks, es können mehrere Welten sich einen InventoryStack teilen
 * soll die Welt einen eigenen InventoryStack haben, so kann einfach der Name der Welt eingetragen werden
* gameMode
 * CREATIVE, SURVIVAL, ADVENTURE
 * default: CREATIVE
* playerVsPlayer
 * true, false
 * default : false