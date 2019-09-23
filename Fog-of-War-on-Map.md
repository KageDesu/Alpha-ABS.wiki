⚠️ Available since Build 1110  
⚠️ Available only in **Alpha ABS PRO**

![](https://github.com/KageDesu/TestRepo/blob/master/Fog.GIF)

[YouTube video](https://www.youtube.com/watch?v=94p7foaJ7ug)  
[Demo Project](https://www.patreon.com/posts/alpha-abs-build-30028380)  

***

### 1. Map setup

⚠️ Fog of War works only on ABS maps

Add `AAFOG` to the map Note

![](https://github.com/KageDesu/TestRepo/blob/master/2019-09-23_19-30-28.png)

### 2. Fog Of War setup

📁 Open file data\AABS\ **FogSettings.json**

**Parameters:**  
`fogOpenRadiusVarId` - Variable ID with value of player fog open radius  

⚠️ If 0 - the player will not be able to open the fog around him  

⚠️ If you change variable in game on map with fog of war, you can immediately refresh fog state around player, use: script call `uAPI.refreshFog` for this  

`fogRegions` - array of regions for fog on map  

`fogIgnorePairs` - region A and array of regions B for ignore fog discover on regions B when player stay on region A. 😕 

**How it works, example:**  

1. Without `fogIgnorePairs` - player can discover fog behind the wall  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-09-23_19-34-34.png)

2. Let's change this, using `fogIgnorePairs` parameter  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-09-23_20-32-37.png)

![](https://github.com/KageDesu/TestRepo/blob/master/2019-09-23_19-34-56.png)

![](https://github.com/KageDesu/TestRepo/blob/master/2019-09-23_19-34-03.png)

### 3. Fog and Save Game  
By default each map save own fog of war state. If player discover all the fog on map, the fog itself will not recreated again if you get back on this map. You can **use uAPI script call to reset fog state** on any map.  

### 5. uAPI script calls  
`uAPI.refreshFog` - refresh fog state on map  
`uAPI.resetFogOnMap(MAP_ID);` - recreate fog on map with ID (MAP_ID)  

File with default settings: [FogSettings.json](https://www.dropbox.com/s/7dzlk2m9vz4jn6f/FogSettings.json?dl=0)

***
  




