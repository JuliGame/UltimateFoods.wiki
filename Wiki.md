# **UltimateFoods - Wiki**

# **Description**
UltimateFoods is a plugin which will allow you to add, customize and configure custom meals to your liking.
It currently has more than 230 different types of food and consumables.

![](https://i.imgur.com/vFke8SI.png)

# **Commands**
![](https://i.imgur.com/D3UIdzY.png)

# **Permissions**
1. Permission for meals:
2. uf.get - Allows you to grant food to the user
3. uf.help - It will allow you to see the list of available commands
4. uf.menu - It will allow you to see the list of categories and meals.
5. uf.reload - It will allow you to reload the plugin and its settings
6. You can add different permissions to each food from the food.json configuration file

# **Resourcepack**
You can download the Resourcepack via the Link in the **config.json** File within the plugin settings.

# **Editing the resource pack**
_In case of adding new textures for food within the plugin, you must download the Resourcepack that the plugin provides by default. (This can be found in the plugin configuration file)._
_Then we must download it and add our new Textures as CustomModelData._
_Once the textures are added, you can implement them as follows:_

# **Create new meals and categories**
To do this, we must first go to the Plugin configuration, then we will go to the folder named **"Categories".**
We'll create a folder named what we want our category to be called. **(In this case the plugin already comes with several categories created such as: General, sweets, desserts, etc).**

Within the folder of our category, all the meals that we implement here will be added within that category automatically.

# **How to add a new food to our category and create your crafting:**
_We must go to the folder of our category, then we must create a file with a_ **.json extension**
_And we will have to copy and paste the food configuration structure, you can get it by copying it from existing food from other categories or you can **copy the following code:**_

**{**<br>
  **"uniqueID": "Frappe",**<br>
  **"displayName": "\u00a7fFrappe",**<br>
  **"description": [],**<br>
  **"instantEat": false,**<br>
  **"foodMaterial": "APPLE",**<br>
  **"customModelData": 30091,**<br>
  **"permission": "",**<br>
  **"price": 0.0,**<br>
  **"saturation": 1.0936872442685543,**<br>
  **"hunger": 1.54,**<br>
  **"health": 0,**<br>
  **"commands": [],**<br>
  **"recipe": {**<br>
    **"shape": [**<br>
      **"xxx",**<br>
      **"xxx",**<br>
      **"xxx"**<br>
    **],**<br>
    **"materials": {**<br>
      **"x": "AIR"**<br>
    **}**<br>
  **}**<br>
**}**<br>

_In this configuration file we will place the ID with which we will later obtain the Item, also the name that it will have in the game (Displayname in case it contains spaces must be separated by "_"), we can also specify the Lore of this food_
_If InstantEat is set to true, right clicking the food will be consumed instantly, then if we want to define the texture or material of our food, we need to put what material or food it is in the Material: section._
_If necessary, we can apply CustomModelData to place custom textures._
_Finally we mark the saturation, the hunger and the life that will be regenerated when consumed._
_And if necessary, commands can be implemented that can be executed when said food is consumed._
_In the Recipe section we can organize how the elements will be placed within the crafting table, as seen in the configuration there are 9 Slots where_ the _materials will be placed._
_Materials can be defined below with an initial and the required material._

_We will have to draw in that box the crafting that we want us to have using the initials of the materials deposited in the lower part below the shape._


# **Roadmap**
Upcoming implementations for this plugin ;)

![](https://i.imgur.com/n85tUdt.png)

# **Official Discord!**
Through the discord you can make your queries to obtain support, recommendations and suggestions to improve our plugin :)
![](https://i.imgur.com/08VZjKw.png)
# **[Join Discord](https://discord.gg/bAetR7FY5G)**
***

> 