Einige wenige Sachen kann man in der Konfiguration einstellen.
Es kann die Standard Sprache eingestellt werden.
Zum Beispiel: `Language: en-us` oder auch `Language: de-de`
Eher technisch Natur sind die Einstellungen aller wieviel Server Ticks (ca. 1/20 s) der Block Setzer laufen soll und die Daten ab zu speichern sind.

    SyncBlockSetter:
      Ticks: 2
    DBSaver:
      Ticks: 18000

Für verschiedene Welten kann man diese [Klassifikationen](WorldClassification) auflisten:
Beispiel:

    WorldClassifications:
      -
        name: empty_flat
        generateStructures: true
        generator:
        seed: 42
        type: FLAT
        environment: NORMAL
        spawnMonsters: false
        spawnAnimals: false
        difficulty: NORMAL
        ownInventory: true
        gameMode: CREATIVE
        playerVsPlayer: false

Um Berechtigungen (Permissions) für Gebäudearten zu definieren müssen Einträge in der Sektion `BuildingPermissions` gemacht werden. Hier erfolgt eine Zuordnung von Gebäudearten (als Muster für Gebäudebeschreibungsnamen) und Berechtigungen (Permissionnode).
Beispiel:

    BuildingPermissions:
      -
        name: Settler.*
        permissions: [User.settler]

Hier wird für alle Gebäude des Siedlerplugins Settler eine Berechtigung "User.settler" zugeordnet. Gibt es diese Berechtigung nicht, wird sie automatisch angelegt. Eine Liste der Gebäudearten ist mit `fw_bd_list` abrufbar.
