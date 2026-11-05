# GetDebugFPS() [V 2.2]

## Description

The GetDebugFPS Lua function returns a float number with the frames per second.

## Arguments

This function does not accept any arguments.

## Return

- **Number**: The returned number indicates the current frames per second.

## Example

This example prints the FPS number:

```lua
return function ()
    -- Prints the current frames per second.
    Printf("Current FPS: " .. GetDebugFPS())
end
```
