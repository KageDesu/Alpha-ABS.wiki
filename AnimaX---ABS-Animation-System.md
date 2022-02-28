⚠️ Available since **Build 1230**  


Alpha ABS have three animation systems

* **[Motion System](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System)**
* **[Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2)**
* **and AnimaX system (current)**

🏴󠁧󠁢󠁷󠁬󠁳󠁿 AnimaX system not works with others. You can use only one animation system in project.  
🅰️ Since AnimaX is released, _Motion System and Motion System 2 is not recommended for use_.

**AnimaX system has Demo project with animations examples**  
[Demo Project](https://www.patreon.com/posts/alpha-abs-build-45314702)


## Features

*  Idle animations
*  Attack and skills animations
*  Battle state animations
*  Defense stance animations _(player only)_
*  Support party members
*  Support ABS and NON-ABS maps
*  Support enemies
*  Dead state animations _(enemies only)_
*  Changing animation sets during game depends on equipment
*  Flexible settings in plugin parameters for each animation
*  Quick animations states (sets) change during game

AnimaX require only main movement animation per character, attack, skills, idle, stances - it's all optional elements.

## Overview

By default each ABS character have three animation sets:
* Base - for movement `(required)`
* inBattle - for movement in battle (with weapon in hands) _(optional)_
* Dead - for enemy dead corpses _(optional)_ (not used for player and party characters yet)  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/1.png)


Each animation set have two states:
* moving - animation when character is moving `(required)`
* idle - animation sequence when character is stay _(optional)_

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/2.png)

_Idle animation example_  
![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/Idle.gif)

AnimaX automatically changing animation sets (from Base to InBattle) and states (from Moving to Idle)  

_Set change example_  
![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/inBattleState.gif)



Each set have settings:
* One Direction?
* Frames Count
* Speed
* Repeat first frame times

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/3.png)


***

## Create new animation

First, you should add animation with **unique ID** to `Animations List`  
_Animations List you can find in Plugin Parameters_

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/7.png)

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/9.png)

ID will be using for folder name and as refer to animation from character (enemy) Note's  


Then you should setup `Base` state (it's required). Other states is optional.  
In `Base` states you should setup parameters for `Movement` animation.  
`Idle` - it's optional.  

***

## Create default actions

Each animation set have own animation `Actions`, all actions it's optional

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/4.png)

Action have settings:
* Action Name - action name
* Settings - animation settings (same as animation set settings)

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/5.png)

Alpha ABS have three default actions:  
* Attack - when character (enemy) is attacking
* Defense - when character is go to the [defense stance](https://github.com/KageDesu/Alpha-ABS/wiki/Defense-Stance-(Shield-Block))
* Skill - when character (enemy) is use skill _(without own specified Action)_

Defense action - is _looped_, and works only when character is not moving  

All other actions is played once, _when action is playing character can't moving  _

_Attack example_  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/Attack.gif)

_Defense example_  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/Defense.gif)

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/6.png)  
_(this screenshot from AnimaX Demo project)_

You can create own actions and assign them to the skills vie Note

***

## Create custom actions for skills

1. Add new action to animation set with unique Name (Action Name field)
2. Assign action call to the skill via Note, add ABS parameter `animaXAction:NAME`,  
where NAME - Action Name  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/13.png)

***

## Set animation to characters

Add ABS parameter `<xAnima:NAME>` to Actor's Note section  

Where NAME - it's default animation set name for character (without any equipment)  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/14.png)

***

## Folder and Files

Root folder for animations is 📁 **img\charactersAA**
_(you should create folder `charactersAA`)_

Then you create folder 📁 for animation and name it as animation ID
_For example: Harold_

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/8.png)

In folder 📁 _Harold_, you should create two folders: `actions` and `inBattle`

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/10.png)

In folder 📁  _Harold_ should be images for `Base` set movement and idle  

Naming rules:
* Idle_DIRECTION_FRAME.png  
* Move_DIRECTION_FRAME.png  

Supported directions:
* D - down
* L - left
* R - right
* U - up
* DL - down left (diagonal)
* DR - down right (diagonal)
* UL - up left (diagonal)
* UR - up right (diagonal)

⚠️ For using diagonal sprites set Animation set parameter `Is Support Diagonal?` to ON (true). Plugin parameter `Use diagonal movement?` should be ON (true)  

⚠️ In movement animation, **frame 0 - always only visible when characters is stopped (stay still)**
When character **is walking**, _frames from 1 to last is repeating_.
**This rule for all animations that start with `Move_`**

All other animations: `Idle_` and any action just **repeating from 0 to last frame**  

File name example: Move_D_4 - moving animation, when character walking down, 4 frame


In folder 📁 _Harold_/inBattle should be images for `inBattle` set movement and idle  

Naming rules is same  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/11.png)

In folder 📁 _Harold_/actions should be images for all actions that you setup in Plugin Parameters for this animation set _(Harold)_

Naming rules:
* ACTION_DIRECTION_FRAME.png  

All actions animation playing from 0 to last frame  
⚠️ `Defense` action have special rule, this is looping animation, repeating frames until character is out from `defense stance`  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/12.png)

***

## Changing sets by equipment's

Add ABS parameter `xAnimaSet:POSTFIX` to equipment  

You should create animation set for this equipment with proper unique ID = CHARACTER_ANIMATION_SET_NAME + POSTFIX  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/15.png)

If you character have animation set with name `Harold`, your equipment postfix is `Sword`, you should create
animation set with name `Harold_Sword`  

![](https://github.com/KageDesu/TestRepo/blob/master/AnimaX_wiki/16.png)


***


⚠️ Build 1236 update

### Set animation to event

Add comment `XA:NAME` to event page.  
If you switch event page to page without `XA:` comment, animation will be reset  
For change animation switch event page to page with another comment `XA:NAME`  

![](http://kdworkshop.net/wp-content/uploads/2021/03/2021-03-19_16-53-45.png)

### Add extra layers to character  

**1. With equipment’s**  
Add Note `<xAnimaLayer:NAME>` – layer frames will be loaded from img\charactersAA\CommonLayers\NAME\  

Or Note `<xAnimaLayerRelative:NAME>`  

**What is Relative means?**  
Layer will be loaded not from CommonLayers, but from character current animation folder  
_Example_: If you character have animation set with name Harold, your layer name is Hat, you should create folder Harold\Layers\Hat\   
It’s allows you create different frame images for different characters of same layer  
  
**2. With plugin commands:**  

- `ChangePlayerAnimationSet NAME`  

       Where NAME - animation settings from Animations List plugin parameter

- `ResetPlayerAnimationSet`  

       Where NAME - animation settings from Animations List plugin parameter
       Example: StartLockpicking 1

- `PlayAnimationAction ACTION_NAME CHAR_ID IS_LOOP IS_WAIT`  

       Where ACTION_NAME - animation action name
       (should be defined for character current animation)
       CHAR_ID - 0 for player, -1 for this event or number = event ID
       IS_LOOP - true of false
       IS_WAIT - true of false
       (wait until animation is end before next event command)

- `StopAnimationAction CHAR_ID`  

- `AddAnimaLayer CHAR_ID LAYER_NAME IS_RELATIVE`  

- `RemoveAnimaLayer CHAR_ID LAYER_NAME`  

- `ClearAnimaLayers CHAR_ID`  

***

⚠️ Build 1248 update

In **Dead** state, `Idle` animation not looping anymore, now it's play from 0 frame to last then stops on last frame.  

***

* preview - not all functions and features are implemented yet, there are limitations