# DeviceConfiguration() [V 2.2]

## Description

The DeviceConfiguration Lua function returns a handle to the DeviceConfiguration object.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The returned handle to the DeviceConfiguration.

## Example

This example prints the data connected to the handle. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- This example dumps all information about the DeviceConfiguration object.
    Printf("=============== START OF DUMP ===============")
    DeviceConfiguration():Dump()
    Printf("================ END OF DUMP ================")
end
```
