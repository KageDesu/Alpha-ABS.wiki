**⚠️ Available since Build 1194**  
**⚠️ Only for Alpha ABS Pro!**

### This feature allows you add to some words addition information. Very helpful in creating game quests.

![](https://github.com/KageDesu/TestRepo/blob/master/1194/2020-06-17_16-15-08.png)

### How create new Linked Message  

Open file 📁 data\AABS\ **EventsHints.json** with any text editor

![](https://github.com/KageDesu/TestRepo/blob/master/1194/1.png)

Copy and paste new block, set unique ID and change parameters what you want

Parameters list you can find [here](https://github.com/KageDesu/Alpha-ABS/wiki/Hints-for-Events)  

[Download default EventHints.json](https://www.dropbox.com/s/vaq7m7mtu5yfwjc/EventsHints.json?dl=0) 

### How set created information to any word in messages  

Use pair escape-code **\TM**
`\TM[ID]WORD\TM`  

ID - it's information ID from EventsHints.json  
WORD - it's word you want show this extra information when hovered    

**Example**  
>Can you bring me \C[1]\TM[linkExample][Magic Shard]\TM\C[0]?  
>\TM[slime]Slime\TM is very dangerous monster

