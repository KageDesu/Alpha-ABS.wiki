⚠️ Available since Build 1125

### 1. How set Level to the Enemy  

Use ABS parameter `<level:X>`, where X - level  


***


### 2. Special Behavior for enemies  

Use ABS parameters:  
1. `<noFightIfLvlBelow:X>`  - if player level is X more than monster level, then monster will not attack the player  

Example:
<level: 4>
<noFightIfLvlBelow:2> - monster will not attack the player, if player level will be 6 _( 4 + 2 )_

2. `<runAwayIfLvlBelow:X>` - if player level is X more than monster level, then monster will run away from player.  


***


### 3. Special common event  

`<cEvIfLvlNotSame:X>` - if player level > the enemy level, start common event (X = common event ID)  
⚠️ This common event start only one, when monster first time see player   

For check enemy level inside common event, use script call `this.level()`  
Example:  
![](https://github.com/KageDesu/TestRepo/blob/master/2019-10-10_16-40-51.png)

