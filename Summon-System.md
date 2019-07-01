⚠️ _Available since **Build 1076**_

PIC_1

# THIS PAGE IS UNDER CONSTRUCTION!!

**Demo Project:** LINK

# Information

Summoned monster this is a enemy that has `teamId:0` by default, and some special ABS parameters.   
Summoned monster will spawn from spawn map and follow the player   
For call Summon monster, uses **State** with special parameter `summon`. Until state on player, monster with him  


# How setup in project

## 1. Create Summon Monster

### Create support skill for summoning monster  

* _Support skill is optional_


PIC_5


⚠️ Use Scope `1 Ally` and Occasion 'Battle Screen`  

⚠️ Use ABS parameter `<range:3>` (or more range, **3 - minimum**)  

You can add any Effects and any Damage Type.  
For this example, i create Healing skill and name it "HealForPet"  


***

### Create new ABS enemy in Database

PIC_2

Set support skill for enemy, use `<supportSkillId:X>`, where X - skill ID  
Set looting parameter, `<canLooting:X>`, where X - 1 - can looting dead corpses, 0 - not  

_Summon monster settings from Demo Project (for example):   _

PIC_4

**Setup Condition for support skill** 

PIC_3

Add support skill to enemy *Action Patterns* and set condition for using this skill  

⚠️ You can setup any conditions, but this is **relative for player**, not for summon monster himself!  
  
⚠️ Summon monster can't use skill from <supportSkillId> on himself  


### Create 
See [Enemy Spawning](https://github.com/KageDesu/Alpha-ABS/wiki/Enemy-Spawning)

