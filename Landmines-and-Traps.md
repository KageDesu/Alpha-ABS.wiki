# THIS PAGE IS UNDER CONSTRUCTION...

⚠️ Available since Build 1090  

**Demo project**: (LINK)  
 

## Create a landmine event  

See [Enemy Spawning](https://github.com/KageDesu/Alpha-ABS/wiki/Enemy-Spawning)  

### 1. Create a new Event on Spawn Map  

First Event Page

(PIC_1)

Event must **have minimum 2 pages**. First page is empty. Second page starts when landmine activated  
⚠️ **Required**: Event Priority `Below Character` 

Second Event Page

(PIC_2)

⚠️  **Required**: Conditions `Self Switch A`  
In second page you can add some logic, but i prefer add command `Erase Event` for delete landmine from map  
Also, set event trigger: `Parallel` or `Autorun`  

Example: _In Demo project, landmine event with ID 4 uses logic with 3 event pages_  

### 2. Create landmine explosion ABS skill  

This skill uses by landmine, when it's activated  

### 3. Create landmine place on ground ABS skill  
This skill uses by player or enemy for placing landmines  

### 4. Using uAPI for placing landmines  

Using uAPI script calls you can place landmines on map, activate it, set timers, delete it. It's allow you create some kinds of traps.


