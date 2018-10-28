⚠️ Only for **build 965** and above  
⚠️ <ABS:1> weapons and **skills** supports from **build 980**  

`No Target weapon` - weapon that don't need a selected target and don't using  auto attack.   
For perform attack you need press _Attack_ (⌨️ `A`) (or left 🖱  click on enemy or control panel attack button)
  
[Demo on YouTube](https://youtu.be/BdO0Fr-aqq0)

***

### How create no target weapon

* Add two ABS parameters for weapon **Note** section
`<ABS:0>`
`<noTarget:1>`  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_17-46-31.png)

⚠️ * _noTarget works with <ABS:0> and <ABS:1> weapons type_

Weapon will be hit enemy in front of you:
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_21-23-30.png)

* Adjust `Attack speed` if you like _(optional)_

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_21-13-21.png)


### Addition ABS parameters

`<range:X>` - X - attack distance in map cells. You can create short and long distance weapons, like Spear or Bow.  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_21-21-40.png)

`<pierce:1>` - weapon with pierce effect, hits **all enemies** in range (⚠️ using only in pair with `range`)  
If you want to limit piercing targets, use `<pierce:X>`, where X - maximum of targets can be pierced at row  

![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_21-22-11.png)

`<swing:1>` - weapon with swing damage effect, hits all enemies in front and front nearby of you (max 3 enemies in line)  
![](https://github.com/KageDesu/TestRepo/blob/master/wiki/2018-10-17_21-22-42.png)


* ⚠️ `<swing:1>` and `<range:X>` not compatible together!  

[Demo Project](https://www.patreon.com/posts/22125299)
  
⚠️ **From build 980 you can set `<noTarget:1>` and `<pierce:X>` parameters to `<ABS:1>` skills!**  