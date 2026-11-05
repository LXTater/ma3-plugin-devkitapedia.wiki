# HostType() [V 2.2]

## Description

The HostType Lua function returns a string with the host type of the device where the plugin is executed (for example, "Console" or "onPC").

## Arguments

This function does not accept any arguments.

## Return

- **String**: The returned string is the host type of the device.

## Example

This example prints the host type of the device in the Command Line History:

```lua
return function()
    Printf("The HostType is "..HostType())
end
```
