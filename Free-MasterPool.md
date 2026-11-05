# MasterPool() [V 2.2]

## Description

The MasterPool Lua function returns the handle to the masters.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The function returns the handle to the pool of masters.

## Example

This example prints the information of the MasterPool object. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Print all informatin about the MasterPool object
    Printf("=============== START OF DUMP ===============")
    MasterPool():Dump()
    Printf("================ END OF DUMP ================")
end
```
