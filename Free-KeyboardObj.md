# KeyboardObj() [V 2.2]

## Description

The KeyboardObj function returns the handle to the first found keyboard object.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The function returns the handle to the keyboard object.

## Example

This example prints the information of the keyboard object. It uses the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Print all informatin about the KeyboardObj object
    Printf("=============== START OF DUMP ===============")
    KeyboardObj():Dump()
    Printf("================ END OF DUMP ================")
end
```
