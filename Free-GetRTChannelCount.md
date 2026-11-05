# GetRTChannelCount() [V 2.2]

## Description

The GetRTChannelCount Lua function returns a number indicating the total amount of RT channels.

## Arguments

This function does not accept any arguments.

## Return

- **Integer**: The function returns an integer number depicting the total amount of RT channels.

## Example

This example prints the number of RT channels to the Command Line History:

```lua
return function()
    Printf("The number of RT channels is " .. GetRTChannelCount())
end
```
