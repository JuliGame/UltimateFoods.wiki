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
3. uf.menu - It will allow you to see the list of categories and meals.
4. uf.reload - It will allow you to reload the plugin and its settings
5. You can add different permissions to each food from the food.json configuration file

# **Resourcepack**
You can download the Resourcepack via the Link in the **config.json** File within the plugin settings.

# **Editing the resource pack**
_In case of adding new textures for food within the plugin, you must download the Resourcepack that the plugin provides by default. (This can be found in the plugin configuration file)._
_Then we must download it and add our new Textures as CustomModelData._
_Once the textures are added, you can implement them as follows:_

# **Create new foods and categories**

### Creating new categories.
To create a new categorie just create a new folder in "categories" ex "categories/sweets_2"

### Creating new foods
_We must go to the folder of our category, then we must create (or copy an already existing config) and name it: "Food_foodname.json" ex: Food_CheeseBurger.json

_And we will have to copy and paste the food configuration structure, you can get it by copying it from existing food from other categories or you can **copy the following code:**_

`{`<br>
`  "uniqueID": "CheeseBurger",`<br>
`  "displayName": "&eCheeseBurger",`<br>
`  "description": [],`<br>
`  "instantEat": false,`<br>
`  "foodMaterial": "APPLE",`<br>
`  "headTexture": "",`<br>
`  "customModelData": 30091,`<br>
`  "permission": "",`<br>
`  "price": 0.0,`<br>
`  "saturation": 1.0936872442685543,`<br>
`  "hunger": 1.54,`<br>
`  "health": 0,`<br>
`  "commands": [],`<br>
`  "recipe": {`<br>
`    "shape": [`<br>
`      "xxx",`<br>
`      "xxx",`<br>
`      "xxx"`<br>
`    ],`<br>
`    "materials": {`<br>
`      "x": "AIR"`<br>
`    }`<br>
`  }`<br>
`}`<br>

## How to configure a food:
**uniqueID** Is the id of the food, it must be unique and that the id that we will use in /uf get <uniqueID>

**displayName** Is the name that people will see when they craft this food. Ex "&eCheeseBurger"

**description** Lore of the item. Ex: ["Lore line 1", "lore line 2"]

**instantEat** set this to true if you want people to be able to eat food instantly on right click.

**foodMaterial** spigot material that this food will use, really helpful for resourcepacks and custom models. List of materials: https://helpch.at/docs/1.12.2/org/bukkit/Material.html
Ex: CARROT

**headTexture** if "foodMaterial" is set to PLAYER_HEAD it will use "headTexture" for the texture, here you can user player names or a "base64" string. 
Ex of player name: xXJuliGameXx
Ex of base64: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDYxZTc4ZmE1OTQyNzRiNGZmOTRhNjdlZTM5OTEzZmNlZGIxYzNhOGQ1ZjI2YzNlZGMzM2ZlZDQwMzI3MTA4MiJ9fX0="
Base64 head list: https://minecraft-heads.com/custom-heads

**customModelData** resourcepack custom model data of item. https://minecraft.fandom.com/wiki/Tutorials/Models

**permission** if player should have a permission to eat this food.
Ex: uf.cheeseburger

**price** monetary value that this food has.
Ex: 50

Saturation and food is not the same. Food is visible, saturation cant be seen. List: https://www.thegamer.com/minecraft-every-food-item-hunger-saturation/
**saturation** ammount of "saturation" that this meal give you.
Ex: 2.5

**hunger** ammount of "food" that this meal give you.
Ex: 2.5

**health** ammount of health that this food gives you.
Ex: 3

**commands** List of commands that will be executed when a player eats this food.
Ex: ["tp %player% 100 50 100", "playsound minecraft:entity.experience_orb.pickup ambient %player%"]

**recipe** recipe of the food. 
Example:
`    "recipe": {`<br>
`        "shape": [`<br>
`            "bbb",`<br>
`            "csa",`<br>
`            "bbb"`<br>
`        ],`<br>
`        "materials": {`<br>
`            "b": "BREAD",`<br>
`            "c": "Cheese",`<br>
`            "s": "COOKED_BEEF",`<br>
`            "a": "bacon"`<br>
`        },`<br>
`        "craft_amount": 3`<br>
`    }`<br>
Note that this craft will give you 3 as resoult, also "BREAD" and "COOKED_BEEF" are vanilla items, but "bacon" and "Cheese" are custom food of this plugin (the come in the default config). To use a custom food you must place its id and it case sensitive.

Tips: To see a recipe you must do "uf reload" to load it, and then use "uf menu" and go to your food and right click it. If it does not work you did something wrong.

If your food is not loading you made something wrong, as the config is a json, you can check if your format is correct in https://jsonlint.com/ if its correct and it does not load anyways contact me in the support discord.


# **Roadmap**
Upcoming implementations for this plugin ;)

![](https://i.imgur.com/n85tUdt.png)

# **Official Discord!**
Through the discord you can make your queries to obtain support, recommendations and suggestions to improve our plugin :)
![](https://i.imgur.com/08VZjKw.png)
# **[Join Discord](https://discord.gg/bAetR7FY5G)**
***

> 