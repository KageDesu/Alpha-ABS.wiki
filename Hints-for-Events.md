⚠️ Available since Build 1082  
⚠️ Only for **Alpha ABS Pro**! 

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/1.jpg)  

***

## How set hint picture

Add `pictureHint NAME` comment to event with picture NAME (without quotes), picture must be in 📁 img\pictures  

Example:  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/2.png)  

***

## How set hint message

Add `messageHint ID` comment to event with **hint ID** (without quotes) from 📁 **data\AABS\EventsHints.json**  

## How create new hint message  

Open file 📁 data\AABS\ **EventsHints.json** with any text editor  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/PICS2/3.png)  

Copy and paste new block, set **unique ID** and change parameters what you want    

[Download default EventHints.json](https://www.dropbox.com/s/vaq7m7mtu5yfwjc/EventsHints.json?dl=0)  

### Message parameters

`textSize` - font size  
`background` - 0 - border, 1 - dim  
`fontFace` - font name or `null` for default  
`text` - message text, support some escape characters like in-game messages  
`isManualSize` - if **false**, window _size will be calculated automatically_ and parameters `width`, `height` will be added to calculation results  
⚠️ _Automatic size calculation is very inaccurate_  
if **true** - window size be from `width` and `height` parameters  

***

* ⚠️ Only one type of Hint allowed on Event (message or picture)   
* ⚠️ Each Event page can have its own hint  
* ⚠️ Works on ABS events and default events  
