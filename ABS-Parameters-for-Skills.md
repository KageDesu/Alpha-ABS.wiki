**PAGE IS UNDER CONSTRUCTION**  

  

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
// S - String value
```
| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<reloadParam:S>` | desc | val | 0
| `<img:S>` | desc | val | 0
| `<castTimeFormula:S>` | desc | val | 0
| `<motion:S>` | desc | val | 0
| `<motionX:S>` | desc | val | 0
| `<castMotion:S>` | desc | val | 0
| `<reloadSound:S>` | desc | val | 0
| ... | ... | ... | ...
| `<range:X>` | desc | val | 0
| `<radius:X>` | desc | val | 0
| `<directionFix:Z>` | desc | val | 0
| `<vSpeed:X>` | desc | val | 0
| `<reloadTime:X>` | desc | val | 0
| `<castTime:X>` | desc | val | 0
| `<castAnim:X>` | desc | val | 0
| `<needTarget:Z>` | desc | val | 0
| `<stack:X>` | desc | val | 0
| `<stackTime:X>` | desc | val | 0
| `<ammo:X>` | desc | val | 0
| `<cEonUse:X>` | desc | val | 0
| `<cEonStart:X>` | desc | val | 0
| `<noDescription:Z>` | desc | val | 0
| `<impulse:X>` | desc | val | 0
| `<impulseRandom:Z>` | desc | val | 0
| `<ignoreObstacles:Z>` | desc | val | 0
| `<repeatDelay:X>` | desc | val | 0
| `<firearm:Z>` | desc | val | 0
| `<noTarget:Z>` | desc | val | 0
| `<swing:X>` | desc | val | 0
| `<pierce:X>` | desc | val | 0
| `<explosive:X>` | desc | val | 0
| `<noCastingDelay:Z>` | desc | val | 0
| ... | ... | ... | ...
| `<motionOffset:X>` | desc | val | 0
| `<castMotionOffset:X>` | desc | val | 0
| `<castMotionFrames:X>` | desc | val | 0
| `<motionDelay:X>` | desc | val | 0
| `<motionADelay:X>` | desc | val | 0
| `<motionFrames:X>` | desc | val | 0
| `<motionWait:Z>` | desc | val | 0
| ... | ... | ... | ...
| `<landmineSkillId:X>` | desc | val | 0
| `<landmineEventId:X>` | desc | val | 0
| `<landmineTime:X>` | desc | val | 0
| `<landmineTimeOnly:X>` | desc | val | 0


### Skills Examples  


