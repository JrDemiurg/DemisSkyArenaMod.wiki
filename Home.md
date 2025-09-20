# Config skyarena.json
## Parameter description
### mobSpawnRadius:
The radius of the circle in which mobs will spawn. Mobs will appear at the height of the lower block of the Altar of Battle.

### spawnDistanceFromPlayer: 
The distance around the player where mobs cannot spawn. 

### battleLossDistance: 
The distance between the Altar of Battle and the player at which the battle is considered lost.

### mobTeleportDistance:
The distance between the Altar of Battle and a mob at which the mob will be teleported back to a random point in the arena. 

### mobGriefingProtectionRadius:
The radius around the Altar in which mobs will not be able to break blocks.   
If you want to leave mobs able to break blocks, specify the value 0.   
*Unfortunately the block protection system may not affect some mobs. If you find such, please let me know.*   

### fullProtectionRadius:
The radius around the Altar in which all blocks become immutable.  
Neither players nor mobs can break or place blocks within this area.  
Mechanisms (e.g. pistons) will stop working, and fluids will stop flowing.  

If `fullProtectionRadius` is not `0` and `mobGriefingProtectionRadius` is smaller than `fullProtectionRadius`,  
then `mobGriefingProtectionRadius` will be set equal to `fullProtectionRadius`.  

*This config ensures that the arena cannot be broken or turned into a farm.  
To break the Altar or edit the arena, you must either set `fullProtectionRadius` of the current arena to `0`,  
or switch to another arena type with `fullProtectionRadius = 0`.*  


### bossBarHideRadius:
The radius around the Altar in which boss health bars will not appear.

### mobCostRatio: 
Mobs will primarily spawn if their cost is at least `points / mobCostRatio`. If no suitable mob is found after 5 attempts, a random one will be summoned.    
*Although all mobs appear simultaneously for the player, internally they are selected one by one.  
For example, if the Altar has 2500 points and a mob worth 250 has already been summoned, the remaining `points` will be 2250.  
Because of this, weaker mobs can still appear, but only at the very end.  
This parameter is intended to reduce excessive spam of weak mobs in the arena.*

### allowDifficultyReset: 
If set to true, the difficulty level of the Altar of Battle can be reset to 1 by using a netherite ingot (the item will be consumed). 

### allowWaterAndAirSpawn:
**If false:**   
The block below the mob must be occupied, while all surrounding blocks (center, top, right, left, front, back) must be empty (air).   
*Thus, the player will not be able to break the floor of the arena so that mobs crash to the ground, will not be able to set traps throughout the arena, and mobs will be less likely to get stuck in the walls    
If you want to prohibit mobs from appearing in a certain place, then put a block of light with minimal brightness there.*   
**If true:**     
The lower block is not checked, and surrounding blocks must be passable by the player    
*Thus, mobs can spawn in water, in the air (without support under their feet), or among the grass (if false, the grass will not allow mobs to spawn)*  

### individualPlayerStats:
**If false:** The block has a single difficulty level shared by all players.   
**If true:** Each player has their own difficulty level for this block.   

### setNight:
If true: Switches the time to night when the Altar of Battle is activated.

### setRain: 
If true: Starts rain when the Altar of Battle is activated.

### disableMobItemDrop:
If true, mobs do not drop items. 

### resetDifficultyOnDefeat:   
If set to `true`, the difficulty level will reset to 1 when the player is defeated.  

### autoWaveRun:
If set to `true`, waves will automatically end once all enemies are defeated  
and the next wave will automatically begin after a 5-second delay.  

*It is recommended to use this together with `resetDifficultyOnDefeat = true`.  
This allows you to create challenges where the player must complete X waves in a row, or a boss rush mode.*  

### pointsCoefficientPer1000BlocksFromWorldCenter:
Multiplier applied to the Altar’s points for every 1000 blocks of distance from the world center.  
For example, with a value of `0.01` (1%), at a distance of 10,000 blocks the Altar’s points will be increased by 10%.  
This affects the **final calculated points**, after taking into account the number of completed waves.  

