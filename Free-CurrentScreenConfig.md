# CurrentScreenConfig() [V 2.2]

## Description

The CurrentScreenConfig Lua function returns a handle to the current users' screen configuration.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The returned handle to the screen configuration.

## Example

This example prints the data connected to the handle. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Dumps information about the current screen configuration
    Printf("=============== START OF DUMP ===============")
    CurrentScreenConfig():Dump()
    Printf("================ END OF DUMP ================")
end
```
