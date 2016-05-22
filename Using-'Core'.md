### Introduction
The `Core` class is an extension of the Bukkit `JavaPlugin` class, and provides some features like a `NinPluginLogger` and `DataManager`. The `NinPluginLogger` supports coloured logging. It also provides a module system.

### Getting started
To use the `Core` class, you should make your main class extend the `Core` class, instead of the `JavaPlugin` Bukkit class, like this;
```
public class MyPlugin extends Core
{
    @Override
    public void onLoadInner()
    {
        this.getNinLogger(ChatColor.GREEN.toString() + "I now have access to the NinPluginLogger! :D");
    }

    @Override
    public void onEnableInner()
    {
        this.getNinLogger(ChatColor.GREEN.toString() + "I am enabled!")
    }

    @Override
    public void onDisableInner()
    {
        
    }
}
```