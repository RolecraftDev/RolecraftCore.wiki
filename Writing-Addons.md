If you are planning on writing plugins which hook into Rolecraft - 'addons', as they will be referred to in this article - there are some things you should be aware of.

**JavaDocs**

To write addons, you will need the JavaDocs - these are currently hosted [here](http://rolecraftdev.github.com/RolecraftCore/apidocs).

Rolecraft does not have a separate API, and it probably never will. To hook into Rolecraft, there are a few select classes within the main plugin which you will probably find useful, depending on what you're trying to do. Here are some example usages:

**Obtaining the RolecraftCore object**

This is something you will probably need for all use cases. To obtain the RolecraftCore object on a recent Bukkit build, call the method `JavaPlugin.getPlugin(RolecraftCore.class);`

On an older build of Bukkit / CraftBukkit, call the method `Bukkit.getPluginManager().getPlugin("RolecraftCore);` to obtain the object. Note that with this method you will have to cast the result to the RolecraftCore type.

**Rolecraft Events**

Rolecraft provides lots of events for developers to listen for and manipulate. For a listing of these events, see the events package in the JavaDocs (link above).

**Working with Professions**

For tutorials on how to work with Rolecraft's profession system, including creating professions or editing the rules of a profession(s), go [here](https://github.com/RolecraftDev/RolecraftCore/wiki/Writing-Addons-(Working-with-Professions)).

**Working with Guilds**

For tutorials on how to work with guilds, including creating and modifying a guild(s), go [here](https://github.com/RolecraftDev/RolecraftCore/wiki/Writing-Addons-(Working-with-Guilds)).

**Spells**

For tutorials on creating and working with spells, go [here](https://github.com/RolecraftDev/RolecraftCore/wiki/Writing-Addons-(Spells))