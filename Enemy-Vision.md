⚠️ Available since **Build 1170**  
⚠️ Available only in **Alpha ABS PRO**

![](https://github.com/KageDesu/TestRepo/blob/master/1170/2020-02-21_12-08-50.png)

**You can set triangle zone vision for any enemy**  
It's allow you create a stealth gameplay elements in your game.

### 1. How set triangle zone vision  

Use ABS parameter `<tVisor:X>`, where X - triangle base length * 2  
For triangle straight length using ABS parameter `<viewRadius:X>`  

![](https://github.com/KageDesu/TestRepo/blob/master/1170/2020-02-21_17-28-02.png)

### 2. Addition spot (peripheral vision)  


With `<tVisor:X>`, you can add ABS parameter `<sideVisor:1>` - it's adding peripheral vision to enemy  

![](https://github.com/KageDesu/TestRepo/blob/master/1170/2020-02-21_17-29-46.png)

### 3. How see enemy visors in game  

Script Call ([uAPI](https://github.com/KageDesu/Alpha-ABS/wiki/Script--Calls-API)):  
`uAPI.showEnemyVision`  
`uAPI.hideEnemyVision`