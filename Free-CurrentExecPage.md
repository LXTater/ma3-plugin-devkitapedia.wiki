# CurrentExecPage() [V 2.2]

## Description

The CurrentEnvironment Lua function returns a handle to the current users' selected executor page.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The returned handle to the executor page.

## Example

This example prints the data connected to the handle. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Dumps information about the current executor page
    Printf("=============== START OF DUMP ===============")
    CurrentExecPage():Dump()
    Printf("================ END OF DUMP ================")
end
```
