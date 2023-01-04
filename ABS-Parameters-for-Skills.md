
 Each Alpha ABS (hereinafter AABS) skill can be one of special Type. ABS Skills have special parameters (hereinafter ABS parameters), combine that allows you create a unique spells.

⚠️ Each ABS skill **must have Type**, other ABS parameters is not necessary  

All ABS parameters and type should be added to the Skill **Note** section  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/PIC_1.png)


***


### ABS Skill Types

1) `<ABS:0>` "Instant Type" - good for melee weapons and items, but can be used on ranges too  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/2DqsOMOvKn.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/Yg5yKm3mMm.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/jeG76Q8lRK.gif)


***


2) `<ABS:1>` "Projectile\Vector Type" - good for ranged weapons like bow

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/umJ6gWdvuh.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/b72FQSjJ5t.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/xjktsNa0Mk.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/SUeoYqMJ1f.gif)


***


3) `<ABS:2>` "Circle Type" - AOE around user or point

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/ZunBHOTXFK.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/I2MX3rM0cm.gif)


***


4) `<ABS:3>` "Zone Type" - AOE at front of user

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/2e2YaC2k32.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/09H0IJ7G9c.gif)
  
**Damage Zone** (relative user direction)  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/2020-06-20_17-00-08.png)


***


### Skill or Item required setup  

1) Set `Occasion` to `Battle Screen`  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/333.png)
2) Add type `ABS:X` to Skill (or Item) `Note Section`    
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/3334.png)

### Skills Scope Settings  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/3335.png)

## <ABS:0>

| SUPPORTED SCOPES | APPLY ON
| --- | --- |
| 1 Enemy | Enemy Target
| The User | The User
| 1 Ally | Ally Target or The User
| All Allies | All allies (party members) and The User

## <ABS:1>

| SUPPORTED SCOPES | APPLY ON
| --- | --- |
| 1 Enemy | Enemies (depends on ABS parameters)  
| 1 Ally | Allies (party members)


## <ABS:2>

| SUPPORTED SCOPES | APPLY ON
| --- | --- |
| 1 Enemy | Enemies in selected map zone  
| All Enemies | Enemies around the user

## <ABS:3>

| SUPPORTED SCOPES | APPLY ON
| --- | --- |
| All Enemies | Enemies in damage zone 

***


### ABS Parameters for Skills

