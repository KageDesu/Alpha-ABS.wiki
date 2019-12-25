⚠️ Available since **Build 1155**  
⚠️ Available only in **Alpha ABS PRO**  

PIC_1

***

## Features  

1. Works on ABS and NON-ABS maps  
2. 25 items on page, support multi pages  
3. Items separated on categories  
4. From inventory you can Equip items or use it  
5. You can drag inventory window by Mouse  

GIF_1

6. Supports items description with escape characters  

PIC_2 
PIC_3

7. You can see item assigned Skill Panel slot  

PIC_4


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

PIC_5  

* Map Inventory?
* Map Inventory on NON ABS maps?
* Show Equipped items?
* Allow Drag?


***


## Settings  

Inventory window settings file: `data\AABS\UIMapInveentory.json`  

_By default inventory have not any sound effect at opening, you can set it to any SE, see `openInventorySE` in settings file_  



***
