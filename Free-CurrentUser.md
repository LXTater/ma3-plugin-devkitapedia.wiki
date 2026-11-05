# CurrentUser() [V 2.2]

## Description

The CurrentUser Lua function returns a handle to the current user.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The returned handle to the user.

## Example

This example prints the data connected to the handle. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Dumps information about the current user
    Printf("=============== START OF DUMP ===============")
    CurrentUser():Dump()
    Printf("================ END OF DUMP ================")
end
```
