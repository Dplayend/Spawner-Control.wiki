The config file is `spawner_control-common.json` you will found it in the config folder in your .minecraft, below this you can see what do the values of the list
```json
{
  "ignoreRestrictions": false,
  "spawnLimit": true,
  "spawnLimitValue": 15,
  "dropXp": true,
  "dropXpValueBase": 15,
  "dropXpValueAdd1": 15,
  "dropXpValueAdd2": 15,
  "spawnCount": 4,
  "spawnRange": 4,
  "spawnDelay": 20,
  "minSpawnDelay": 200,
  "maxSpawnDelay": 800,
  "playerRange": 16,
  "maxNearbyEntities": 6,
  "lootDropType": "ROLL",
  "lootDropChance": 1.0,
  "lootDropList": [
    "minecraft:gold_ingot=2",
    "minecraft:glowstone_dust=4",
    "minecraft:lapis_lazuli=4",
    "minecraft:diamond=1",
    "minecraft:redstone=4"
  ]
}
```

## ignoreRestrictions
```json
"ignoreRestrictions": false
```

When it's true the spawner block will ignore the spawn resctrictions like example: zombies can spawn in daylight, in water, in lava, everything.
## spawnLimit
```json
"spawnLimit": true
```

spawnLimit will active the new effect for the spawner block. This effect will cause the spawner block break when it runs out of limit.

## spawnLimitValue
```json
"spawnLimitValue": 15
```

Set the limit of how many waves you want to appear, after 15 waves the spawner block will be destroy.

## dropXp
```json
"dropXp": true
```

When it's true the spawner block will drop xp when you break it with a pickaxe.

## dropXpValue
```json
"dropXpValueBase": 15,
"dropXpValueAdd1": 15,
"dropXpValueAdd2": 15
```

The calculation of how much experience the block drops is between 15 to 43, this is the calculation according to Minecraft: [[See the Minecraft wiki](https://minecraft.fandom.com/wiki/Monster_Spawner#Breaking)]
* _BASE (15) + ADITIONAL1 (15) + ADITIONAL2 (15)_

Wich means:
* _15 + (0 to less than 15) + (0 to less than 15)_

## spawnCount
```json
"spawnCount": 4
```

The spawnCount will make entities appear between 1 to 4 per wave in this case, if you put "1" only one entity will spawn for wave, if you put "100" will spawn between 1 to 100 entities.

## spawnRange
```json
"spawnRange": 4
```

The spawnRange determine entities to appear in a 4 block radius around the spawner, here is a example from the [Minecraft wiki](https://minecraft.fandom.com/wiki/Monster_Spawner):

![image](https://github.com/user-attachments/assets/6f51cf98-26f0-4379-b932-fe2e1b49d3e4)

## spawnDelay
```json
"spawnDelay": 20
```

The spawnDelay determine how much delay has the spawner block when a wave appears, in this case 20 ticks (1 second)

## minSpawnDelay & maxSpawnDelay
```json
"minSpawnDelay": 200,
"maxSpawnDelay": 800
```

Here you can change the MIN and the MAX ticks the spawner block makes a wave, in this case the spawner block between 10 to 40 seconds will spawns a entity wave.

## playerRange
```json
"playerRange": 16
```

The playerRange will determine how close the player is to the spawner block for an entity to appear. In this case, more than 16 blocks near the spawner block will generate the entity wave.

## maxNearbyEntities
```json
"maxNearbyEntities": 6
```

The maxNearbyEntities is the maximum number of entities that must exist around the block for a wave to appear. in this case if the spawner block have over 6 entities above it, this will not generate another entity wave.

## lootDropType
```json
"lootDropType": "ROLL"
```

`values: "ROLL", "ALL", "NONE"`

The lootDropType is divided into 3 options:
* ROLL: will make 1 random item appear from the list when you break the spawner block.
* ALL: will make all items from the list appears when you break the spawner block.
* NONE: will make no item appear when you break the spawner block.

## lootDropChance
```json
"lootDropChance": 1.0
```

The lootDropChance is the chance of whether an item will appear when you break the spawner block, in this case is 1.0, wich means 100%.

## lootDropList
```json
"lootDropList": [
    "minecraft:gold_ingot=2",
    "minecraft:glowstone_dust=4",
    "minecraft:lapis_lazuli=4",
    "minecraft:diamond=1",
    "minecraft:redstone=4"
]
```

The lootDropList works similar to the dropXpValueAdd 1 and 2, but in this case the item when drop will spawn 1 between the limit, for example the redstone `"minecraft:redstone=4"`, in that case between 1 to 4 redstone dust will drop. Here i show the example:

https://github.com/user-attachments/assets/17bd0606-4f6e-4b6b-979a-ed9c4281b8e0

