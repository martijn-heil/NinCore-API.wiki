### Introduction
The `NinCorePlugin` class is an extension of the Bukkit `JavaPlugin` class, and provides some features like a `NinPluginLogger` and `DataManager`. The `NinPluginLogger` supports coloured logging.

### Getting started
To use the `NinCorePlugin` class, you should make your main class extend the `NinCorePlugin` class, instead of the `JavaPlugin` Bukkit class, like this;
```
public class MyPlugin extends NinCorePlugin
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