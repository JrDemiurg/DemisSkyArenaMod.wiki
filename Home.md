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

### Types of Arenas:
Please include the name of your mod at the beginning of the arena type names to prevent any naming conflicts between different authors, as this could lead to errors (your arena data may be overwritten by another author's arena data).

## Examples of arenas:
**This part of the wiki is outdated and will be updated later.**

With **presetWaves** and **maxDifficultyLevel**, you can create small challenges of 1 or several difficulty levels
### Tiger arena
```
"your_mod_tiger_arena": {
      "startingPoints": 500,
      "pointsIncrease": 100,
      "mobSpawnRadius": 20,
      "spawnDistanceFromPlayer": 7,
      "mobCostRatio": 20,
      "baseScalingThreshold": 120,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 0.35,
      "squadSpawnSize": 3,
      "battleLossDistance": 30,
      "mobTeleportDistance": 30,
      "maxDifficultyLevel": 3,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": true,
      "individualPlayerStats": true,
      "nightTime": false,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "skyarena:battle_rewards/ice_key",
      "rewardIncreaseInterval": 10,
      "mobGriefingProtectionRadius": 0,
      "mobValues": {
      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 1,
          "reward": "your_mod:arena/tiger_arena_reward_1",
          "mobs": [
            { "type": "alexsmobs:tiger", "count": 3 }
          ]
        },
        "2": {
          "mobStatMultiplier": 2,
          "reward": "your_mod:arena/tiger_arena_reward_2",
          "mobs": [
            { "type": "alexsmobs:tiger", "count": 3 }
          ]
        },
        "3": {
          "mobStatMultiplier": 3,
          "reward": "your_mod:arena/tiger_arena_reward_3",
          "mobs": [
            { "type": "alexsmobs:tiger", "count": 3 }
          ]
        }
      }
    }
```
### Kobolediator arena
```
"your_mod_kobolediator_arena": {
      "startingPoints": 500,
      "pointsIncrease": 100,
      "mobSpawnRadius": 20,
      "spawnDistanceFromPlayer": 10,
      "mobCostRatio": 20,
      "baseScalingThreshold": 120,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 0.35,
      "squadSpawnSize": 3,
      "battleLossDistance": 35,
      "mobTeleportDistance": 35,
      "maxDifficultyLevel": 1,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": true,
      "individualPlayerStats": true,
      "nightTime": false,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "skyarena:battle_rewards/ice_key",
      "rewardIncreaseInterval": 10,
      "mobGriefingProtectionRadius": 35,
      "mobValues": {
      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 2,
          "reward": "your_mod:arena/kobolediator_arena_reward",
          "mobs": [
            { "type": "cataclysm:kobolediator", "count": 1 }
          ]
        }
      }
    }
```

### Arena with bosses
Or you can place bosses on key difficulty levels
```
"your_mod_some_arena": {
      "startingPoints": 500,
      "pointsIncrease": 100,
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "mobCostRatio": 20,
      "baseScalingThreshold": 120,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 0.35,
      "squadSpawnSize": 3,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "maxDifficultyLevel": 0,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "nightTime": true,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "skyarena:battle_rewards/ice_key",
      "rewardIncreaseInterval": 10,
      "mobGriefingProtectionRadius": 50,
      "mobValues": {
        "minecraft:zombie": 20,
        "minecraft:skeleton": 30,
        "minecraft:blaze": 40,
        "minecraft:evoker": 80,
        "minecraft:illusioner": 45,
        "minecraft:slime": 20,
        "minecraft:magma_cube": 25,
        "minecraft:zombified_piglin": 35,
        "minecraft:ravager": 150
      },
      "presetWaves": {
        "10": {
          "mobStatMultiplier": 1,
          "reward": "your_mod:arena/some_arena_boss_reward_1",
          "mobs": [
            { "type": "some_mod:some_boss_1", "count": 1 }
          ]
        },
        "20": {
          "mobStatMultiplier": 1,
          "reward": "your_mod:arena/some_arena_boss_reward_2",
          "mobs": [
            { "type": "some_mod:some_boss_2", "count": 1 }
          ]
        },
        "30": {
          "mobStatMultiplier": 1.4,
          "reward": "your_mod:arena/some_arena_boss_reward_3",
          "mobs": [
            { "type": "some_mod:some_boss_3", "count": 1 }
          ]
        },
        "40": {
          "mobStatMultiplier": 1.8,
          "reward": "your_mod:arena/some_arena_boss_reward_4",
          "mobs": [
            { "type": "some_mod:some_boss_4", "count": 1 }
          ]
        }
      }
    }
```

### Boss rush arena
```
"your_mod_boss_rush_arena": {
      "startingPoints": 500,
      "pointsIncrease": 100,
      "mobSpawnRadius": 36,
      "spawnDistanceFromPlayer": 18,
      "mobCostRatio": 1,
      "baseScalingThreshold": 500,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 0.35,
      "squadSpawnSize": 3,
      "battleLossDistance": 60,
      "mobTeleportDistance": 50,
      "maxDifficultyLevel": 0,
      "allowDifficultyReset": true,
      "allowWaterAndAirSpawn": false,
      "individualPlayerStats": true,
      "nightTime": true,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "skyarena:battle_rewards/ice_key",
      "rewardIncreaseInterval": 4,
      "mobGriefingProtectionRadius": 50,
      "mobValues": {
        "some_mod:some_boss_1": 500,
        "some_mod:some_boss_2": 500,
        "some_mod:some_boss_3": 500,
        "some_mod:some_boss_4": 500
      },
      "presetWaves": {
        "1": {
          "mobStatMultiplier": 1,
          "reward": "your_mod:arena/some_arena_boss_reward_1",
          "mobs": [
            { "type": "some_mod:some_boss_1", "count": 1 }
          ]
        },
        "2": {
          "mobStatMultiplier": 1.2,
          "reward": "your_mod:arena/some_arena_boss_reward_2",
          "mobs": [
            { "type": "some_mod:some_boss_2", "count": 1 }
          ]
        },
        "3": {
          "mobStatMultiplier": 1.4,
          "reward": "your_mod:arena/some_arena_boss_reward_3",
          "mobs": [
            { "type": "some_mod:some_boss_3", "count": 1 }
          ]
        },
        "4": {
          "mobStatMultiplier": 1.6,
          "reward": "your_mod:arena/some_arena_boss_reward_4",
          "mobs": [
            { "type": "some_mod:some_boss_4", "count": 1 }
          ]
        }
      }
    }
```
That said, there is no limit on the maximum difficulty level in this arena.   
When the preset waves finish, 1 random boss from mobValues will appear on each next wave.   
At the same time for each passed difficulty level his stats will be increased by 20%    