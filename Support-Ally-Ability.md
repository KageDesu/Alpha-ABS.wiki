⚠️ Available since **Build 1174**  

Enemies can support each other **in battle** (power up or healing skills)  


## How create a support ABS Skill  

Create ABS skill with `Scope` = **1 Ally**  

![](https://github.com/KageDesu/TestRepo/raw/master/wiki/PICS/5.jpg)
_(This example picture from Summon System)_

## How add support ABS skill to enemy


1. Add skill to Enemy in database _(Action Patterns)_, and setup _Condition_ for use
2. Add ABS Parameter `<supportSkillId:X>`, where X - support skill ID  


![](https://github.com/KageDesu/TestRepo/raw/master/wiki/PICS/2.jpg)
_(This example picture from Summon System, you don't need add canLooting parameter)_


⚠️ Can be only one support skill for enemy  

## Scopes difference  

⚠️ The Enemy doesn't use the support skill on itself


If you want create skill that enemy will use on itself, `Scope` must be **The User** and you don't need `<supportSkillId:X>` ABS parameter  


If you want, for example, that monster know how heal himself and other, you must create two skills. One with `Scope`: **1 Ally**, second with `Scope`: **The User**. And first skill ID must be in `<supportSkillId:X>` ABS parameter  


***

This support ability works the same like for Summoning monster, see [Summon System](https://github.com/KageDesu/Alpha-ABS/wiki/Summon-System/_edit#1-create-summon-monster)

