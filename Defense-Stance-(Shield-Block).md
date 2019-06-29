⚠️ Available since Build 1058

![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_13-39-40.png)

Allows the player to take a **defense stance** in which a **special state** is applied to him. In defense stance player can moving, but _can't  attack or use skills\items_. 

**Special state** depends on Shield that player has.

## How create state for shield

For example i will use default MV state with ID 2 (Guard)  

You can configurate state as you like, add any traits, ⚠️ but it must have required **Removal Conditions** for proper work with shield! ⚠️ 

**Removal Conditions** must be like on picture:  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_13-42-35.png)


## How assign state for shield

![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_13-42-14.png)  

Add to Shield Note:  
`<blockState:ID>` - where ID - id of state, which will be added in defense stance  
`<motionX: NAME>` - motion graphics for defense stance with this shield  

Motion graphic file must be in
📁 img/AMotions/

**File name structure:**

actor_$NAME_$actor_$index  
where $actor - file name with actor graphics  
$index - index of actor on this graphic file  
$NAME - name, which you use in <motionX> notetag    

Example:  
_actor_SimpleShield_Actor1_0.png_  
![](https://github.com/KageDesu/TestRepo/blob/master/actor_SimpleShield_Actor1_0.png)  

[Download example file](https://www.dropbox.com/s/2a119hqzj5yrku6/actor_SimpleShield_Actor1_0.png?dl=0)

(For more info about motions, see: [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2))

## How use it

When you equip shield with `<blockState>`, **Shield** button appear on UI  
![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_14-14-00.png)

Press this button or <kbd>v</kbd> to turn **defense stance**  

![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_13-38-45.png)

Press again to quit **defense stance**.  
If you press `Attack` or some skill\item, defense stance gone automatically  

⚠️ **defense stance** has basic cooldown, 1 second. _It's cannot be changes for technical reasons_  
  
![](https://github.com/KageDesu/TestRepo/blob/master/2019-06-07_13-40-23.png)

## Configuration

For configurate Defense stance cooldown timer UI, see 📁 data\AABS\UIShieldTimer.json  

For change default <kbd>z</kbd> key, see 📁 data\AABS\KeyBinding.json, **"Shield"** option  

For change button settings, see 📁 data\AABS\UIButtons.json, section with name **"shield"**  

