⚠️ Available since Build 1110

New ABS parameters for skills, items, weapons and enemies: `<outer>` and `<outer:X>`   

Allows you load settings from .JSON files instead write it in NOTE section.  

***

### How use <outer>

For example: You have skill (**id 31**) with many settings, it's not very useful  
![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/29909631/12d642a6438c4725a833e72f0ff5de56/1.png?token-time=1570492800&token-hash=Js8gS3wxhOXntR8hKiUvs8yiTnJFeuGBKL7CDhLeal8%3D)

You can add all this settings in .JSON file _(for skill: AASkills.json)_  
![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/29909631/516eb6afdca6459daed9196b45cff0f4/1.png?token-time=1570492800&token-hash=CJ7OOu1c2eb7zD1_vaHSLHPWGZwrjF5iNcjlgVONx3c%3D)

⚠️ Don't forget `id` field with skill ID, field `ABS` not needed  

Then use new <outer> parameter in Note section for this skill (**id 31**)

![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/29909631/b7db5c0aa5834ca49589004d6c7c5deb/1.png?token-time=1570492800&token-hash=_EMiuhleCG3pN2dW7znaRj4KFAMsmgW7WAxp7ZOMDgg%3D)

⚠️ ABS parameter **<ABS:X>** - required too  

### How use <outer:X>

**You can load settings from skill with another ID and change something for new one**  

For example: Skill with **id 54** loaded parameters from skill with **id 30** and change only one parameter `range`  
![](https://c10.patreonusercontent.com/3/eyJwIjoxfQ%3D%3D/patreon-media/p/post/29909631/6521e10b485140cb854b61c73b94d64e/1.png?token-time=1570492800&token-hash=VviG5Nkd88wKp8VeA-v2n6pOpUbjW6li5kenC6MkpQE%3D)

***
Use four JSON files in 📁 data\AABS  
  
* AAEnemies.json 
* AAItems.json
* AASkills.json
* AAWeapons.json


