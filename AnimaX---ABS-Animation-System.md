⚠️ Available since **Build 1230**  
⚠️ This features in _preview_* mode

* PAGE IS UNDER CONSTRUUCTION *

Alpha ABS have three animation systems

* **[Motion System](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System)**
* **[Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2)**
* **and AnimaX system (current)**

🏴󠁧󠁢󠁷󠁬󠁳󠁿 AnimaX system not works with others. You can use only one animation system in project.  
🅰️ Since AnimaX is released, _Motion System and Motion System 2 is not recommended for use_.

**AnimaX system has Demo project with animations examples**  
[Demo Project](https://www.patreon.com/posts/motion-system-2-27139149)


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


*PIC_1*

*PIC_PLUGIN_PARAMS*

Each animation set have two states:
* moving - animation when character is moving `(required)`
* idle - animation sequence when character is stay _(optional)_

*PIC_PLUGIN_PARAMS*

*PIC_2:change_states*

Each set have settings:
* One Direction?
* Frames Count
* Speed
* Repeat first frame times

*PIC_PLUGIN_PARAMS*



***

* preview - not all functions and features are implemented yet, there are limitations