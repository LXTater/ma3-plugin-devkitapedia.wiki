# GetSubfixtureCount() [V 2.2]

## Description

The GetSubfixtureCount Lua function returns the total number of fixtures that are patched within the show file.

## Arguments

This function does not accept any arguments.

## Return

- **Integer**: The returned integer number represents the total amount of patched fixtures on all the stages in the show file.

## Example

This example prints the total number of patched fixtures in the Command Line History:

```lua
return function ()
    Printf('Total number of patched fixtures: %i', GetSubfixtureCount())
end
```
