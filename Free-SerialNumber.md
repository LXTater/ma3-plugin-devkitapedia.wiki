# SerialNumber() [V 2.2]

## Description

The SerialNumber Lua function returns the serial number of the grandMA3 hardware or grandMA3 onPC.

## Arguments

This function does not accept any arguments.

## Return

- **String**: The returned string is the serial number of the grandMA3 hardware or grandMA3 onPC.

## Example

This example prints the serial number in the Command Line History:

```lua
return function()
    Printf("Serial number: " .. SerialNumber())
end
```
