# Plugin Template  


**Plugin Template** This plugin was created to test: . See code below.


### Before Running Plugin:

1. Step 1
   - Substep 1
   - Substep 2
2. Step 2
## Code
### LUA
```lua
return function()
    -- Print all informatin about the TouchObj object
    Printf("=============== START OF DUMP ===============")
    TouchObj():Dump()
    Printf("================ END OF DUMP ================")
end
```
### XML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<GMA3 DataVersion="2.3.2.0">
    <UserPlugin Name="TaterLiveShow" Guid="06 50 35 47 64 E4 80 38 72 9F 96 01 00 EF F3 ED" Version="0.0.0.0">
        <ComponentLua Name="Main" Guid="06 50 35 47 0C FD 80 38 98 91 A7 3B E7 02 81 ED" FileName="TaterLiveShowContinued.lua" FilePath="C:\Users\seanm\Documents\VSCode\TaterLiveShow"/>
        <ComponentLua Name="WidgetManager" Guid="06 50 35 47 DB D6 80 38 07 2E 3D DC CF 83 46 EC" FileName="WidgetManager.lua" FilePath="C:\Users\seanm\Documents\VSCode\TaterLiveShow"/>
    </UserPlugin>
</GMA3>
```
### HTML
```HTML
<!DOCTYPE html>
<html>
     <body>
          <h1>Hello, world!</h1>
          </p>
     </body>
</html>
```
### Download
Download this directory, and add to your /datapools/plugins folder.  

[PluginName](https://github.com/LXTater/ma3-plugin-devkitapedia/)  

---
### See Also
[Home](Home)

*Part of the [LXTater Devkitapedia](Home); Last updated 2026 &mdash; [Source on GitHub](https://github.com/LXTater/ma3-plugin-devkitapedia/)*
