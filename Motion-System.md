![](https://github.com/KageDesu/TestRepo/blob/master/MotionSystem.png)

_Since Build 965 Alpha ABS supports improved motion system for weapons_

⚠️⚠️⚠️ _Since Build 1050 **DEPRECATED**, use:_ [Motion System 2](https://github.com/KageDesu/Alpha-ABS/wiki/Motion-System-2)
***

## 1. Create Sprite Sheet for motion

* Sprites for motions must be in  📁 **img/characters**
* Sprite name structure: **zmotion_**_$actor_**_**_$index_**_**_$motionName_  
    where `$actor` - file name with actor graphics  
    `$index` - index of actor on this graphic file
    `$motionName`  - name of this motion (for use in game)  
Example: **zmotion_Actor1_0_Bow**.png - motion graphic file for Harold with Bow    
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_20-11-34.png)

**Sprite file structure**  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_18-27-54.png)

## 2. Using motion in game

 * Add `<motion:$motionName>` to weapon **Note** section
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_17-32-03.png)

 * If you need adjust Y of motion image, use `<motionOffset:X>`, where X - offset in **pixels** for Y coordinate  


## 3. Using motions with Enemies 👹 

 * Add `<motion:1>` to the enemy **Note** section  
 * Motion image structure and name is same, but **one difference**! ⚠️ _$motionName_ must be **main**  
 Example: **zmotion_Monster_0_main.png**
  
[Demo Project](https://www.patreon.com/posts/22125299)
