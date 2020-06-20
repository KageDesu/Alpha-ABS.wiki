**PAGE IS UNDER CONSTRUCTION **

Each Alpha ABS (hereinafter AABS) skill can be one of special Type. ABS Skills have special parameters (hereinafter ABS parameters), combine that allows you create a unique spells.

⚠️ Each ABS skill **must have Type**, other ABS parameters is not necessary  

All ABS parameters and type should be added to the Skill **Note** section  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/PIC_1.png)

### ABS Skill Types

1) `<ABS:0>` "Instant Type" - good for melee weapons and items, but can be used on ranges too  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/2DqsOMOvKn.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/Yg5yKm3mMm.gif)
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/jeG76Q8lRK.gif)

2) `<ABS:1>` "Projectile\Vector Type" - good for ranged weapons like bow

GIF_3 (Bow)
GIF_4 (Target moving vector)
GIF_5 (No target pierce vector)
GIF_6 (Zone select Vector)

3) `<ABS:2>` "Circle Type" - AOE around user or point

GIF_7 (Around user)
GIF_8 (Zone Select)

4) `<ABS:3>` "Zone Type" - AOE at front of user

GIF_9 (ZONE)
PIC_X (rectangle of damage)

### Skill or Item required setup  

1) Occasion (PIC)
2) Add <ABS:X> to Note

### Skill Scopes Settings  

(Common PIC - what is scope)

Scope table

### ABS Parameters for Skills

```js
// X - Number value
// Z - Boolean value (1 or 0)
// S - String value
```
| Parameter | Description | Values | Default
| --- | --- | --- | --- |
| `<viewRadius:X>` | on how many map cells sees enemy | cells count | 5



