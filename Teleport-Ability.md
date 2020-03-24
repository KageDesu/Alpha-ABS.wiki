⚠️ Available since **Build 1174**  

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/35138379/641f5ce4e32a4ea29baddb540f6cba68/1.gif?token-time=1586282249&token-hash=hOa3kQGeQIN5RUzX1GN0U8xzLt9_t5Upug2a1r8twak%3D)

Enemies can use teleport for quickly reduce the distance with target (Or quickly increase the distance).  

***

## How add Teleport Ability to Enemy

**Add for enemy next ABS Parameters:**

1. Teleport to target:  
`<teleportDist:X>`, where X - max teleport distance in map cells  

2. Teleport from target (when escaping):  
`<teleportOut:X>`, where X - max teleport distance in map cells  
`<escapeOnBattle:1>` - see [ABS Parameters for enemies](https://github.com/KageDesu/Alpha-ABS/wiki/ABS-Parameters-for-enemies)  

3. Teleport execute chance:  
`<teleportRate:X>`, where X - chance in %, _by default 100_  

4. Teleport cooldown time: (time between each teleport use)  
`<teleportRest:X>`, where X - time in **seconds**, _by default 3_  

**You can use all this parameters together**  

***

For change teleport animation, see `Teleport Animation` plugin parameter  