### statMultiplierCoefficientPer1000BlocksFromWorldCenter:
Multiplier applied to the Altar’s statMultiplier for every 1000 blocks of distance from the world center.  
This affects the **final calculated statMultiplier**, after taking into account the number of completed waves.  
Also applies to `mobStatMultiplier` values from `presetWaves`.  

### lootTableCountCoefficientPer1000BlocksFromWorldCenter:
Multiplier applied to the number of loot tables for every 1000 blocks of distance from the world center.  
Also affects `rewardCount` values from `presetWaves`.  
If the final value is fractional (e.g. `1.35`), the player is guaranteed to receive 1 loot table,  
with a 35% chance to receive one more.

### startingPoints:
The number of Altar of Battle points at the first difficulty level.   
These points are the resource spent to summon mobs.   

### startingStatMultiplier:
The mob stat multiplier at the first difficulty level.

### difficultyLevelRanges:
Difficulty levels are divided into groups, each with its own parameters.

- **range** — defines which difficulty levels belong to this group.  
  These ranges must not overlap between groups.  

- **pointsIncrease** — how many Altar of Battle points are added when completing a difficulty level of this group.  

- **statMultiplierIncrease** — how much the mob stat multiplier increases when completing a difficulty level of this group.  

- **rewardLootTable** — the loot table that the player receives upon completing a difficulty level of this group.  
  If you don’t want to give any reward, set the value to `"minecraft:empty"`.   

- **rewardCount** — how many loot tables will be given to the player.

- **mobGroupsUsed** — which mob groups can spawn at difficulty levels of this group.

### mobGroups:
This config defines groups of mobs that can be referenced in `difficultyLevelRanges.mobGroupsUsed`.

- **squadSpawnChance** — chance for a squad of mobs to spawn instead of a single mob.  
  In this case, points are spent for each mob in the squad.  
  This mechanic makes summoned mobs less random.  

- **squadSpawnSize** — how many mobs will be included in the squad.  

- **statMultiplierCoefficient** — coefficient that multiplies the mob’s stats in addition to the Altar’s current mob stat multiplier.

- **mobSpawnChance** — chance for a mob from this group to spawn.  
  Useful for making certain mobs less frequent (e.g. bosses).  
  Example: at `0.5`, mobs from this group will spawn with 50% chance.  
  Values above `1` have no effect and do not increase the chance.  

- **mobValues** — contains mob identifiers and their point cost. 
 
*Different groups may include the same mob identifiers.*  
*If multiple groups are active at a difficulty level, the same mob may appear in the selection pool multiple times (with different `mobValues`, `squadSpawnChance`, `squadSpawnSize`, `additionalStatMultiplier`, and `mobSpawnChance` applied).*  
*By default, all supported mobs are registered there, you don't have to delete those whose mods aren't installed. Mobs that are not in the game will be filtered out when loading*   
*You can specify neutral mobs here, as summoned neutral mobs become aggressive towards the player when within 16 blocks.    
Additionally, mobs will not fight each other since all mobs are added to the same team. However, this does not apply to mobs summoned by other mobs; they may start attacking each other.*   
  
### presetWaves:
This config defines special “preset waves” that replace the usual mob selection logic.  
Each entry key (e.g. "1", "2", "5") represents a difficulty level where the preset wave will apply.

- **mobStatMultiplier** — the stat multiplier that will be used instead of the Altar’s current multiplier.  
  If set to `0`, the current arena StatMultiplier will be used.

- **rewardLootTable** — the loot table that will be used instead of the one specified in `difficultyLevelRanges.rewardLootTable`.  

- **rewardCount** — how many loot tables will be given to the player.  

- **mobs** — the exact list of mobs that will spawn at this difficulty level.  
  These mobs are not tied to Altar points and will always spawn exactly as specified.  

