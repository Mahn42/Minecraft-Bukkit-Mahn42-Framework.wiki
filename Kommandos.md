Das Framework liefert einige Kommandos zur Administration. 
### Administrative Kommandos
* `fw_world_create <worldname> [<classification>]`
 * alias: newworld
 * anlegen einer neuen Welt
 * Welt braucht eineb eindeutigen Name
 * [classification](WorldClassification) ist eine vorgefertigter Typ mit den Einstellungen der Welt.
Diese können in der Config vom Plugin hinterlegt werden.
Ohne classification wird eine flache Welt ohne Mobs generiert.
 * Beispiele:
  - `fw_world_create my_flat_world`
   - erzeugt eine flache Welt ohne Mobs
  - `fw_world_create my_nether empty_nether`
   - erzeugt ein Nether ohne Mobs
* `fw_world_clist`
  * alle classificationen der Welten auflisten
* `fw_world_list`
 * alle Welten auflisten
* `fw_world_remove <worldname>`
 * alias: removeworld
 * entfernen der Welt, die Welt wird selbst nicht gelöscht. Sie wird nur nicht mehr aktiviert.
* `fw_world_set [<name> <value>] [<worldname>]`
 * setzen einer Eigenschaft der aktuellen oder angegebenen Welt
 * Eigenschaften sind alle Werte entsprechend einer [Klassifikation](WorldClassification)
 * Bsp.: `fw_world_set spawnMonsters false`
 * wird keine Eigenschaft oder nur der Weltname angegeben, so werden alle Eigenschaften aufgelistet
* `fw_set_spawn`
 * spawn punkt der welt setzen
* fw_save
 * alle Framework Datenbanken speichern. also auch alle Datenbanken von Plugins die vom Framework ihre Daten verwalten lassen
* `fw_tp [<worldname>] [<x> <y> <z>]`
 * sich an eine position in einer Welt teleportieren
 * wird nur die Welt angegeben wird an die Spawn Position teleportiert
 * wird keine Welt angegeben bleibt man in der gleichen Welt und teleportiert an die Position
 * wird Welt und Position angegeben wird in diese Welt an die gegebene Position teleportiert
 * Beispiele:
  - `fw_tp my_flat_world`
   - teleport dich in die Welt my_flat_world an den Spawn Punkt dieser Welt

### Debugging Kommandos
* `fw_debug <optionname> [true|false]`
 * debugging ein- oder ausschalten
 * optionname ist nicht direkt dokumentiert. Ein Plugin Entwickler kann das Logging vom Framework nutzen. Dann gibt er für sein Logging einen Namen unnd kann dann mit diesem Kommando das Logging gezielt ein und ausschalten.
  - bd 
   + Building Description Debugging
  - targetblock
   + ständige Anzeige im Chat des fokusierten Blocks
  - quest
   + Alles rund ums Quest Plugin
* `fw_bd_create <descname>`
 * erzeuge entsprechend der Gebäudebeschreibung die Blöcke
* `fw_bd_detect <descname>`
 * überprüfe, ob das Gebäude mit dem fokusiertem Block der Gebäudebeschreibung entspricht
* `fw_bd_dump <descname>`
 * gibt die Gebäudebeschreibung aus