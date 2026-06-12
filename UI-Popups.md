# UI Popups

Popups... well... popup! Need something to pop... up? These!

---

## PopupInput()

For simple popup menus with minimum customization, the global `PopupInput()` will work. It is limited but powerful. You give it items, some settings, and it pops up a popup! Put whatever you want in a Lua table and it hands back what the user picked.

If you need more control over your popup(like adding tabs, recreating native MA menus, more appearance control, etc) then you will need to make a custom UI popup.

Just like most other custom UI elements, you will need to create everything from the ground up. [Forums-UI-Examples](https://github.com/LXTater/ma3-plugin-devkitapedia/wiki/Forums-UI-Examples) will have plenty of code examples to help get started on custom UI creation.


`PopupInput()` will work for 99% of personal use needs. Custom Popups can be 100x the amount of code for minimal difference.

### [V2.4.2.2][Full Size] Dumped Definition

```lua
PopupInput({title:str, caller:handle, items:table:{{'str'|'int'|'lua'|'handle', name, type-dependent}...}, selectedValue:str, x:int, y:int, target:handle, render_options:{left_icon, number, right_icon}, useTopLeft:bool, properties:{prop:value}, add_args:{FilterSupport='Yes'/'No'}}): string:value
```

### Parameters

| Field | Type | Use |
|---|---|---|
| `title` | string | the popup's title text |
| `caller` | handle | the object the popup launches from |
| `items` | table | the choices, placed inside of a LUA Table |
| `selectedValue` | string | Highlights this item.[Example](https://github.com/LXTater/ma3-plugin-devkitapedia/wiki/Forums-UI-Examples#ui-examples-by-andreas) |
| `x`, `y` | [?] int | Screen Position?? |
| `target` | handle |  |
| `render_options` | table | row icons and numbering, see note below |
| `useTopLeft` | bool | anchor from the top left instead of center |
| `properties` | table | [?] Can maybe find more properties from popup.uixml/xml/lua files. |
| `add_args` | table | extra flags like `FilterSupport` |

`render_options` needs more probing. Older version of MA you could get Preset apperances with left_icon. Not working at the moment with my testing.

---

## Limitations

You can only get a simple popup. No tabs, not apperances* (needs probing). Works very good though for most needs.

---

## Custom UI Popups [AI]

Ai was used to parse through my code, forums posts, and other prompting in order to quickly piece together this section. I have personally gone through and proof-read, added tags, and made revisions where needed.

### More code examples are on the way. For now my custom group picker is available to look at below.

A custom popup is very similar to the other CustomUI object.

| Object | Use |
|---|---|
| `Popup` / `BaseInput` | the window |
| `TitleBar` | top bar container |
| `TitleButton` | title text and icon |
| `CloseButton` | the close X |
| `DialogFrame` | content container |
| `UILayoutGrid` | rows and columns |

Layout runs on grid cells. Set `Columns` and `Rows`, then size each cell through `SizePolicy` (`Fixed`, `Content`, `Stretch`). Nothing renders until you pump a frame, so call `dialog:WaitInit()` or `coroutine.yield({ui = 1})` after building. Skip it and the container draws empty or black.

*Full property coverage for each object is still being documented.*

---

## ScrollableItemList

Call `list:Changed()` to commit, and read the pick in your `OnSelectedItem` handler with `list:GetListSelectedItemIndex()`. Pair it with a `ScrollBarV` or `ScrollBarH` and point their `ScrollTarget` at the list. Properties worth knowing: `ItemType`, `ContentDriven`, `AllowBlocks`, `ShowNumber`, `ShowLeftIcon`, `ShowLeftScribble`.

Three things to note:
1.  The selected row index is not the object's pool number, so keep your own table mapping row to handle and resolve picks through it. 
2.  `ItemType = "PopupItemButtonExt"` closes the parent popup on click, which is what you want in a picker and fatal in an in-place list, so leave it unset when you do not want the close. 
3. Row 1 does not fire `OnSelectedItem` when it was auto-selected, so add a throwaway first row and start your real items at row 2.*


*There is a way to get first item selectable. I had it working in an old version, but kept running into headaches with it. version but if you solve this problem.

---

## Preset and Group Pickers

A picker is a `ScrollableItemList` plus the parts that drive it. An `ObjectSelector` targeting `ShowData().Datapools` switches data pools. A `LineEdit` filters. For several pools in one popup, a vertical `UITab` swaps the source feeding the list.

Filtering goes two ways. The native filter (`LineEdit.Property = "ItemFilter"`, `Target = list`) is free, but it reshuffles visible rows and breaks any row-to-handle table you keep. If you track rows yourself, filter by hand: catch `TextChanged` and repopulate.

The picker runs as a modal. Build it, then block until the user picks or closes:

```lua
repeat coroutine.yield({ ui = 1 }) until picked or not IsObjectValid(popup)
```

### Group Picker UI

Example code of a ScrollableItemList Group Picker. This is a standalone plugin, but can easily be integrated into your workflow.
<p align="center">
<img alt="Screenshot 2026-06-12 160212" src="https://github.com/user-attachments/assets/ff5ca9c2-48c4-43f2-a45e-358fb4a02d2e" /></p>


<details> <summary>Click for Group Picker Code</summary>

```LUA
-- grandMA3 Plugin: Standalone Group Picker
-- Author: LXTater
-- Website: www.LXTater.com
-- FOR https://github.com/LXTater/ma3-plugin-devkitapedia/wiki/UI-Popups


local signalTable, myHandle = select(3, ...)

local function pickGroup()



  ----- Standard setup for a custom UI (Lines 11 thru 19)
  local disp = GetFocusDisplay()
  local ov   = (disp and disp.ScreenOverlay) or GetDisplayByIndex(1).ScreenOverlay -- ov mean overlay
  local dispW = tonumber(disp and disp.W) or 1920
  local dispH = tonumber(disp and disp.H) or 1080

  local W = math.floor(dispW * 0.55)
  local H = math.floor(dispH * 0.60)

  local sSel = "GroupPick_sel" --Value for the group selected in the group picker(selectorSelection)
  local sDp  = "GroupPick_dp"  --Value for the dataPool selected in DP selector(selectorDatapool)

  -- Popup shell
  local popup = ov:Append("Popup")
  popup.Name          = "GroupPicker"
  popup.Columns, popup.Rows = 1, 2
  popup.W, popup.H    = W, H
  popup.MaxSize       = string.format("%d,%d", math.floor(dispW * 0.95), dispH)
  popup.AlignmentH    = "Center"
  popup.AlignmentV    = "Center"
  popup.AutoClose     = "Yes"
  popup.CloseOnEscape = "Yes"
  popup[1][2].SizePolicy = "Content"

  -- Title bar: title, filter toggle, data pool selector, close
  -- t = title. tb titlebar, titleLabel, etc etc.
  local tb = popup:Append("TitleBar")
  tb.Columns, tb.Rows = 4, 1
  tb.Anchors = "0,0"
  tb[2][2].SizePolicy = "Fixed";   tb[2][2].Size = "50"
  tb[2][3].SizePolicy = "Content"
  tb[2][4].SizePolicy = "Fixed";   tb[2][4].Size = "50"
  tb.Texture = "corner2"

  local tLbl = tb:Append("TitleButton")
  tLbl.Text = "LXTater - Pick a Group"
  tLbl.Texture = "corner1"
  tLbl.Anchors = "0,0"

  local tClose = tb:Append("CloseButton")
  tClose.Anchors = "3,0"
  tClose.Texture = "corner2"

  -- Dialog frame for scroll list, bars, filter
  -- If making a preset picker, you can make a column dedicated to the UITab.
  -- That can help recreate native recipe value selector
  local df = popup:Append("DialogFrame")
  df.Columns, df.Rows = 1, 3
  df.ExpandContent = "Yes"
  df[1][1].SizePolicy = "Content"
  df[1][2].SizePolicy = "Content"
  df[1][3].SizePolicy = "Content"

  -- Scrollable list of groups
  local list = df:Append("ScrollableItemList")
  list.Anchors             = "0,1"
  list.Name                = "Popup"
  list.H                   = "100%"
  list.ContentDriven       = "Yes"
  list.ForceContentMin     = "Yes" --Not 100%, but sometimes changing this can help with formatting issues.
  list.AllowBlocks         = "Yes" --AllowBlocks = Yes, means list will create another column. If no, it will be one long single column list.
  list.ItemType            = "PopupItemButtonExt" -- This is important to have if you want to select, have appearances, etc.
  list.ShowLeftIcon        = "Yes" -- Appearance
  list.ShowRightIcon       = "No"
  list.PluginComponent     = myHandle
  list.OnSelectedItem      = sSel
--Vertical and horizontal scrollbars. Vertical is not visible in this example, but added still for learning.
  local sV = df:Append("ScrollBarV") -- You can append this to the list as well if you want. 
    sV.ScrollTarget = list
    sV.W = "20"
    sV.ScrollOpposite = "No"
    sV.Visible = "No"
    sV.AlignmentH = "Right"
  local sH = df:Append("ScrollBarH")
    sH.Anchors = "0,1"
    sH.H = "20"
    sH.ScrollTarget = list --Set to 
    sH.ScrollOpposite = "No"
    sH.Visible = "Yes"
    sH.AlignmentV = "Bottom"

  -- Filter field
  local fl = df:Append("LineEdit")
    fl.H = 50
    fl.Name = "ItemFilterField"
    fl.Anchors = "0,0"
    fl.Property = "ItemFilter"
    fl.Target = list
    fl.Visible = "No"
    fl.Focus = "InitialFocus"
    fl.Execute = ":SelectFirstItem"

  -- Filter toggle. Showing it focuses the field 
  local sFilter = "GroupPick_filter" 
  local filterOn = false --Starts text filter disabled
  local fb = tb:Append("Button") --appends to titlebar.
    fb.Anchors = "1,0"
    fb.Icon = "object_filter"
    fb.PluginComponent = myHandle
    fb.Clicked = sFilter

  signalTable[sFilter] = function()
    filterOn = not filterOn
    if filterOn then
      fl.Visible = "Yes"
      fl.Focus = "InitialFocus"
    else
      fl.Visible = "No"
      fl.Content = ""
      list.ItemFilter = ""
      list:Changed()
    end
  end

  -- Data pool selector
  local curDP = DataPool()
  local dpSel = tb:Append("ObjectSelector") --appends to titlebar.
    dpSel.Anchors = "2,0"
    dpSel.W = "150"
    dpSel.Text = "DataPool"
    dpSel.SelectionChanged = sDp
    dpSel.PluginComponent = myHandle
    dpSel.ShowLabel = "Yes"
    dpSel.TextColor = "Button.Text"
    dpSel.Target = ShowData().Datapools
    dpSel.Visible = "Yes"
    dpSel:SelectListItemByIndex(1)

  df:WaitInit()

  -- Populate. rowObjects mirrors the list in add order so a pick resolves
  -- through the handle, never through coll[rowIndex].
  local rowObjects = {}
  local function populate(dp)
    list:ClearList()
    rowObjects = {}
    list:AddListObjectItem(Root(), "None", { appearance = false, scribble = false })
    local coll = dp and dp.Groups
    if not coll then list:Changed(); return end
    local kids
    local ok = pcall(function() kids = coll:Children() end)
    if not ok or not kids then list:Changed(); return end
    -- Real groups start at row 2; row 1 is the None sentinel, so rowObjects[1]
    -- stays nil and the list index lines up with rowObjects.
    local row = 2
    for _, o in ipairs(kids) do
      rowObjects[row] = o
      list:AddListObjectItem(o, o.Name, { appearance = true, scribble = true })
      row = row + 1
    end
    list:Changed()
  end

--[[
relayout() is used to ensure the dynamically sized window does not run into formatting issues
Since AllowBlocks is enabled, we need to redraw the container at certain times.
When we filter the list is the main reason. Without a function similar to this, you might get a black bar extending
from the df. 

Sometimes MA tries to draw the frame before all the list items are loaded, also causing ugly UI issues.

]]
  local function relayout()
    pcall(function() list:Changed() end)
    pcall(function() popup:Changed() end)
  end
  local needsRelayout = false

  populate(curDP)
  relayout()
  coroutine.yield({ ui = 2 })
  relayout()

  local picked = nil

  signalTable[sSel] = function(caller)
    local idx = caller:GetListSelectedItemIndex()
    if idx and idx > 0 then picked = rowObjects[idx] end
  end

  signalTable[sDp] = function(caller)
    local idx = caller:GetListSelectedItemIndex()
    if idx and idx > 0 then
      local dp = ShowData().Datapools[idx]
      if dp then
        curDP = dp
        populate(dp)
        -- Do not yield inside a signal handler; flag the wait loop to relayout.
        needsRelayout = true
      end
    end
  end

  -- Block until a pick lands or the popup closes.
  repeat
    if needsRelayout then
      needsRelayout = false
      relayout()
      coroutine.yield({ ui = 2 })
      relayout()
    end
    coroutine.yield({ ui = 1 })
  until picked ~= nil or not IsObjectValid(popup)

  signalTable[sSel]    = nil
  signalTable[sDp]     = nil
  signalTable[sFilter] = nil
  pcall(function() popup:Close() end)
  pcall(function() if IsObjectValid(popup) then popup:close() end end)

  return picked
end

return function()
  local g = pickGroup()
  if g then
    Printf("[LXTater GroupPicker] Picked Group %s - %s", tostring(g.No), tostring(g.Name))
  else
    Printf("[LXTater GroupPicker] Cancelled")
  end
end

```

</details>


Settings pulled from MA3 UI files for ScrollableItemList. This is not the exahustive list, but can be helpful for certain users:

| Property | Values Seen |
|---|---|
| `Name` | `"ItemList"`, `"List"`, `"Popup"` |
| `OnLoad` | callback ref |
| `OnSelectedItem` | callback ref |
| `Focus` | `"CanHaveFocus"` |
| `ScrollChangesSelection` | `"Yes"` |
| `ItemType` | `"ListItemButton"`, `"PopupItemButton"`, `"PopupItemButtonExt"` |
| `Rounded` | `"No"` |
| `DoubleClicked` | callback ref |
| `Type` | `"Horizontal"` |
| `AvoidScroll` | `"Yes"` |
| `ContentDriven` | `"Yes"` |
| `ForceContentMin` | `"Yes"` |
| `AllowBlocks` | `"Yes"` |
| `SelectFirst` | callback ref |
| `ShowNumber` | `"Yes"`, `"No"` |
| `ShowLeftIcon` | `"Yes"`, `"No"` |
| `ShowRightIcon` | `"Yes"`, `"No"` |
| `ShowLeftScribble` | `"Yes"` |
| `ContentHeight` | `"No"` |
| `Anchors` | `"0,0"`, `"0,1"` |
---

### See Also

· [Forums UI Examples](Forums-UI-Examples) ·
