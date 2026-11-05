# TouchObj() [V 2.2]

## Description

The TouchObj function returns the handle to the first found touch object.

## Arguments

This function does not accept any arguments.

## Return

- **Handle**: The function returns the handle to the touch object.

## Example

This example prints information about the touch object using the Dump() function:

> **Dump()**: The Dump() function returns a string with information about the object, for instance, the name, class, path of the object, its properties, and children. Learn more in the Dump() topic.

```lua
return function()
    -- Print all informatin about the TouchObj object
    Printf("=============== START OF DUMP ===============")
    TouchObj():Dump()
    Printf("================ END OF DUMP ================")
end
```
