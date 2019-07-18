## This page is under construction... 

⚠️ Available since Build 1082  

In common events, which you use in commands `<cEonEnd>`, `<cEonStart>`, `<cEonDeath>`, `<cEonUse>`, `<cEinBattle>`, now you can use new shortcut commands and `Battle` standard event commands block to work directly in current ABS Event.  

PIC_4
⚠️ Red - can't be used at all  

## How use Battle commands block  

PIC_7

If you choice `Entire Troop` - affected to all _in battle_ enemies on map  

PIC_8

I you choice _any other_ option (#1 for example) - affected to **current enemy** (on which a common event is used)  

### How use Conditions  

PIC_5

⚠️ Appeared - not working, only State  

### How use Control Variables  

PIC_6

The data of the **current enemy** will be used  

### Example  

PIC_9

This common event used in <cEInBattle> parameter. Each second enemy check his health and apply state to self, if health is low. Then, using `this.clearBattleEventE()`, common event stops works.  

## How set hint picture