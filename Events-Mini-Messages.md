⚠️ Available since Build 1086   
⚠️ Only for **Alpha ABS Pro**! 

![](https://github.com/KageDesu/TestRepo/blob/master/MiniMessagesTitle.png)

***

For **show mini message** about Event (or ABS Event) use **Script Calls**:  
`uAPI.showMiniText(eventId, "text", colorIndex)`  
`this.showMiniText("text", colorIndex)` 

Example:  
> uAPI.showMiniText(32, "Hello World", 2)  
> this.showMiniText("For current Event", 0)

For player, use 0 instead `eventId`, example:  
> uAPI.showMiniText(0, "For Player", 5)   

⚠️ Maximum text length = 20 characters  

