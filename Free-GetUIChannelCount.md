# GetUIChannelCount() [V 2.2]

## Description

The GetUIChannelCount Lua function returns a number indicating the total amount of UI channels.

## Arguments

This function does not accept any arguments.

## Return

- **Integer**: The function returns an integer number depicting the total amount of UI channels.

## Example

This example prints the number of UI channels to the Command Line History:

```lua
return function()
    Printf("The number of UI channels is " .. GetUIChannelCount())
end
```