Example presetWaves:
```
"presetWaves": {
        "1": {
          "mobStatMultiplier": 2,
          "rewardLootTable": "minecraft:chests/simple_dungeon",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:zombie", "count": 2 },
            { "type": "minecraft:skeleton", "count": 1 }
          ]
        },
        "3": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:skeleton", "count": 3 }
          ]
        },
        "10": {
          "mobStatMultiplier": 0.5,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:warden", "count": 1 }
          ]
        }
      }
```

### keys:  
Contains a list of keys and the loot tables they unlock when used on a chest.   
*The unloaded loot table will also be filtered out.*   
*You don't need to change the key ID. The key uses it to find its loot tables.*   

### trophies: 
Contains a list of trophies, their cooldown times, and the effects with their duration and level that they apply.

## Setting up the Altar of Battle
### Unused configs:
Some configs are not specified in every arena, for example:  
`resetDifficultyOnDefeat`, `autoWaveRun`, `pointsCoefficientPer1000BlocksFromWorldCenter`,  
`statMultiplierCoefficientPer1000BlocksFromWorldCenter`, `lootTableCountCoefficientPer1000BlocksFromWorldCenter`, and `presetWaves`.  

Even if they are not listed, their values are still read:  
- Boolean parameters default to `false`.  
- Numeric parameters default to `0`.  

They were removed from defaults because they are not used in most cases, but you can add them to your arena if needed.  
You can write them yourself, or simply copy them from the example arenas below if you want to avoid mistakes.   

### Max Difficulty Level:
You can limit the arena to a maximum number of difficulty levels — for example, to create a short local challenge of 1 or 3 waves.  
If the current difficulty level is not defined in `difficultyLevelRanges` or `presetWaves`, the arena will be considered completed.  
When interacting with a completed arena, the player will receive the message "Your battle ends here" or "Seek battles elsewhere".   

