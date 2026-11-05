# HostSubType() [V 2.2]

## Description

The HostSubType Lua function returns a string with the host sub type of the station where the plugin is executed (for example, "FullSize", "Light", "RPU", "onPCRackUnit", "Undefined").

## Arguments

This function does not accept any arguments.

## Return

- **String**: The returned string is the host sub-type of the device.

## Example

This example prints the host sub-type of the station in the Command Line History:

```lua
return function()
    Printf("The HostSubType is "..HostSubType())
end
```
