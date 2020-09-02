⚠️ Available since **Build 1155**  
⚠️ Available only in **Alpha ABS PRO**  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/1.png)

Also, see [Visual Chests System](https://github.com/KageDesu/Alpha-ABS/wiki/Visual-Chests-System)


***

## Features  

1. **Works on ABS and NON-ABS maps**  
2. **25 items on page, support multi pages**  
3. **Items separated on categories**  
4. **From inventory you can Equip items or use it**  
5. **You can drag inventory window by Mouse**  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/GIF_1.gif)

6. **Supports items description with escape characters**  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/2.png)  
![](https://github.com/KageDesu/TestRepo/blob/master/inv/3.png)  

7. **You can see item assigned Skill Panel slot**  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/4.png)

8. **You can assign item to Skill Panel slot**

![](https://github.com/KageDesu/TestRepo/blob/master/inv/FavItem.gif)

Just hover item by mouse, then press <kbd>1</kbd>...<kbd>8</kbd> (by default)  

9. **You can assign weapon to Favorite Weapons Circle**   

![](https://github.com/KageDesu/TestRepo/blob/master/inv/FavWeapo.gif)

![](https://github.com/KageDesu/TestRepo/blob/master/inv/Game_dgIsrgeXWv.png)

Just hover weapon by mouse, then press <kbd>w</kbd>, <kbd>s</kbd>, <kbd>d</kbd>, <kbd>a</kbd> (by default)  


***


## Control  

<kbd>I</kbd> - open\close inventory  _(you can change key, see `data\AABS\KeyBinding.json`)_  

**uAPI Script Calls:**  
* `uAPI.inventoryOff` - disable inventory (player can't open it by key)    
* `uAPI.inventoryOn` - enable inventory  
* `uAPI.openInventory` - open inventory window   
* `uAPI.closeInventory` - close inventory window  


***


## Plugin Parameters  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/RPGMV_mytboAaHYR.png)

* Map Inventory?
* Map Inventory on NON ABS maps?
* Show Equipped items?
* Allow Drag?  
* Sort Equipment's?  
* Sort Items?  
* Store items in chest? -> If `TRUE` you can move items from inventory to any [Visual Chest](https://github.com/KageDesu/Alpha-ABS/wiki/Visual-Chests-System)
* Auto Inventory Refresh?  
* Allow Party Selector?  -> If `TRUE`, you can select actor when using item  
![](https://github.com/KageDesu/TestRepo/blob/master/2020-05-29_14-52-41.png)

***

## Custom Items Types  

For change Type to any item\weapon\armor, use ABS Parameters: **aItemType**, **aItemTypeColor**  

Example:  
`<aItemType: ammo>`  
`<aItemTypeColor: #ba9059>`

![](https://github.com/KageDesu/TestRepo/blob/master/inv/RPGMV_0DafJ2r9BB.png)

![](https://github.com/KageDesu/TestRepo/blob/master/inv/Game_DFoit4nMqN.png)

***

## Weight System  

⚠️ Available since build **1198** (Map Inventory version 1.3.1 and above)  

![](https://github.com/KageDesu/TestRepo/blob/master/1198/2020-07-25_16-41-02.png)

To use weight system, set plugin parameter `Use items weight system?` to `ON` (true)  
Also, set variable number to plugin parameter `Maximum Weight Var ID`, value from this variable will be used as maximum party weight capacity  

![](https://github.com/KageDesu/TestRepo/blob/master/1198/2020-07-25_16-42-57.png)

Each item have own weight, you can see weight in description  

![](https://github.com/KageDesu/TestRepo/blob/master/1198/2020-07-25_16-41-34.png)

By default all items have weight = 1, but you can set certain weight to certain item, add `<weight:X>` to item Note  

![](https://github.com/KageDesu/TestRepo/blob/master/1198/2020-07-25_16-42-13.png)

You can make equipment, that extend max weight capacity, add `<weightStore:X>` to equipment Note  

![](https://github.com/KageDesu/TestRepo/blob/master/1198/2020-07-25_16-42-31.png)


**Script Calls:**
* `uAPI.maxWeight`
* `uAPI.currentWeight`
* `uAPI.isOverWeight`

  

***

## Settings  

Inventory window settings file: `data\AABS\UIMapInventory.json`  

_By default inventory have not any sound effect at opening, you can set it to any SE, see `openInventorySE` in settings file_  

## How hide certain category

Open settings file: `data\AABS\UIMapInventory.json` and find block `availableCategories`  

![](https://github.com/KageDesu/TestRepo/blob/master/1194/5.png)

Change from `true` to `false` on category that you don't want to show  

⚠️ Don't forget tune up categories position, because if you hide one of category, they not be centered anymore  
For tune up categories position find `categoryButtonsMarginX` parameter in settings file and change the value  

***

## Items Quality System

For activate, set plugin parameter `Allow Item Quality System?` to ON (true)  

![](https://github.com/KageDesu/TestRepo/blob/master/1200/QualitySystem.png?raw=true)

For edit quality levels, open file 📁 data\AABS\UIMapInventory.json and find `QualitySystem` block  
You can edit colors, titles or add new quality levels  

For change images or add new, open folder 📁 img\AABS\
File naming rule `QualityLevel_X.png`, where X - quality level  

For set quality level for item, add `<itemRare:X>` to Note. Where X - quality level  


***