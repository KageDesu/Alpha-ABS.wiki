⚠️ Available since build 1036  
⚠️ Available only for **Alpha ABS Pro**

### JSON configuration files

All JSON configuration files place: 📁 __RPG Maker MV Project__/data/AABS/

### Skilll Information Window

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2019-03-15_16-28-12.png)

**Configuration file name**: `UISpellInfo.json`  
[Download default file](https://www.dropbox.com/s/v8nkmvs7w9qlpm8/UISpellInfo.json?dl=0)

***

**Configuration file structure**: `commands and elements`  
1️⃣ Information is written using commands  
2️⃣ All elements has own style settings in `elements` section  

You can change commands queue, remove commands, add commands  

**Default queue command (for example)**  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2019-03-15_17-25-24.png)

### Command list
* `["NextLine",DY]` - go to the next line, X = 0, Y = DY
* `["MoveX", DX]` - move X to DX pixels
* `["Separator", [T, B]]` - draw line, with offsets T, B (top, bottom) in pixels

_After next commands, new line added automatically_  
* `["Name"]` - draw skill name  
* `["TargetType"]` - draw skill requirements for target (need target, for user, etc)  
* `["Cost"]` - draw skill cost (tp and mp)
* `["Range"]` - draw skill range
* `["Radius"]` - draw skill effect radius
* `["Repeats"]` - draw skill repeats on target count
* `["CastTime"]` - draw skill casting time (in seconds)
* `["ReloadTime"]` - draw skill cool down time (in seconds)
* `["AmmoName"]` - draw skill required ammo name
* `["AmmoCount"]` - draw how required ammo you has
* `["StackCount"]`
* `["StackReloadTime"]`
* `["Damage"]` - draw damage type (HP, MP) and value
* `["Description"]` - draw description  
  
⚠️ if the skill does not meet the command conditions, command will be ignored  
_for example "AmmoName" been ignored for skill without ammo usage_  

### Extended description  

⚠️ Available since Build 1158

If you set **plugin parameter** `Use skill info with extended description` to ON, you can use **escape-characters** (\I, \C, etc) in skill\item description  

When `Use skill info with extended description` is **ON**  
![](https://github.com/KageDesu/TestRepo/blob/master/inv/Game_u7fa9gmXin.png)

When `Use skill info with extended description` is **OFF**   
![](https://github.com/KageDesu/TestRepo/blob/master/inv/Game_SBXiiybH3Y.png)

