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
### Extra information
When a plugin using the `NinCorePlugin` gets enabled, log messages like these are automaticly sent upon enable;
```
[05:02:56] [Server thread/INFO]: [MyPlugin] Enabling MyPlugin v1.3.2
[05:02:56] [Server thread/INFO]: [MyPlugin] 
[05:02:56] [Server thread/INFO]: [MyPlugin] ===== ENABLING MyPlugin v1.3.2 =====
[05:02:56] [Server thread/INFO]: [MyPlugin] 
[05:02:56] [Server thread/INFO]: [MyPlugin] Everything happening inside onEnableInner() goes here..
[05:02:56] [Server thread/INFO]: [MyPlugin] Everything happening inside onEnableInner() goes here..
[05:02:56] [Server thread/INFO]: [MyPlugin] Everything happening inside onEnableInner() goes here..
[05:02:56] [Server thread/INFO]: [MyPlugin] Everything happening inside onEnableInner() goes here..
[05:02:56] [Server thread/INFO]: [MyPlugin] Everything happening inside onEnableInner() goes here..
[05:02:56] [Server thread/INFO]: [MyPlugin] 
[05:02:56] [Server thread/INFO]: [MyPlugin] ===== SUCCESSFULLY ENABLED MyPlugin v1.3.2 =====
[05:02:56] [Server thread/INFO]: [MyPlugin] 
```
The same goes for `onDisable` and `onLoad`.