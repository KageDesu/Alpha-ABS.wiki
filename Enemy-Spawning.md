### 1. Prepare map and enemies

***

* Create a map where you will store the ABS enemies
* Create a various ABS enemies on this map  
![](https://github.com/KageDesu/TestRepo/blob/master/2018-10-16_4-41-36.png)
* Set created map ID to the plugin parameter `Enemy Spawn Map Id`
![](https://github.com/KageDesu/TestRepo/blob/master/2018-10-16_4-34-00.png)

### 2. Spawning 

***

For spawning enemies use Plugin commands:
> `ABS spawn [enemyEventId] [X] [Y]` - spawns enemy on coordinates X Y on current map  
where enemyEventId - id of enemy event on storage map  
![](https://github.com/KageDesu/TestRepo/blob/master/2018-10-16_4-36-16.png) 

> `ABS spawn [enemyEventId] [regionId]` - spawns enemy on Region on current map  

> `ABS spawnV [enemyEventId] [VarID for X] [VarID for Y]` - spawns enemy on coordinates X Y on current map  
where X, Y from Variables ⚠️ _(available since build 1036)_

Examples:  
_ABS spawn 1 10 10_  
_ABS spawn 12 60_  

[Demo Project](https://www.dropbox.com/s/jj5f0wxzl37izyd/EnemySpawnDemo.rar?dl=0)

### 3. Block spawning and revive  

⚠️ Available since Build 1125  

**You can create special event for blocking enemy spawn and revive.**  
Add **comment** to event page `disableSpawn:X`, where X - radius in map cells.   
_In this radius around event_, enemies will not be able to spawn (if you call spawn plugin command) or revive after death (if they have the `<reviveTime>` parameter)  
_You can create many events or using different pages for activate or deactivate this effect_  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-10-10_16-08-46.png)