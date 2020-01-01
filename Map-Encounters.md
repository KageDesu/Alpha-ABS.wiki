⚠️ Available since Build 1132  

![](https://github.com/KageDesu/TestRepo/blob/master/Encounters.GIF)

You can setup **Enemy Encounters** on any **ABS** map  

**Download Demo Project**: [Demo Link](https://www.patreon.com/posts/alpha-abs-build-31411213) 

***

### 1. Setup Spawn Map  

⚠️ Enemy Encounters based on ABS spawning system, first, you should [setup](https://github.com/KageDesu/Alpha-ABS/wiki/Enemy-Spawning) it in your project. You must have a spawn map and spawn ABS events on it.

### 2. Setup Plugin Parameters for Encounters

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-05-25.png)

**Encounter Animation** - This animation will be played when an enemy appears on the map, like when enemy is `Revive`  

**Encounter Spawn Radius** - The radius in which enemies will appear around the player on map if region is not specified  


### 3. Add Encounters Troops

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_13-57-24.png)

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-17-57.png)

⚠️ Troop number - is a **enemy event ID** on Spawn Map.  
For example: if you select troop #6, ABS event with ID 6 from spawn map will be spawned  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-18-27.png)

If you set **Range** to `Entire Map`, enemies will be spawned on map around the player (`Encounter Spawn Radius`, see above)  

If you set **Range** to `Specify By Region ID`, enemies will spawned only on this region, **and encounter steps will be counted for this troop only when the player on specified region. ** 

_For convenience, in the screenshot I just gave the troop a name, but in the database they are empty_

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-19-00.png)

### 4. Way to Control Map Encounters  

1. You can Disable or Enable Encounter on map with Event Command - **Change Encounter** _(3 page, System settings tab)_  

2. You can get enemy spawn count by Encounter on current map - `uAPI.encountersCount`  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-11-40.png)

3. You can use **Party Abilities** - `Encounter Half`, `Encounter None` _(Traits, Other tab)_

![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-07_14-12-39.png)

***

⚠️ Block spawning and revive events take effect on Encounters too. [More information](https://github.com/KageDesu/Alpha-ABS/wiki/Enemy-Spawning#3-block-spawning-and-revive)  
  
⚠️ The enemy may not be spawned if the point on the map is busy (some obstacle, player, event, etc.) at the time of spawn, but the Encounter counter will be reset   

 
