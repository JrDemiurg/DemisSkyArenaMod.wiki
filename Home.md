# Configuration description
**startingPoints:**    
The number of Altar of Battle points at the first difficulty level.

**pointsIncrease:**  
The additional number of points gained for each difficulty level beyond the first.

**mobSpawnRadius:**    
The radius of the circle in which mobs will spawn. Mobs will appear at the height of the lower block of the Altar of Battle.

**spawnDistanceFromPlayer:**   
The distance around the player where mobs cannot spawn.

**mobCostRatio:**    
Mobs will primarily spawn if their cost is at least `points / mobCostRatio`.   
If no suitable mob is found after 5 attempts, a random one will be summoned.   
*Initially, this mechanic was designed to ensure that strong mobs spawned first and to reduce spam. However, now it plays a more significant role in adjusting the progression of mob stats.*

**baseScalingThreshold:**   
Assuming that `baseScalingThreshold `is the cost of the mob.   
By "`points`" I mean `points = startingPoints + pointsIncrease * (difficultyLevel - 1`).   

If `baseScalingThreshold < points / mobCostRatio`, the cost and stats of all mobs will increase by `10% * mobStatGrowthCoefficient` (possibly multiple times) until this condition is no longer met.   

*Thus, when the number of points exceeds* `baseScalingThreshold * mobCostRatio`, *difficulty progression will be ensured by increasing the stats of mobs (Health and damage) rather than their quantity.*    

*Due to the fact that the cost of mobs increases at the same rate as the points in the Altar of Battle, the share of a specific mob relative to the maximum points remains unchanged. Therefore, the average number of enemies will remain constant as the difficulty levels increase (after* `points > baseScalingThreshold * mobCostRatio`*).*

**mobStatGrowthCoefficient:**  
The percentage increase in mob stats on average over 10 difficulty levels can be calculated using the formula:
```
1000 * pointsIncrease / (baseScalingThreshold * mobCostRatio) * mobStatGrowthCoefficient
```
Using this formula, you can calculate how often mobs will receive a stats buff of `10% * mobStatGrowthCoefficient`:
```
(baseScalingThreshold * mobCostRatio) / pointsIncrease  / 10
```
**squadSpawnChance:**  
The chance of spawning a squad. A squad consists of identical mobs to make opponents less chaotic.

**squadSpawnSize:**   
The size of the squad.

**battleLossDistance:**  
The distance between the Altar of Battle and the player at which the battle is considered lost.

**mobTeleportDistance:**  
The distance between the Altar of Battle and a mob at which the mob will be teleported back to a random point in the arena.

**maxDifficultyLevel:**  
Upon reaching this difficulty level, the Altar of Battle can no longer be activated. A value of 0 removes this restriction.

**allowDifficultyReset:**   
If set to true, the difficulty level of the Altar of Battle can be reset to 1 by using a netherite ingot (the item will be consumed).

**allowWaterAndAirSpawn:**  
**If false:**    
The block below the mob must be occupied, while all surrounding blocks (center, top, right, left, front, back) must be empty (air).  
*Thus, the player will not be able to break the floor of the arena so that the pleas break on the ground, will not be able to set traps throughout the arena, and mobs will be less likely to get stuck in the walls   
If you want to prohibit mobs from appearing in a certain place, then put a block of light with minimal brightness there..*   
**If true:**    
The lower block is not checked, and surrounding blocks must be passable by the player   
*Thus, mobs can spawn in water, in the air (without support under their feet), or among the grass (if false, the grass will not allow mobs to spawn)*

**individualPlayerStats:**   
**If false:** The block has a single difficulty level shared by all players.   
**If true:** Each player has their own difficulty level for this block. 
  
**nightTime:**   
If true: Switches the time to night when the Altar of Battle is activated.   

**enableRain:**   
If true: Starts rain when the Altar of Battle is activated.  

**enableMobItemDrop:**   
If false, mobs do not drop items.  

**reward:**  
The loot table, which is the reward for the battle  
*The keys are in the loot tables.   
If you want to give out your loot, then you can create your own loot table and specify it.*  

**rewardIncreaseInterval:**  
The number of difficulty levels required to increase the reward amount by 1.

**mobValues:**  
Contains a list of mobs and their cost  
*By default, all supported mobs are registered there, you don't have to delete those whose mods aren't installed. Mobs that are not in the game will be filtered out when loading*  
*You can specify neutral mobs here, as summoned neutral mobs become aggressive towards the player when within 16 blocks.   
Additionally, mobs will not fight each other since all mobs are added to the same team. However, this does not apply to mobs summoned by other mobs; they may start attacking each other.*  

**keys:**  
Contains a list of keys and the loot tables they unlock when used on a chest.  
*The unloaded loot table will also be filtered out.*  
*You don't need to change the key ID. The key uses it to find its loot tables.*  

**trophies:**  
Contains a list of trophies, their cooldown times, and the effects with their duration and level that they apply.  

