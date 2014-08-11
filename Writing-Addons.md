If you are planning on writing plugins which hook into Rolecraft - 'addons', as they will be referred to in this article - there are some things you should be aware of.

**JavaDocs**

To write addons, you will need the JavaDocs - these are currently hosted [here](http://rolecraftdev.github.com/RolecraftCore/apidocs).

Rolecraft does not have a separate API, and it probably never will. To hook into Rolecraft, there are a few select classes within the main plugin which you will probably find useful, depending on what you're trying to do. Here are some example usages:

**Obtaining the RolecraftCore object**

This is something you will probably need for all use cases. To obtain the RolecraftCore object on a recent Bukkit build, call the method `JavaPlugin.getPlugin(RolecraftCore.class);`

On an older build of Bukkit / CraftBukkit, call the method `Bukkit.getPluginManager().getPlugin("RolecraftCore);` to obtain the object. Note that with this method you will have to cast the result to the RolecraftCore type.

**Creating or modifying professions**

If you want to create or modify a profession(s), you will want to obtain Rolecraft's ProfessionManager object. To do this, you will need the code `rolecraft.getProfessionManager()`. From here, there are several useful methods, such as `getProfession`, `getPlayerProfession` and `addProfession`.

If you have a `Profession` object, you can do several things. For example, you can set settings for the Profession by using its `ProfessionRuleMap` object, obtained by `getRuleMap`.

**This article is a work in progress, and will be expanded**
