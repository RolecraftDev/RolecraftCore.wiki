As a developer, if you want to contribute to Rolecraft's source code, the best thing to do is to [fork Rolecraft](https://github.com/RolecraftDev/RolecraftCore/fork), make modifications and then [submit a pull request](https://help.github.com/articles/creating-a-pull-request). In general, you can get an idea of what needs doing by looking at [the issues page](https://github.com/RolecraftDev/RolecraftCore/issues). Here you'll find things that need fixing and doing. For a list of contributors, go [here](https://github.com/RolecraftDev/RolecraftCore/wiki/Rolecraft-Contributors).

### Guidelines

There are strict guidelines you must follow if you wish to get your pull request to Rolecraft accepted. Here is a list of them:
* Use spaces, not tabs.
* 80 character line wrapping.
* Write JavaDocs where possible, comments are appreciated.
* If you create a file, run `mvn clean` to add license headers.
* Use as much detail as possible in JavaDocs (e.g. `@link`, `@code`).
* Use final modifiers when something shouldn't change.
* Use @Nonnull / @Nullable in methods which could be called externally.
* Braces stay on the same line.
* Don't miss out braces for a single line.
* Don't put one liners on the same line as if/else statements.
* Don't add dependencies without checking to see if it's OK first.
* When you create a pull request, squash commits. If your pull request is one big change across commits, merge them to one. If it's several different changes, have one commit for each big change.

Here is an example of well formatted code, however if the code you wrote requires formatting rules not shown here, reference one of the already written classes.

    /**
     * Always holds the value 1. Used instead of magic numbers in code.
     */
    private final int theMagicNumberOne = 1;
    private final int two = 2;
    
    /**
     * Check whether the given plugin has been enabled and if it 
     * hasn't, try to enable it.
     *
     * @param plugin the plugin that should be checked and
     *        enabled when it is not
     * @return {@code true} if the given plugin is already enabled
     *         or has been enabled
     * @throws ReallyLongExceptionWhichNeedsLineWrapping if a line
     *         doesn't have proper line-wrapping
     */
    @Nullable
    public Result checkEnabled(@Nonnull final JavaPlugin plugin)
            throws ReallyLongExceptionWhichNeedsLineWrapping {
        if (plugin.isEnabled()) {
            System.out.println("The plugin is enabled");
            return null;
        } else {
            try {
                plugin.getPluginLoader().enablePlugin(plugin);
                return Result.ENABLED;
            } catch (Exception e) {
                switch (plugin.getName()) {
                    // Rolecraft is special, treat it as such!
                    case "RolecraftCore":
                        final RolecraftCore rc = (RolecraftCore) plugin;

                        System.out.println("Oh no!");
                        break;
                    default:
                        System.out.println("Nobody cares!");
                        break;
                }
            }
        }
        return Result.ENABLE_FAILED;
    }

And here is an example of (extremely) badly formatted code:

    private final int theMagicNumberOne = 1; //2
    private int two                     = 2; //2
    
    public Result checkEnabled ( JavaPlugin plugin) throws
    ReallyLongExceptionWhichNeedsLineWrapping{
        if(plugin.isEnabled()) System.out.println("The plugin is enabled");
        else
        {
            try {
                plugin.getPluginLoader().enablePlugin(plugin);
            }
            catch(Exception e ){
                switch( plugin.getName() ){
                case "RolecraftCore" :
                    RolecraftCore rc=(RolecraftCore)plugin;
                    System.out.println ("Oh no!"  );
                    break;
                default :
                    System.out.println( "Nobody cares!");
                    break;
                }
            }
        }
        return null;
    }