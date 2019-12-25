⚠️ Available since **Build 1155**  
⚠️ Available only in **Alpha ABS PRO**  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/1.png)

***

## Features  

1. Works on ABS and NON-ABS maps  
2. 25 items on page, support multi pages  
3. Items separated on categories  
4. From inventory you can Equip items or use it  
5. You can drag inventory window by Mouse  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/GIF_1.gif)

6. Supports items description with escape characters  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/2.png)  
![](https://github.com/KageDesu/TestRepo/blob/master/inv/3.png)  

7. You can see item assigned Skill Panel slot  

![](https://github.com/KageDesu/TestRepo/blob/master/inv/4.png)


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

![](https://github.com/KageDesu/TestRepo/blob/master/inv/5.png)

* Map Inventory?
* Map Inventory on NON ABS maps?
* Show Equipped items?
* Allow Drag?


***


## Settings  

Inventory window settings file: `data\AABS\UIMapInveentory.json`  

_By default inventory have not any sound effect at opening, you can set it to any SE, see `openInventorySE` in settings file_  



***
