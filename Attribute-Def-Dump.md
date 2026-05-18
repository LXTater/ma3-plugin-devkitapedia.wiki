# Attribute Definitions Dump


This plugin was created to dump available attribute definitions of selected fixtures. If you need to access different attribute names using LUA, this is how you do it. There are two versions below. One is an in-depth version that searches and dumps for every single attribute that a fixture and subfixture has. The simple version, only dumps from a list of Attribute names. The simple version is intended for users who want to more easily see syntax of how to access the fixture type's attributes.

### Before Running Plugin:
1. Select at least 1 fixture
   - you are able to select multiple fixtures/fixture types.
2. Run the plugin
## Code
### Simple Version
```lua
return function()
    local attbTable = {
        "Dimmer",
        "Pan",
        "Tilt",
        "ColorRGB_R",
        "ColorRGB_G",
        "ColorRGB_B",
        "Gobo1",
        "Beam",
        "Focus",
    }
    -- Select the first fixture in the current selection.
    local subfixtureIndex = SelectionFirst()
    -- End the function if there is no selection.
    if subfixtureIndex == nil then
        ErrPrintf("Please select a fixture")
        return
    end

    for i = 1, #attbTable do
        local attbName = attbTable[i]
        local attributeIndex = GetAttributeIndex(attbName)
        local uiChannelIndex = GetUIChannelIndex(subfixtureIndex, attributeIndex)
        -- Skip attributes the fixture doesn't have.
        if attributeIndex == nil or uiChannelIndex == nil then
            Printf("Skipping %s — not found on this fixture", attbName)
        else
            Printf("The UIChannel Index is: %i. The Attribute Index is: %i. ", uiChannelIndex, attributeIndex)
            Printf("=============== START OF DUMP: %s ===============", attbName)
            GetChannelFunction(uiChannelIndex, attributeIndex):Dump()
            Printf("================ END OF DUMP: %s ================", attbName)
        end
    end
end
```
### Advanced Version
```lua
-- Have at least one fixture selected in programmer, then run plugin
-- created by LXTater
-- Testing purposes only. This is absolutely non-destructive or invasive.



return function()
    local attributes = ShowData().LivePatch.AttributeDefinitions.Attributes

    local function buildAttbTable(subfixtureIndex)
        local attbTable = {}
        for i = 1, #attributes - 1 do
            local attbName = attributes[i].NAME
            local attributeIndex = GetAttributeIndex(attbName)
            if attributeIndex ~= nil then
                local uiChannelIndex = GetUIChannelIndex(subfixtureIndex, attributeIndex)
                if uiChannelIndex ~= nil then
                    table.insert(attbTable, {
                        name = attbName,
                        attributeIndex = attributeIndex,
                        uiChannelIndex = uiChannelIndex,
                    })
                end
            end
        end
        return attbTable
    end

    local function fixtureTypeName(sf)
        local name
        pcall(function()
            local ft = sf.fixturetype
            if ft ~= nil then name = ft.Name end
        end)
        if name == nil then
            pcall(function() name = sf:Get("Fixture Type") end)
        end
        return name
    end

    local firstIndex = SelectionFirst()
    if firstIndex == nil then
        ErrPrintf("Please select a fixture")
        return
    end

    -- ===== Main Dump (first fixture, unchanged) =====
    local attbTable = buildAttbTable(firstIndex)
    if #attbTable == 0 then
        ErrPrintf("No attributes found on the selected fixture")
        return
    end
    for i = 1, #attbTable do
        local a = attbTable[i]
        Printf("The UIChannel Index is: %i. The Attribute Index is: %i. ", a.uiChannelIndex, a.attributeIndex)
        Printf("=============== START OF DUMP: %s ===============", a.name)
        GetChannelFunction(a.uiChannelIndex, a.attributeIndex):Dump()
        Printf("================ END OF DUMP: %s ================", a.name)
    end

    -- Per fixture-type listing across the whole selection
    local groups = {}   -- signature -> { names, count, repIndex }
    local order = {}    -- discovery order of signatures

    local count = SelectionCount()
    local idx = firstIndex
    for _ = 1, count do
        if idx == nil then break end
        local t = buildAttbTable(idx)
        local names = {}
        for i = 1, #t do names[i] = t[i].name end
        local sig = table.concat(names, ",")
        if groups[sig] == nil then
            groups[sig] = { names = names, count = 0, repIndex = idx }
            order[#order + 1] = sig
        end
        groups[sig].count = groups[sig].count + 1
        idx = SelectionNext(idx)
    end

    Printf("========== FIXTURE TYPES IN SELECTION (%i distinct) ==========", #order)
    for n = 1, #order do
        local g = groups[order[n]]
        local sf = GetSubfixture(g.repIndex)
        local ftName = sf and fixtureTypeName(sf)
        Printf("Fixture Type: %s  (%i fixture(s) selected)", ftName or "<unresolved - see dump>", g.count)
        Printf("Attributes (%i): %s", #g.names, table.concat(g.names, ", "))
        if sf then
            Printf("=============== SUBFIXTURE DUMP (representative) ===============")
            sf:Dump()
            Printf("================ END SUBFIXTURE DUMP ================")
        end
    end
    Printf("===============================================================")
end
```

---
### See Also
[Home](Home)

*Part of the [LXTater Devkitapedia](Home); Last updated 2026 &mdash; [Source on GitHub](https://github.com/LXTater/ma3-plugin-devkitapedia/)*
