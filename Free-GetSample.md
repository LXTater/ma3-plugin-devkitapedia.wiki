# GetSample(string) [V 2.2]

## Description

The GetSample Lua function returns a number representing a percentage usage based on a string input.

## Arguments

- **String**: Only a specific list of strings can be input:
  - MEMORY
  - CPU
  - CPUTEMP
  - GPUTEMP
  - SYSTEMP
  - FANRPM

## Return

- **Number**: A number (float) is returned.

## Example

This example stores the different samples in a table and then prints the content of the table:

```lua
return function()
    -- Gather the sample information in a table
    local sample = {}
    sample["MEMORY"] = GetSample("MEMORY")
    sample["CPU"] = GetSample("CPU")
    sample["CPUTEMP"] = GetSample("CPUTEMP")
    sample["GPUTEMP"] = GetSample("GPUTEMP")
    sample["SYSTEMP"] = GetSample("SYSTEMP")
    sample["FANRPM"] = GetSample("FANRPM")
    -- Print the collected data
    Printf("Memory ; ".. sample["MEMORY"])
    Printf("CPU ; ".. sample["CPU"])
    Printf("CPU temperature ; ".. sample["CPUTEMP"])
    Printf("GPU temperature ; ".. sample["GPUTEMP"])
    Printf("System temperature ; ".. sample["SYSTEMP"])
    Printf("Fan RPM ; ".. sample["FANRPM"])
end
```
