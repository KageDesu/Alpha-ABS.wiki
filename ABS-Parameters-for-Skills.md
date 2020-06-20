**PAGE IS UNDER CONSTRUCTION**  

  

Each Alpha ABS (hereinafter AABS) skill can be one of special Type. ABS Skills have special parameters (hereinafter ABS parameters), combine that allows you create a unique spells.

⚠️ Each ABS skill **must have Type**, other ABS parameters is not necessary  

All ABS parameters and type should be added to the Skill **Note** section  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/SKILLS/PIC_1.png)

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



