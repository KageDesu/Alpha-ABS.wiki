⚠️ Available since Build 1082  

In common events, which you use in commands `<cEonEnd>`, `<cEonStart>`, `<cEonDeath>`, `<cEonUse>`, `<cEinBattle>`, now you can use new shortcut commands and `Battle` standard event commands block to work directly in current ABS Event.  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/4.png)  

⚠️ Red - can't be used at all  


***


## How use Battle commands block  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/7.png)  

If you choice `Entire Troop` - affected to all _in battle_ enemies on map  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/8.png)  

I you choice _any other_ option (#1 for example) - affected to **current enemy** (on which a common event is used)  

### How use Conditions  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/5.png)  

⚠️ Appeared - not working, only State  

### How use Control Variables  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/6.png)  

The data of the **current enemy** will be used  

**Example**  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/9.png)  

This common event used in <cEInBattle> parameter. Each second enemy check his health and apply state to self, if health is low. Then, using `this.clearBattleEventE()`, common event stops works.  


***


## In Battle Common Event

**ABS Parameter for enemy**:  
`<cEInBattle:X>` - where X - common event ID. This common event will be work parallel and called each second, when enemy _in battle_  

For clear common event, you can use script call (in the same common event): `this.clearInBattleEventE();`  
Or: `this.setParamE('cEinBattle', 0);` - same  


***


## Shortcuts  
**Script calls for Common Events, used on ABS enemies**  
All the _same that in uAPI_ [uAPI wiki](https://github.com/KageDesu/Alpha-ABS/wiki/Script--Calls-API), _but you don't need specify event ID_  
> `this.setParamE(_paramName_, _newValue_);`  
> `this.lootE();`  
> `this.reviveE();`  
> `this.activateE();`  
> `this.deactivateE();`  

⚠️ keyword `this` is necessary  

Example, Steal Skill Common Event:  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/10.png)  


***

