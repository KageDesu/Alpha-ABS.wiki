⚠️ Available since **Build 1164**


You can add special absorb barrier for any Elements. **Barrier have self HP** and when your **attack is same element as barrier**, **Damage will go to the health of the barrier**, not the health of the enemy. Until the barrier is destroyed. _You must use the attack \ skills of another element to make the enemy vulnerable._

![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-49-13.png)

On picture you can see that "Bat" have a fire element barrier, also above the Bat HP bar you can see barrier HP bar with element icon.


### How set element barrier to enemy  

ABS Parameters (Note section):  
`<barrierElemId:X>` - where X - element ID from database  
`<barrierHp:X>` - where X - amount of barrier HP  

**Example:**  
![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-50-07.png)

This example for Fire element barrier _(by default Fire element have ID = 2 in MV database)_  

![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-50-50.png)

### How setup attack Element (Skill or Weapon)  

Skill:  
![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-51-47.png)

**or** Weapon:  
![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-52-27.png)

### How customize barrier UI  

See file 📁 data\AABS\ **AbsorbBarriers.json**, section `Parameters`

### How set different colors and icons for any element  

If Element **ID have not** special visual settings, it will be empty one (**default settings**)   

![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-54-33.png)

Open file 📁 data\AABS\ **AbsorbBarriers.json**

![](https://github.com/KageDesu/TestRepo/blob/master/2020-01-30_17-53-25.png)

**Parameters block with ID = 0 -> defaults settings**  

**Parameters blocks with ID = X -> for Element ID, where X = element ID**  
(_By default AbsorbBarriers.json have setting for Fire Element (id 2)_)

⚠️ Fields `icon` and `gaugeIcon` - pictures, must be in 📁 img\AABS\ (here)  

### Barrier Damage Mode   

⚠️ **Available since build 1166**

See plugin parameter `Piercing Damage for Absorb Barriers?`  

When **ON (true)** - > Enemies will also take remaining damage _(amount = Damage - remaining barrier HP)_, after barrier is broken

When **OFF (false)** _(by default)_ - > Enemies not take any damage, until barrier HP > 0  


***
⚠️ **Available since build 1174**

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/35138379/778042eb5161417b9c69ea45d5315c11/1.png?token-time=1586281067&token-hash=wmWVRHazAldwax9bPpb5YFZpQA2JQM_aNKeH36gTWog%3D)

### How set element barrier to Player  

The barrier is applied using **State**. It is kept until its HP is at zero, or until the state is removed (time, restriction, by damage, etc.). It depends on how you configure the state.

Add this _Note_'s to State, that should apply barrier on player:  
`<barrierElemId:X>`  
`<barrierHp:X>`  
_See above about this parameters, the same like for enemies_


***




