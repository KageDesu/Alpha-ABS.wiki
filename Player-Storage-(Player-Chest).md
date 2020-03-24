⚠️ Available since **Build 1164**  
⚠️ Available only in **Alpha ABS PRO**


**Based on** [Visual Chests](https://github.com/KageDesu/Alpha-ABS/wiki/Visual-Chests-System)  

![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_19-36-17.png)

Special chest in which the player can move items from the inventory to temporary storage and take them back  

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/33394089/f0c2ae8bb1ff4b5498c9286ba76a97e0/1.gif?token-time=1581552000&token-hash=ui6dzW_uWrlbzYBsAYsTsLlBghKDBd6cIJKSB-JEfKc%3D)



For open player chest, use plugin command: `ABS UserChest`

Configuration file: data\AABS\ **UIUserChest.json**  

⚠️ **Restrictions**:
 - You can't put Equipped Items to Storage  
 - You can't put Key Items to Storage  

***

⚠️ Available since Build 1174

**Extra Script Calls:** (see [uAPI](https://github.com/KageDesu/Alpha-ABS/wiki/Script--Calls-API) )

`uAPI.addWeaponInPlayerStorage(id, count)` - put weapon (by ID) in player storage  
`uAPI.addItemInPlayerStorage(id, count)` - put item (by ID) in player storage  
`uAPI.addArmorInPlayerStorage(id, count)` - put armor (by ID) in player storage  
`uAPI.moveEquipedItemsToStorage()` - move all player equipped items to storage  
`uAPI.moveAllItemsToStorage()` - move all player (party) items to storage  
`uAPI.clearPlayerStorage()` - delete all items from storage  




***