### Bedrock:
To switch between the types of arenas stored in skyarena.json, click on the Altar of Battle with Bedrock, and at the bottom, you will see a label with the current arena.   
![image](https://github.com/user-attachments/assets/4371541b-faf6-4c5b-9c5b-d52b23a140a2)

### Music Disc:
You can also set the music that will be played during the battle by using the music disc on the block.   
The altar will save the music disk even if you save the arena as a structure.   

*Just an idea: if you wanted to add your own new music to battle in the arena, the new music disk could be given out as a reward for defeating a certain wave.*   

### Configuration Update:
skyarena.json is created if it is missing, and loaded when the world is launched.    
If you need the changes to skyarena.json to take effect, restart the world; you do not need to restart the game.   

### Saving Structures:
The Altar of Battle stores all parameters within itself.   
If the current type of arena exists in skyarena.json, the data for that type will be updated in the block.    
If the current type of arena is not present in skyarena.json, the data will be read from the block.    

*Thus, when creating and sharing structures that use the Altar of Battle, you do not need to share your configurations with others.*   

### Analyzer
Use the Analyzer on the Altar of Battle to learn the block's parameters.   
If there is too much information to fit in the chat, you can view it in the console.   
*With this item, you can learn the parameters of someone else's structure, even if you don't have the corresponding config.*  
![image](https://github.com/user-attachments/assets/55647f23-51e9-43ae-a361-0f518164472f)

### Tip: 
When testing the arena, use the command to quickly kill all the enemies   
```
/kill @e[type=!minecraft:player]
```

### Tip:
Always check that `{}`, `[]`, and commas are placed correctly.  
For easier editing and validation of JSON files, use tools like **Notepad++** or **Visual Studio Code**.  

Even a small punctuation error may cause the arena to stop working, fail to load from file,  
not save between game sessions, or even prevent you from entering the world.  

### Types of Arenas:
Please include the name of your mod at the beginning of the arena type names to prevent any naming conflicts between different authors, as this could lead to errors (your arena data may be overwritten by another author's arena data).

## Examples of arenas:

### Example with only preset waves
```
    "your_mod_arena_with_only_preset_waves": {
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "mobGriefingProtectionRadius": 60,
      "fullProtectionRadius": 60,
      "bossBarHideRadius": 60,
      "mobCostRatio": 20,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "setNight": true,
      "setRain": false,
      "disableMobItemDrop": true,
      "startingPoints": 500,
      "startingStatMultiplier": 1.0,
      "difficultyLevelRanges": [

      ],
      "mobGroups": {

      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 2,
          "rewardLootTable": "minecraft:chests/simple_dungeon",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:zombie", "count": 2 },
            { "type": "minecraft:skeleton", "count": 1 }
          ]
        },
        "2": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:skeleton", "count": 3 },
            { "type": "minecraft:witch", "count": 3 },
            { "type": "minecraft:zombie", "count": 3 }
          ]
        },
        "3": {
          "mobStatMultiplier": 0.5,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:warden", "count": 1 }
          ]
        }
      }
    }
```
### Example with a miniboss
```
    "your_mod_arena_with_miniboss": {
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "mobGriefingProtectionRadius": 60,
      "fullProtectionRadius": 0,
      "bossBarHideRadius": 60,
      "mobCostRatio": 20,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "setNight": true,
      "setRain": false,
      "disableMobItemDrop": true,
      "startingPoints": 500,
      "startingStatMultiplier": 1.0,
      "difficultyLevelRanges": [

      ],
      "mobGroups": {

      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:kobolediator", "count": 1 }
          ]
        }
      }
    }
```

### Example with preset waves and difficulty level ranges
```
    "your_mod_arena_with_preset_waves_and_difficulty_level_ranges": {
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "mobGriefingProtectionRadius": 60,
      "fullProtectionRadius": 60,
      "bossBarHideRadius": 60,
      "mobCostRatio": 20,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "setNight": true,
      "setRain": false,
      "disableMobItemDrop": true,
      "startingPoints": 500,
      "startingStatMultiplier": 1.0,
      "difficultyLevelRanges": [
        {
          "range": [1, 20],
          "pointsIncrease": 100,
          "statMultiplierIncrease": 0.0,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 1,
          "mobGroupsUsed": ["common", "elite"]
        },
        {
          "range": [21, 9999],
          "pointsIncrease": 0,
          "statMultiplierIncrease": 0.05,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 2,
          "mobGroupsUsed": ["common", "elite", "minibosses"]
        }
      ],
      "mobGroups": {
        "common": {
          "squadSpawnChance": 0.5,
          "squadSpawnSize": 5,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "minecraft:zombie": 20,
            "minecraft:slime": 20,
            "minecraft:magma_cube": 25,
            "minecraft:husk": 25,
            "minecraft:skeleton": 30,
            "minecraft:witch": 30
          }
        },
        "elite": {
          "squadSpawnChance": 0.35,
          "squadSpawnSize": 3,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "minecraft:evoker": 80,
            "minecraft:ravager": 130,
            "born_in_chaos_v1:felsteed": 80,
            "born_in_chaos_v1:fallen_chaos_knight": 80,
            "born_in_chaos_v1:zombie_bruiser": 80,
            "born_in_chaos_v1:skeleton_thrasher": 90,
            "born_in_chaos_v1:nightmare_stalker": 120,
            "born_in_chaos_v1:supreme_bonescaller": 160
          }
        },
        "minibosses": {
          "squadSpawnChance": 0.35,
          "squadSpawnSize": 2,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "born_in_chaos_v1:mother_spider": 170,
            "born_in_chaos_v1:dire_hound_leader": 200,
            "born_in_chaos_v1:lifestealer_true_form": 250,
            "born_in_chaos_v1:missioner": 250
          }
        }
      },
      "presetWaves": {
        "10": {
          "mobStatMultiplier": 0.5,
          "rewardLootTable": "minecraft:chests/simple_dungeon",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:warden", "count": 1 }
          ]
        },
        "20": {
          "mobStatMultiplier": 0,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:wither", "count": 1 }
          ]
        },
        "30": {
          "mobStatMultiplier": 0,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:ender_dragon", "count": 1 }
          ]
        }
      }
    }
```

### Example with auto waves and coefficients per blocks
```
    "your_mod_arena_with_auto_waves_and_coefficients_per_blocks": {
      "example_with_auto_waves_and_coefficients_per_blocks": {
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "mobGriefingProtectionRadius": 60,
      "fullProtectionRadius": 60,
      "bossBarHideRadius": 60,
      "mobCostRatio": 20,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "setNight": true,
      "setRain": false,
      "disableMobItemDrop": true,
      "resetDifficultyOnDefeat": true,
      "autoWaveRun": true,
      "startingPoints": 500,
      "startingStatMultiplier": 1.0,
      "pointsCoefficientPer1000BlocksFromWorldCenter": 0.01,
      "statMultiplierCoefficientPer1000BlocksFromWorldCenter": 0.01,
      "lootTableCountCoefficientPer1000BlocksFromWorldCenter": 0.015,
      "difficultyLevelRanges": [
        {
          "range": [1, 2],
          "pointsIncrease": 200,
          "statMultiplierIncrease": 0.0,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 1,
          "mobGroupsUsed": ["common"]
        },
        {
          "range": [3, 5],
          "pointsIncrease": 200,
          "statMultiplierIncrease": 0.0,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 2,
          "mobGroupsUsed": ["common", "elite"]
        },
        {
          "range": [6, 9],
          "pointsIncrease": 0,
          "statMultiplierIncrease": 0.10,
          "rewardLootTable": "skyarena:battle_rewards/ice_key",
          "rewardCount": 3,
          "mobGroupsUsed": ["common", "elite", "minibosses"]
        }
      ],
      "mobGroups": {
        "common": {
          "squadSpawnChance": 0.5,
          "squadSpawnSize": 5,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "minecraft:zombie": 20,
            "minecraft:slime": 20,
            "minecraft:magma_cube": 25
          }
        },
        "elite": {
          "squadSpawnChance": 0.35,
          "squadSpawnSize": 3,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "minecraft:evoker": 80,
            "minecraft:ravager": 130,
            "born_in_chaos_v1:felsteed": 80
          }
        },
        "minibosses": {
          "squadSpawnChance": 0.35,
          "squadSpawnSize": 2,
          "statMultiplierCoefficient": 1.0,
          "mobSpawnChance": 1,
          "mobValues": {
            "born_in_chaos_v1:mother_spider": 170,
            "born_in_chaos_v1:dire_hound_leader": 200,
            "born_in_chaos_v1:lifestealer_true_form": 250
          }
        }
      },
      "presetWaves": {
        "10": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "minecraft:warden", "count": 1 }
          ]
        }
      }
    }
```  
### Example of a boss rush 
```
    "your_mod_arena_boss_rush": {
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "mobGriefingProtectionRadius": 60,
      "fullProtectionRadius": 60,
      "bossBarHideRadius": 60,
      "mobCostRatio": 20,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "setNight": true,
      "setRain": false,
      "disableMobItemDrop": true,
      "resetDifficultyOnDefeat": true,
      "autoWaveRun": true,
      "startingPoints": 500,
      "startingStatMultiplier": 1.0,
      "difficultyLevelRanges": [

      ],
      "mobGroups": {

      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:the_harbinger", "count": 1 }
          ]
        },
        "2": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:netherite_monstrosity", "count": 1 }
          ]
        },
        "3": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:ignis", "count": 1 }
          ]
        },
        "4": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:ender_guardian", "count": 1 }
          ]
        },
        "5": {
          "mobStatMultiplier": 1,
          "rewardLootTable": "skyarena:battle_rewards/ender_key",
          "rewardCount": 1,
          "mobs": [
            { "type": "cataclysm:ancient_remnant", "count": 1 }
          ]
        }
      }
    }
```  