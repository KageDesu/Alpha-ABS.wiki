⚠️ **Actual for Build 1142 and above**  


The plugin allows several ways to control what happens to the game if the player dies in battle (on the `<ABS>` map)  


***


**Plugin parameters**  
![](https://github.com/KageDesu/TestRepo/blob/master/2019-11-22_13-17-20.png)

* `Game Over Map ID` **- map where player will transferred if died.**  
If you set parameter to 0 (or `<ABS>` map ID) -> GameOver screen  

* `Transfer character direction` and `Game Over Map Position` - **allows specify coordinates and direction after transferring**

* `Game Over Common Event` - **common event ID, this common event will be started when player death (on same map)**  
* `After Death Common Event` - **this common event will be started after transferring complete (on game over map)**  

⚠️ If you set `Game Over Map ID` to 0, but set some ID in `Game Over Common Event`, game not will go to the GameOver screen  



 