```js
// X - Number value
// Z - Boolean value (1 or 0)
// S - String value (without quotes)  
```
| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<reloadParam:S>` | Reloading time (after using) formula. Like `Damage Formula`, you can use: **hp, mp, tp, mhp, mmp, atk, def, mat, mdf, agi, luk, attackSpeed**. You can use math: **+ - * /** Example: `<reloadParam: agi * 2 + luk>`| formula, result in frames, 60 = 1 sec  | -
| `<img:S>` | Image for `<ABS:1>` skill. Simple image example: `<img:IceArrow>`. Animated image example: `<img:shadowBolt_4>`, where - **_4** frames count ![](https://github.com/KageDesu/TestRepo/blob/master/2020-07-05_15-40-36.png) | filename from 📁 pictures | Embedded blue arrow image
| `<castTimeFormula:S>` | Formula for calculation skill casting time. Parameters same as `<reloadParam>` | formula, result in frames, 60 = 1 sec | -
| `<motion:S>` | See [Motion System](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System) **(DEPRECATED)** | Motion Graphic Name | -
| `<motionX:S>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | Motion Graphic Name | -
| `<castMotion:S>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | Motion Graphic Name | -
| `<reloadSound:S>` | Sound for `<firearm>` weapon reloading | **SE** file name | -
| `<startSound:S>` | This sound will be played at skill usage start | **SE** file name | -
| ... | ... | ... | ...
| `<range:X>` | Max range | In map cells | 0 - for `<ABS:0>`, 6 - for `<ABS:1>` and `<ABS:2>`, 4 - for `<ABS:3>`
| `<radius:X>` | Max damage radius (AOE) ⚠️  **For `<ABS:1>` and `<ABS:2>` only** | In map cells, _5 - max_ | 0 - for `<ABS:1>`, 3 - for `<ABS:2>`
| `<directionFix:Z>` | Straight line ![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2020-07-05_0-11-29.png) ⚠️  **For `<ABS:0>` and `<ABS:1>` only** | 1 - straight line, 0 - diagonal too | 0
| `<vSpeed:X>` | `<ABS:1>` skill flying speed | - | 5
| `<reloadTime:X>` | Reloading time (after using) (instead of `<reloadParam>`) | Time in frames, 60 = 1 sec, 0 - no reloading | 0
| `<castTime:X>` | Casting time (instead of `<castTimeFormula>`)| Time in frames, 60 = 1 sec, 0 - no casting | 0
| `<castAnim:X>` | Animation that played on caster when casting skill | **Animation ID** from database, 0 - embedded one | 0
| `<stack:X>` | Multi charging skill (⚠️ works only with `<stackTime>` parameter) | charges count, _min - 2_ | 0
| `<stackTime:X>` |  **All charges stack** reload time. After each charge cooldown time be `<reloadTime>` or `<reloadParam>`, but when all charges is gone, cooldown time will be `<stackTime>` You can use this parameters with `<ammo>`, but remember ammo be decreased by 1 per each charge, not a stack. | Time in frames, 60 = 1 sec | 0
| `<ammo:X>` | Item ID that skill using like ammo  | **Item ID** from database, 0 - nothing | 0
| `<cEonUse:X>` | Common Event that called when skill is **applied on target** | Common Event ID, 0 - nothing | 0
| `<cEonStart:X>` | Common Event that called when skill is **just activated** | Common Event ID, 0 - nothing | 0
| `<noDescription:Z>` | No description from database in [Description Window](https://github.com/KageDesu/Alpha-ABS/wiki/Skill-Information-Window-JSON-Configuration) | 1 - no description, 0 - show | 0
| `<impulse:X>` | Knock back target | Distance in map cells, 0 - not | 0
| `<impulseRandom:Z>` | Knock back by `<impulse>` at random direction | 1 - random, 0 - by skill direction | 0
| `<ignoreObstacles:Z>` | Skill will be ignore `Solid` regions (fly and reach target through walls) | 1 - ignore | 0
| `<repeatDelay:X>` | Time between skill repeats, ![](https://github.com/KageDesu/TestRepo/blob/master/2020-07-05_14-46-42.png)| Time in **milliseconds**, 1000 = 1 sec| 120
| `<firearm:Z>` | ⚠️ **Only for weapons!** For creating modern firearm weapons, like guns. Using `<firearm>` weapon you will see special panel ![](https://github.com/KageDesu/TestRepo/blob/master/2020-07-05_14-50-39.png)| 1 - yes, 0 - no| 0
| `<noTarget:Z>` | Skill (or weapon) is **NOT** require target select? See [No Targets Weapons](https://github.com/KageDesu/Alpha-ABS/wiki/No-Target-Weapons) | -| 0
| `<swing:X>` | See [No Targets Weapons](https://github.com/KageDesu/Alpha-ABS/wiki/No-Target-Weapons) | - | 0
| `<pierce:X>` | See [No Targets Weapons](https://github.com/KageDesu/Alpha-ABS/wiki/No-Target-Weapons) | -| 0
| `<explosive:X>` | Area damage around target in X radius. ⚠️  **For `<ABS:1>` only** | Area damage radius in map cells, 0 - nothing | 0
| `<noCastingDelay:Z>` | Not **increase** casting time when damage taken | 1 - not increase (not delay), 0 - delay casting with any damage | 0
| ... | ... | ... | ...
| `<motionOffset:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<castMotionOffset:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<castMotionFrames:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<motionDelay:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<motionADelay:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<motionFrames:X>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| `<motionWait:Z>` | See [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2) | - | 0
| ... | ... | ... | ...
| `<landmineSkillId:X>` | [See Landmine And Traps](https://github.com/KageDesu/Alpha-ABS/wiki/Landmines-and-Traps) | - | 0
| `<landmineEventId:X>` | [See Landmine And Traps](https://github.com/KageDesu/Alpha-ABS/wiki/Landmines-and-Traps) | - | 0
| `<landmineTime:X>` | [See Landmine And Traps](https://github.com/KageDesu/Alpha-ABS/wiki/Landmines-and-Traps) | - | 0
| `<landmineTimeOnly:X>` | [See Landmine And Traps](https://github.com/KageDesu/Alpha-ABS/wiki/Landmines-and-Traps) | - | 0
| ... | ... | ... | ...
| `<noBattle:Z>` | Skill can be usable only in Battle State | 1 - only in battle, 0 - always | 0
| `<ifState:X>` | Skill can be usable if certain State on caster  | State ID or 0 - nothing| 0
| `<freeDirection:Z>` | only for <ABS:1>, <noTarget:1> skills ![](http://kdworkshop.net/wp-content/uploads/2021/04/upd1236_projMouse.gif) | 1 - projectile will shoot at cursor position (in any direction) | 0
| `<imgOffsetR:X>` | Vector <ABS:1> image offset when player turned Right  | - | 0
| `<imgOffsetL:X>` | Vector <ABS:1> image offset when player turned Left  | - | 0
| `<imgOffsetU:X>` | Vector <ABS:1> image offset when player turned Up  | - | 0
| `<imgOffsetD:X>` | Vector <ABS:1> image offset when player turned Down | - | 0


### Skills Examples  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-41-46.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-53-39.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-57-19.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-58-31.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-59-27.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_20-59-48.png)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/123/2020-07-05_21-00-00.png)

### Outer Settings  

You can setup skills parameters in .json file for economy skill Note section space, also you can inherit one skill from another with minimal changes  
See [Outer settings](https://github.com/KageDesu/Alpha-ABS/wiki/Outer-Settings)