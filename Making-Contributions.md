As a developer, if you want to contribute to Rolecraft's source code, the best thing to do is to [fork Rolecraft](https://github.com/RolecraftDev/RolecraftCore/fork), make modifications and then [submit a pull request](https://help.github.com/articles/creating-a-pull-request). In general, you can get an idea of what needs doing by looking at [the issues page](https://github.com/RolecraftDev/RolecraftCore/issues). Here you'll find things that need fixing and doing. For a list of contributors, go [here](https://github.com/RolecraftDev/RolecraftCore/wiki/Rolecraft-Contributors).

### Guidelines

There are strict guidelines you must follow if you wish to get your pull request to Rolecraft accepted. Here is a list of them:
* Use spaces in code, never tabs.
* 80 character line wrapping for code.
* Try to write JavaDocs where possible.
* Comments are always appreciated.
* If you create a new file, remember to run `mvn clean` to add the license headers.
* Don't use `@author` tags in your JavaDocs. Otherwise, use as much detail as possible (e.g. `@link`, `@code`).
* Use final modifiers whenever possible unless it's ridiculous to do so.
* Braces stay on the same line, as do extends and implements keywords.
* Never miss out braces for a single line of code.
* Don't put one line of code on the same line as an if or else statement.
* Don't add more dependencies to the plugin without checking to see if it's OK first. We don't want too many.
* Don't add yourself to the `authors` section of the plugin.yml if you wrote 2 lines of code. You can do this if you write a couple of thousand lines of code (not including formatting changes).
* When you create a pull request, squash (`git squash`) commits. If your pull request is one major change across three commits, merge them into one. If it's several very different changes, however, have one commit for each major change.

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
    public boolean checkEnabled(final JavaPlugin plugin)
            throws ReallyLongExceptionWhichNeedsLineWrapping {
        if (plugin.isEnabled()) {
            System.out.println("The plugin is enabled");
            return true;
        } else {
            try {
                plugin.getPluginLoader().enablePlugin(plugin);
                return true;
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
        return false;
    }

And here is an example of (extremely) badly formatted code:

    private final int theMagicNumberOne = 1; //2
    private int two                     = 2; //2
    
    public void checkEnabled ( JavaPlugin plugin) throws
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
    }