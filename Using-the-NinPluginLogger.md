### Introduction
The `NinPluginLogger` is like the Bukkit `PluginLogger`, but the `NinPluginLogger` supports coloured log messages.

### Getting started
You can only use the `NinPluginLogger` when you use the `NinCorePlugin`.
When you use the NinCorePlugin, you can just do something like this;
```
public class MyPlugin extends NinCorePlugin
{
    @Override
    public void onEnableInner()
    {
        this.getNinLogger(ChatColor.GREEN.toString() + "I like coloured log")

        // You may also use the LogColor enum for semantic colouring.
        this.getNinLogger(LogColor.BAD.toString() + "This is bad :(")
    }
}
```