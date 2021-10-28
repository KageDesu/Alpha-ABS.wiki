⚠️ **Available since Build 1190**

**A completely rewritten party system with a new AI**

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/36524832/25e755c7123c4f15969bbba8e8844097/1.png?token-time=1592119182&token-hash=c27A_bh1FNwxxgMU3XjINIJfo_bxPNnuVx66IhBWnow%3D)

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/36524832/85bab23743af4860844ada8240e7759b/1.png?token-time=1592119182&token-hash=E3DJWBYIhKoSlqYxlbUf-OAd9EIKJZDgphz-6ecPAls%3D)

***

## 1. How setup Party Member AI  

**Like for enemies, you can set `ABS parameters` in Database for Actors**  

![](https://github.com/KageDesu/TestRepo/blob/master/1190/SNAG-0003.png)

```js
// X - Number value
// Z - Boolean value (1 or 0)
```

| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<viewRadius:X>` | on how many map cells sees ally | cells count | 5
| `<returnRadius:X>` | on how many map cells can move away from player | cells count | 6
| `<agressive:Z>` | always attacks the enemies |  | 1
| `<canSearchAlly:Z>` | can help another party members in battle |  | 1
| `<ignoreObstacles:Z>` | see through restricted (solid) regions |  | 0
| `<canLooting:Z>` | can looting dead corpses? |  | 1
| `<mainTpBar:Z>` | Show TP gauge instead or MP on UI |  | 0
| `<sBattleMode:X>` | standard battle mode | 0 - 3 | 0
| `<sChangeModeAllowed:Z>` | player can (1) or not (0) change battle mode during game |  | 1
| `<noEmote:Z>` | no balloon animation |  | 1
| `<cEonStart:X>` | call common event when ally starts fight | common event ID or 0 | 0
| `<cEonEnd:X>` | call common event when ally leaves battle | common event ID or 0 | 0


***

## 2. Battle Modes

![](https://github.com/KageDesu/TestRepo/blob/master/1190/ABS_CommandCicle.png)

For changing battle mode in game, ABS parameter `sChangeModeAllowed` must be 1 _(by default)_  

PIC_1

1. Select Ally on map.
2. Press <kbd>C</kbd> (by default) or click UI Button `Behavior`   

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/37700961/a580aeef3a6446ac8a38cfb23bf1d4f2/1.gif?token-time=1592121338&token-hash=Z3hPE2UNyuItFFkAGYeZJYHCGAwe2l6QbrQ8MR7kxGA%3D)


> **Support Mode** - **not implemented yet!** ⚠️ 

> **Attack All**  
>> If `<agressive:1>` - attacks all enemies in `<viewRadius>`  
>> If `<agressive:0>` - attacks all enemies in `<viewRadius>` if player in `battle` state  

> **Assistant Mode**  
>> If `<agressive:1>` - attacks player target (selected on map enemy)   
>> If `<agressive:0>` - attack player target when player in `battle` state  

> **Guard Mode**  
>> Attacks enemy who deal damage to player  



***
## 3. How use items or skills on ally

1. Select ally on map and use ABS items \ skill on it  

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/37700961/97f5ba50557a4eb1bfa147dec827a57a/1.gif?token-time=1592121338&token-hash=ybV2wmJXht8d-LdL4XO0lKPXATovCcKL59bza7yu5fs%3D)

2. From Map Inventory  (selection on map not necessary)  

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/37700961/c336573dcb5149d19596e11c719f34d2/1.gif?token-time=1592121338&token-hash=S-JFvLylb47gkAHgFG1rplZkpivWd6VBQ3G4Ui-ikyw%3D)

***
## 4. Not supported ABS weapons\skills types

⚠️ Build 1190 have some performance issues when allies uses long ranged weapons  

* <ABS:1> (Vector) _with Map Zone select_    
* <ABS:3> (Circle) _with Map Zone select_  
* Firearms
* Items or skills with `1 Ally` or `All Allies` scopes  

***
## 5. Mini messages

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/36524832/b4c017f5ffb94081bbdfb223e51c9c6b/1.png?token-time=1592119182&token-hash=cT6GbF0c250s704cZGihcQ4zP_7zyQws9tGan1o4b4I%3D)

See also [Events Mini Messages](https://github.com/KageDesu/Alpha-ABS/wiki/Events-Mini-Messages)
[uAPI Script Calls](https://github.com/KageDesu/Alpha-ABS/wiki/Script--Calls-API)
`uAPI.showMiniTextParty(ACTOR_ID, TEXT, COLOR_INDEX)`

Use **0** instead ACTOR_ID and text will say any Party Actor  

> Example: uAPI.showMiniTextParty(0, "Hello", 2)  


***
## 6. Control AI

`uAPI.stopParty` - stop AI for party members (can be used when dialogs or cutscenes)  
`uAPI.resumeParty` - resume party members AI

***
## 7. Change Party Leader
⚠️ Available since build 1240

Turn ON plugin parameter: `Allow Party Leader Swap?`  
![](https://github.com/KageDesu/TestRepo/blob/master/2021-08-24_11-49-55.png)

Now in game you can change party leader (player character) by pressing key or click on portrait  
![](https://github.com/KageDesu/TestRepo/blob/master/2021-08-24_11-45-23.png)  

You can set Common Event when you change party leader, see plugin parameter `Swap CE`

You can set **One playable character mode** and other party members will be hidden on map  
See plugin parameter `One playable character?`

![](https://github.com/KageDesu/TestRepo/blob/master/AABS_SwapPP.png)

When `One playable character?` is `TRUE`  
![](https://github.com/KageDesu/TestRepo/blob/master/AAB_SwapOne.gif)


***
## 8. WARNING! What not implemented yet  

⚠️ Not implemented `Quick Replicas` feature  
⚠️ Not implemented `Support` battle mode  
⚠️ Allies can't use heal \ support skills on each other or player  
⚠️ Not implemented `Motion System`  
⚠️ Not implemented equip change with Map Inventory
⚠️ Not implemented Firearms weapons support

💛 All this features will be implemented in future updates 👌 