# Setting up the Altar of Battle  

**Bedrock:**  
To switch between the types of arenas recorded in skyarena.json, click on the Altar of Battle with Bedrock, and at the bottom, you will see a label with the current arena.  

**Music Disc:**  
You can also set the music that will be played during the battle by using the music disc on the block.  

**Configuration Update:**  
skyarena.json is created if it is missing, and loaded when the world is launched.  
If you need to update the configuration, just re-enter the world; you do not need to restart the game.  

**Saving Structures:**  
The Altar of Battle stores all parameters within itself.  
If the current type of arena exists in skyarena.json, the data for that type will be updated in the block.  
If the current type of arena is not present in skyarena.json, the data will be read from the block.  
*Thus, when creating and sharing structures that use the Altar of Battle, you do not need to share your configurations with others.*  

**Analyzer**  
Use the Analyzer on the Altar of Battle to discover the block's parameters. If the list of mobs is too large, it will be printed in the console.  
*With this item, you can learn the parameters of someone else's structure, even if you don't have the corresponding config.*  

**Tip:**  
When testing the arena, use the command to quickly kill all the enemies  
```/kill @e[type=!minecraft:player]```

**Tip:**  
I do not recommend using low values for points, for example, `startingPoints = 5` and `alexsmobs:tiger = 1`. The program treats points as integer values, and when scaling the stats of mobs, errors may occur.  

**Types of Arenas:**  
Please include the name of your mod at the beginning of the arena type names to prevent any naming conflicts between different authors, as this could lead to errors (your arena data may be overwritten by another author's arena data).  

**Example of an Arena Type:**
```
"your_mode_custom_arena": {
      "startingPoints": 500,
      "pointsIncrease": 500,
      "mobSpawnRadius": 15,
      "spawnDistanceFromPlayer": 7,
      "mobCostRatio": 5,
      "baseScalingThreshold": 100,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 1,
      "squadSpawnSize": 5,
      "battleLossDistance": 35,
      "mobTeleportDistance": 35,
      "maxDifficultyLevel": 3,
      "allowDifficultyReset": false,
      "allowWaterAndAirSpawn":true,
      "individualPlayerStats": true,
      "nightTime": false,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "your_mode:battle_rewards/custom_arena",
      "rewardIncreaseInterval": 1,
      "mobValues": {
      "alexsmobs:tiger": 100
      }
    }
```
This arena is a small challenge that could appear throughout the world to encourage exploration by the player. The player will need to not only find the structure and loot the chests but also defeat the enemies.  

This example is for a cherry forest, as I used a tiger. There are a total of three difficulty levels, which cannot be reset.  

At the second difficulty level, the stats of the mobs will be doubled, and at the third, they will be tripled. This occurs because `mobCostRatio * baseScalingThreshold = startingPoints`, causing mobs to become stronger after the first wave. Since `pointsIncrease = startingPoints` and `mobStatGrowthCoefficient = 1,` mobs receive a 100% bonus to their stats.  

Rewards will also be doubled and tripled for the second and third levels, respectively, because `rewardIncreaseInterval = 1`.  

The structure is designed to be just the Altar of Battle standing on a small pedestal, with a size of 3x3x3. Therefore, `allowWaterAndAirSpawn = true` is used to allow mobs to spawn in the grass.  

I also set `squadSpawnChance = 1` and `squadSpawnSize = 5`, so that if other tigers from different mods were added, only 5 identical mobs would always spawn in battle.  

In the reward, you can specify your loot table; it doesn't have to be keys.  

**Example with Enhanced Mob**  
```
"your_mode_another_custom_arena": {
      "startingPoints": 1000,
      "pointsIncrease": 0,
      "mobSpawnRadius": 15,
      "spawnDistanceFromPlayer": 7,
      "mobCostRatio": 5,
      "baseScalingThreshold": 100,
      "mobStatGrowthCoefficient": 1.0,
      "squadSpawnChance": 0,
      "squadSpawnSize": 1,
      "battleLossDistance": 35,
      "mobTeleportDistance": 35,
      "maxDifficultyLevel": 1,
      "allowDifficultyReset": false,
      "allowWaterAndAirSpawn":true,
      "individualPlayerStats": true,
      "nightTime": false,
      "enableRain": false,
      "enableMobItemDrop": false,
      "reward": "your_mode:battle_rewards/another_custom_arena",
      "rewardIncreaseInterval": 1,
      "mobValues": {
      "cataclysm:aptrgangr": 500
      }
    }
```
In this case, we are fighting a miniboss. Only one mob will be summoned, and there will be only one difficulty level.  

Since `baseScalingThreshold < startingPoints / mobCostRatio`, the stats will start to increase from the first difficulty level. Since `baseScalingThreshold `is half of `startingPoints / mobCostRatio`, the stats will double. You can change this value using `mobStatGrowthCoefficient`; for example, with a value of `0.5`, the increase will be only 50%.  