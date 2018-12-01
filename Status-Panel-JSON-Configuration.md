⚠️ Available since build 998 

### JSON configuration files

All JSON configuration files place: 📁 __RPG Maker MV Project__/data/AABS/

### Status Panel

![](https://github.com/KageDesu/TestRepo/blob/master/2018-12-01_18-28-03.png)

**Configuration file name**: `StatesPanelSettings.json`  
[Download default file](https://www.dropbox.com/s/n4e9wkgvljzj5to/StatesPanelSettings.json?dl=0)
_include 2 custom styles for example_

***

**Configuration file structure**: `2 required code blocks`  
1️⃣ Global Settings  
2️⃣ Settings for state  
#️⃣ ...Custom styles for states  


**Configuration elements**:   
`linesNavigation` - Number  
`statesNavigation` - Number  

1. Top, next above previous
2. Down, next below previous
3. Left
4. Right

`linesMargin` - Number, space between lines in px  
`statesMargin` - Number, space between state icons in px  

`statesPerLine` - Number, maximum states icons per one line  

`stateTimeTextPosition` - Number, time text position relative state icon  

0. Below state icon  
1. Above state icon  
2. Right   
3. Left  

`stateAfterActionText` - String, symbol instead time for `Action End removing` states  

_Other elements same: [like on this page](https://github.com/KageDesu/Alpha-ABS/wiki/Items-Notify-JSON-Configuration)_

### Custom style for State  

**You can create custom style for different states**  

⚠️ **Only for Alpha ABS Pro** version (for [Patrons](https://www.patreon.com/KageDesu) only)  

Set **unique ID** for configuration code block (`id` property, Number)  

⚠️ Code block with `id` = 0, uses for all states by default  

Add `<uiStyleId:X>` to state **Note** section, where X - style ID for this state  
![](https://github.com/KageDesu/TestRepo/blob/master/2018-12-01_18-50-03.png)





 




