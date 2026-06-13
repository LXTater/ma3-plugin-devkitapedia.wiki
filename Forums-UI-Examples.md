## Custom UI Examples
### These examples come from [this](https://forum.malighting.com/forum/thread/5738-lua-ui/) MA Forums post.
A big source of public knowledge comes from the UI forum post. This post does have some outdated information on it, so just always double check the work of others before trying to incorporate it. 
I have added a large amount of tested/working examples (version 2.3.2.0) to this page. There is also a .xml you can use to import all of these examples linked here: [here]([https://github.com/LXTater/ma3-plugin-devkitapedia/blob/main/wiki/UI/ForumsPost/UIExamplePlugins.xml). Author's names are attached to their code.
Note to developers: If you do not wish to have your worked included here, please send me a message through any of these methods:
   1. [Forums](https://forum.malighting.com/user/76810-lxtater/)  
   2. [Contact-Me](https://lxtater.com/contact/)  
   3. [Submit Code Removal Request](https://github.com/LXTater/ma3-plugin-devkitapedia/issues/new?template=coderemoval.yml)  

### Download Plugin Import .XML:
[Download Here](https://github.com/LXTater/ma3-plugin-devkitapedia/blob/main/wiki/UI/ForumsPost/UIExamplePlugins.xml)


---

### UI Examples By: [Andreas](https://forum.malighting.com/user/120-andreas/)
###  SelectedItem PopupInput example
*Newly added. Not attached to the XML yet.*
<details open> <Summary>Click To Expand</Summary>

[PopupSelectedValue.webm](https://github.com/user-attachments/assets/102a08a4-7c41-4a00-86a9-41656bcb5cb4)


```LUAlocal plugintable, thiscomponent = select(3, ...)

local popuplists = {fruit = {'apple','banana','peach'}, animal = {'monkey','horse','dog','cat'}}

function plugintable.mypopup(caller)
  local itemlist = popuplists[caller.Name]
  local _, choice = PopupInput{title = caller.Name, caller = caller:GetDisplay(), items = itemlist, selectedValue = caller.Text}
  caller.Text = choice or caller.Text
end
  
return function ()
  local dialog = GetFocusDisplay().ScreenOverlay:Append('BaseInput')
  dialog.H, dialog.W = 200, 400
  dialog = dialog:Append('UILayoutGrid')
  dialog.Rows = 2
  
  local button = dialog:Append('Button')
  button.Anchors = '0,0'
  button.Name, button.Text = 'fruit', 'please choose fruit'
  button.PluginComponent, button.Clicked = thiscomponent, 'mypopup' 
  
  local button = dialog:Append('Button')
  button.Anchors = '0,1'
  button.Name, button.Text = 'animal', 'please choose animal'
  button.PluginComponent, button.Clicked = thiscomponent, 'mypopup' 
end
```
</details> 



***

### UI Examples By: [Nigel63](https://forum.malighting.com/user/5576-nigel63/) 
###  Checkbox Dialog Example
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="648" height="334" alt="image" src="https://github.com/user-attachments/assets/2be20cbc-6cd5-4bc0-ad92-34d6a5f12db1" />
</p>



```LUA local pluginName = select(1, ...)
local componentName = select(2, ...)
local signalTable = select(3, ...)
local myHandle = select(4, ...)

function CreateCheckBoxDialog(displayHandle)  
 
   -- Get the index of the display on which to create the dialog.
  local displayIndex = Obj.Index(GetFocusDisplay())
  if displayIndex > 5 then
    displayIndex = 1
  end
  
  -- Get the colors.
  local colorTransparent = Root().ColorTheme.ColorGroups.Global.Transparent
  local colorBackground = Root().ColorTheme.ColorGroups.Button.Background
  local colorBackgroundPlease = Root().ColorTheme.ColorGroups.Button.BackgroundPlease
  
  -- Get the overlay.
  local display = Root().GraphicsRoot.PultCollect:Ptr(1).DisplayCollect:Ptr(displayIndex)
  local screenOverlay = display.ScreenOverlay
  
  -- Delete any UI elements currently displayed on the overlay.
  screenOverlay:ClearUIChildren()   
  
  -- Create the dialog base.
  local dialogWidth = 650
  local baseInput = screenOverlay:Append("BaseInput")
  baseInput.Name = "DMXTesterWindow"
  baseInput.H = "0"
  baseInput.W = dialogWidth
  baseInput.MaxSize = string.format("%s,%s", display.W * 0.8, display.H)
  baseInput.MinSize = string.format("%s,0", dialogWidth - 100)
  baseInput.Columns = 1  
  baseInput.Rows = 2
  baseInput[1][1].SizePolicy = "Fixed"
  baseInput[1][1].Size = "60"
  baseInput[1][2].SizePolicy = "Stretch"
  baseInput.AutoClose = "No"
  baseInput.CloseOnEscape = "Yes"
  
  -- Create the title bar.
  local titleBar = baseInput:Append("TitleBar")
  titleBar.Columns = 2  
  titleBar.Rows = 1
  titleBar.Anchors = "0,0"
  titleBar[2][2].SizePolicy = "Fixed"
  titleBar[2][2].Size = "50"
  titleBar.Texture = "corner2"
  
  local titleBarIcon = titleBar:Append("TitleButton")
  titleBarIcon.Text = "Dialog Example"
  titleBarIcon.Texture = "corner1"
  titleBarIcon.Anchors = "0,0"
  titleBarIcon.Icon = "star"
  
  local titleBarCloseButton = titleBar:Append("CloseButton")
  titleBarCloseButton.Anchors = "1,0"
  titleBarCloseButton.Texture = "corner2"
  
  -- Create the dialog's main frame.
  local dlgFrame = baseInput:Append("DialogFrame")
  dlgFrame.H = "100%"
  dlgFrame.W = "100%"
  dlgFrame.Columns = 1  
  dlgFrame.Rows = 3
  dlgFrame.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  dlgFrame[1][1].SizePolicy = "Fixed"
  dlgFrame[1][1].Size = "60"
  dlgFrame[1][2].SizePolicy = "Fixed"
  dlgFrame[1][2].Size = "120"
  dlgFrame[1][3].SizePolicy = "Fixed"  
  dlgFrame[1][3].Size = "80"    
  
  -- Create the sub title.
  -- This is row 1 of the dlgFrame.
  local subTitle = dlgFrame:Append("UIObject")
  subTitle.Text = "This example shows a grid of checkboxes."
  subTitle.ContentDriven = "Yes"
  subTitle.ContentWidth = "No"
  subTitle.TextAutoAdjust = "No"
  subTitle.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  subTitle.Padding = {
    left = 20,
    right = 20,
    top = 15,
    bottom = 15
  }
  subTitle.Font = "Medium20"
  subTitle.HasHover = "No"
  subTitle.BackColor = colorTransparent  
  
  -- Create the checkbox grid.
  -- This is row 2 of the dlgFrame.
  local checkBoxGrid = dlgFrame:Append("UILayoutGrid")
  checkBoxGrid.Columns = 3
  checkBoxGrid.Rows = 2
  checkBoxGrid.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  checkBoxGrid.Margin = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 5
  } 
  
  local checkBox1 = checkBoxGrid:Append("CheckBox")
  checkBox1.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }  
  checkBox1.Text = "Check Box 1"
  checkBox1.TextalignmentH = "Left";
  checkBox1.State = 0;
  checkBox1.PluginComponent = myHandle
  checkBox1.Clicked = "CheckBoxClicked"  
  
  local checkBox2 = checkBoxGrid:Append("CheckBox")
  checkBox2.Anchors = {
    left = 1,
    right = 1,
    top = 0,
    bottom = 0
  }    
  checkBox2.Text = "Check Box 2"
  checkBox2.TextalignmentH = "Left";
  checkBox2.State = 0;
  checkBox2.PluginComponent = myHandle
  checkBox2.Clicked = "CheckBoxClicked"
  
  local checkBox3 = checkBoxGrid:Append("CheckBox")
  checkBox3.Anchors = {
    left = 2,
    right = 2,
    top = 0,
    bottom = 0
  }    
  checkBox3.Text = "Check Box 3"
  checkBox3.TextalignmentH = "Left";
  checkBox3.State = 0;
  checkBox3.PluginComponent = myHandle
  checkBox3.Clicked = "CheckBoxClicked"  
  
  local checkBox4 = checkBoxGrid:Append("CheckBox")
  checkBox4.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }    
  checkBox4.Text = "Check Box 4"
  checkBox4.TextalignmentH = "Left";
  checkBox4.State = 0;
  checkBox4.PluginComponent = myHandle
  checkBox4.Clicked = "CheckBoxClicked"   
  
  local checkBox5 = checkBoxGrid:Append("CheckBox")
  checkBox5.Anchors = {
    left = 1,
    right = 1,
    top = 1,
    bottom = 1
  }    
  checkBox5.Text = "Check Box 5"
  checkBox5.TextalignmentH = "Left";
  checkBox5.State = 0;
  checkBox5.PluginComponent = myHandle
  checkBox5.Clicked = "CheckBoxClicked"  
  
  local checkBox6 = checkBoxGrid:Append("CheckBox")
  checkBox6.Anchors = {
    left = 2,
    right = 2,
    top = 1,
    bottom = 1
  }    
  checkBox6.Text = "Check Box 6"
  checkBox6.TextalignmentH = "Left";
  checkBox6.State = 0;
  checkBox6.PluginComponent = myHandle
  checkBox6.Clicked = "CheckBoxClicked"   
   
  -- Create the button grid.
  -- This is row 3 of the dlgFrame.
  local buttonGrid = dlgFrame:Append("UILayoutGrid")
  buttonGrid.Columns = 2
  buttonGrid.Rows = 1
  buttonGrid.Anchors = {
    left = 0,
    right = 0,
    top = 2,
    bottom = 2
  }
  
  local applyButton = buttonGrid:Append("Button");
  applyButton.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  applyButton.Textshadow = 1;
  applyButton.HasHover = "Yes";
  applyButton.Text = "Apply";
  applyButton.Font = "Medium20";
  applyButton.TextalignmentH = "Centre";
  applyButton.PluginComponent = myHandle
  applyButton.Clicked = "ApplyButtonClicked"  

  local cancelButton = buttonGrid:Append("Button");
  cancelButton.Anchors = {
    left = 1,
    right = 1,
    top = 0,
    bottom = 0
  }
  cancelButton.Textshadow = 1;
  cancelButton.HasHover = "Yes";
  cancelButton.Text = "Cancel";
  cancelButton.Font = "Medium20";
  cancelButton.TextalignmentH = "Centre";
  cancelButton.PluginComponent = myHandle
  cancelButton.Clicked = "CancelButtonClicked"
  cancelButton.Visible = "Yes"  
  
  -- Handlers.
  signalTable.CancelButtonClicked = function(caller)
    
    Echo("Cancel button clicked.")
    Obj.Delete(screenOverlay, Obj.Index(baseInput))
    
  end  
  
  signalTable.ApplyButtonClicked = function(caller)
    
    Echo("Apply button clicked.")    
    
    if (applyButton.BackColor == colorBackground) then
      applyButton.BackColor = colorBackgroundPlease
    else
      applyButton.BackColor = colorBackground
    end  
    
  end
  
  signalTable.CheckBoxClicked = function(caller)
  
    Echo("Checkbox '" .. caller.Text .. "' clicked. State = " .. caller.State)
    
    if (caller.State == 1) then
      caller.State = 0
    else
      caller.State = 1
    end
  
  end
  
end

-- Run the plugin.
return CreateCheckBoxDialog
  ```
</details>

### Input Dialog
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="472" height="294" alt="InputDlg" src="https://github.com/user-attachments/assets/529f24a5-770f-4f75-93c2-bf8a31dc8d23" />
</p>



```LUA
local pluginName = select(1, ...)
local componentName = select(2, ...)
local signalTable = select(3, ...)
local myHandle = select(4, ...)

function CreateInputDialog(displayHandle)  
 
   -- Get the index of the display on which to create the dialog.
  local displayIndex = Obj.Index(GetFocusDisplay())
  if displayIndex > 5 then
    displayIndex = 1
  end
  
  -- Get the colors.
  local colorTransparent = Root().ColorTheme.ColorGroups.Global.Transparent
  local colorBackground = Root().ColorTheme.ColorGroups.Button.Background
  local colorBackgroundPlease = Root().ColorTheme.ColorGroups.Button.BackgroundPlease
  local colorPartlySelected = Root().ColorTheme.ColorGroups.Global.PartlySelected
  local colorPartlySelectedPreset = Root().ColorTheme.ColorGroups.Global.PartlySelectedPreset
  
  -- Get the overlay.
  local display = GetDisplayByIndex(displayIndex)
  local screenOverlay = display.ScreenOverlay
  
  -- Delete any UI elements currently displayed on the overlay.
  screenOverlay:ClearUIChildren()   
  
  -- Create the dialog base.
  local dialogWidth = 650
  local baseInput = screenOverlay:Append("BaseInput")
  baseInput.Name = "DMXTesterWindow"
  baseInput.H = "0"
  baseInput.W = dialogWidth
  baseInput.MaxSize = string.format("%s,%s", display.W * 0.8, display.H)
  baseInput.MinSize = string.format("%s,0", dialogWidth - 100)
  baseInput.Columns = 1  
  baseInput.Rows = 2
  baseInput[1][1].SizePolicy = "Fixed"
  baseInput[1][1].Size = "60"
  baseInput[1][2].SizePolicy = "Stretch"
  baseInput.AutoClose = "No"
  baseInput.CloseOnEscape = "Yes"
  
  -- Create the title bar.
  local titleBar = baseInput:Append("TitleBar")
  titleBar.Columns = 2  
  titleBar.Rows = 1
  titleBar.Anchors = "0,0"
  titleBar[2][2].SizePolicy = "Fixed"
  titleBar[2][2].Size = "50"
  titleBar.Texture = "corner2"
  
  local titleBarIcon = titleBar:Append("TitleButton")
  titleBarIcon.Text = "Dialog Example"
  titleBarIcon.Texture = "corner1"
  titleBarIcon.Anchors = "0,0"
  titleBarIcon.Icon = "star"
  
  local titleBarCloseButton = titleBar:Append("CloseButton")
  titleBarCloseButton.Anchors = "1,0"
  titleBarCloseButton.Texture = "corner2"
  
  -- Create the dialog's main frame.
  local dlgFrame = baseInput:Append("DialogFrame")
  dlgFrame.H = "100%"
  dlgFrame.W = "100%"
  dlgFrame.Columns = 1  
  dlgFrame.Rows = 3
  dlgFrame.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  dlgFrame[1][1].SizePolicy = "Fixed"
  dlgFrame[1][1].Size = "60"
  dlgFrame[1][2].SizePolicy = "Fixed"
  dlgFrame[1][2].Size = "200"
  dlgFrame[1][3].SizePolicy = "Fixed"  
  dlgFrame[1][3].Size = "80"    
  
  -- Create the sub title.
  -- This is row 1 of the dlgFrame.
  local subTitle = dlgFrame:Append("UIObject")
  subTitle.Text = "This example shows multiple inputs."
  subTitle.ContentDriven = "Yes"
  subTitle.ContentWidth = "No"
  subTitle.TextAutoAdjust = "No"
  subTitle.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  subTitle.Padding = {
    left = 20,
    right = 20,
    top = 15,
    bottom = 15
  }
  subTitle.Font = "Medium20"
  subTitle.HasHover = "No"
  subTitle.BackColor = colorTransparent  
  
  -- Create the inputs grid.
  -- This is row 2 of the dlgFrame.
  local inputsGrid = dlgFrame:Append("UILayoutGrid")
  inputsGrid.Columns = 10
  inputsGrid.Rows = 3
  inputsGrid.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  inputsGrid.Margin = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 5    
  }
  
  -- Create the UI elements for the first input.
  local input1Icon = inputsGrid:Append("Button")
  input1Icon.Text = ""
  input1Icon.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  input1Icon.Icon = "Time"
  input1Icon.Margin = {
    left = 0,
    right = 2,
    top = 0,
    bottom = 2    
  }
  input1Icon.HasHover = "No";
  
  local input1Label = inputsGrid:Append("UIObject")
  input1Label.Text = "Input 1 - Integer"
  input1Label.TextalignmentH = "Left"
  input1Label.Anchors = {
    left = 1,
    right = 5,
    top = 0,
    bottom = 0
  }
  input1Label.Padding = "5,5"
  input1Label.Margin = {
    left = 2,
    right = 2,
    top = 0,
    bottom = 2    
  }
  input1Label.HasHover = "No";
  
  local input1LineEdit = inputsGrid:Append("LineEdit")
  input1LineEdit.Margin = {
    left = 2,
    right = 0,
    top = 0,
    bottom = 2
  }
  input1LineEdit.Prompt = "Value 1: "
  input1LineEdit.TextAutoAdjust = "Yes"
  input1LineEdit.Anchors = {
    left = 6,
    right = 9,
    top = 0,
    bottom = 0
  }
  input1LineEdit.Padding = "5,5"
  input1LineEdit.Filter = "0123456789"
  input1LineEdit.VkPluginName = "TextInputNumOnly"
  input1LineEdit.Content = ""
  input1LineEdit.MaxTextLength = 6
  input1LineEdit.HideFocusFrame = "Yes"
  input1LineEdit.PluginComponent = myHandle
  input1LineEdit.TextChanged = "OnInput1TextChanged"  
  
  -- Create the UI elements for the second input.
  local input2Icon = inputsGrid:Append("Button")
  input2Icon.Text = ""
  input2Icon.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  input2Icon.Icon = "tools"   
  input2Icon.Margin = {
    left = 0,
    right = 2,
    top = 2,
    bottom = 2    
  }  
  input2Icon.HasHover = "No";
  input2Icon.BackColor = colorPartlySelected
  
  local input2Label = inputsGrid:Append("UIObject")
  input2Label.Text = "Input 2 - Decimal"
  input2Label.TextalignmentH = "Left"  
  input2Label.Anchors = {
    left = 1,
    right = 5,
    top = 1,
    bottom = 1
  }
  input2Label.Padding = "5,5"
  input2Label.Margin = {
    left = 2,
    right = 2,
    top = 2,
    bottom = 2    
  }  
  input2Label.HasHover = "No"; 
  input2Label.BackColor = colorPartlySelected
  
  local input2LineEdit = inputsGrid:Append("LineEdit")
  input2LineEdit.Margin = {
    left = 2,
    right = 0,
    top = 2,
    bottom = 2
  }
  input2LineEdit.Prompt = "Value 2: "
  input2LineEdit.TextAutoAdjust = "Yes"
  input2LineEdit.Anchors = {
    left = 6,
    right = 9,
    top = 1,
    bottom = 1
  }
  input2LineEdit.Padding = "5,5"
  input2LineEdit.Filter = "0123456789."
  input2LineEdit.VkPluginName = "TextInputNumOnly"
  input2LineEdit.Content = ""
  input2LineEdit.MaxTextLength = 8
  input2LineEdit.HideFocusFrame = "Yes"
  input2LineEdit.PluginComponent = myHandle
  input2LineEdit.TextChanged = "OnInput2TextChanged" 
  
  -- Create the UI elements for the third input.
  local input3Icon = inputsGrid:Append("Button")
  input3Icon.Text = ""
  input3Icon.Anchors = {
    left = 0,
    right = 0,
    top = 2,
    bottom = 2
  }
  input3Icon.Icon = "object_sequence"   
  input3Icon.Margin = {
    left = 0,
    right = 2,
    top = 2,
    bottom = 2    
  }   
  input3Icon.HasHover = "No";  
  input3Icon.BackColor = colorPartlySelectedPreset
  
  local input3Label = inputsGrid:Append("UIObject")
  input3Label.Text = "Input 3 - Text"
  input3Label.TextalignmentH = "Left"
  input3Label.Anchors = {
    left = 1,
    right = 5,
    top = 2,
    bottom = 2
  }
  input3Label.Padding = "5,5"
  input3Label.Margin = {
    left = 2,
    right = 2,
    top = 2,
    bottom = 2    
  }    
  input3Label.HasHover = "No";    
  input3Label.BackColor = colorPartlySelectedPreset
  
  local input3LineEdit = inputsGrid:Append("LineEdit")
  input3LineEdit.Margin = {
    left = 2,
    right = 0,
    top = 2,
    bottom = 2
  }
  input3LineEdit.Prompt = "Value 3: "
  input3LineEdit.TextAutoAdjust = "Yes"
  input3LineEdit.Anchors = {
    left = 6,
    right = 9,
    top = 2,
    bottom = 2
  }
  input3LineEdit.Padding = "5,5"
  input3LineEdit.VkPluginName = "TextInput"
  input3LineEdit.Content = ""
  input3LineEdit.MaxTextLength = 10
  input3LineEdit.HideFocusFrame = "Yes"
  input3LineEdit.PluginComponent = myHandle
  input3LineEdit.TextChanged = "OnInput3TextChanged" 
  
  -- Create the button grid.
  -- This is row 3 of the dlgFrame.
  local buttonGrid = dlgFrame:Append("UILayoutGrid")
  buttonGrid.Columns = 2
  buttonGrid.Rows = 1
  buttonGrid.Anchors = {
    left = 0,
    right = 0,
    top = 2,
    bottom = 2
  }
  
  local applyButton = buttonGrid:Append("Button");
  applyButton.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  applyButton.Textshadow = 1;
  applyButton.HasHover = "Yes";
  applyButton.Text = "Apply";
  applyButton.Font = "Medium20";
  applyButton.TextalignmentH = "Centre";
  applyButton.PluginComponent = myHandle
  applyButton.Clicked = "ApplyButtonClicked"  

  local cancelButton = buttonGrid:Append("Button");
  cancelButton.Anchors = {
    left = 1,
    right = 1,
    top = 0,
    bottom = 0
  }
  cancelButton.Textshadow = 1;
  cancelButton.HasHover = "Yes";
  cancelButton.Text = "Cancel";
  cancelButton.Font = "Medium20";
  cancelButton.TextalignmentH = "Centre";
  cancelButton.PluginComponent = myHandle
  cancelButton.Clicked = "CancelButtonClicked"
  cancelButton.Visible = "Yes"  
  
  -- Handlers.
  signalTable.CancelButtonClicked = function(caller)
    
    Echo("Cancel button clicked.")
    Obj.Delete(screenOverlay, Obj.Index(baseInput))
    
  end  
  
  signalTable.ApplyButtonClicked = function(caller)
    
    Echo("Apply button clicked.")    
    
    if (applyButton.BackColor == colorBackground) then
      applyButton.BackColor = colorBackgroundPlease
    else
      applyButton.BackColor = colorBackground
    end  
    
  end
  
  signalTable.OnInput1TextChanged = function(caller)
 
    Echo("Input1 changed: '" .. caller.Content .. "'")
    
  end
  
  signalTable.OnInput2TextChanged = function(caller)
 
    Echo("Input2 changed: '" .. caller.Content .. "'")
    
  end  
  
  signalTable.OnInput3TextChanged = function(caller)
 
    Echo("Input3 changed: '" .. caller.Content .. "'")
    
  end   
  
end

-- Run the plugin.
return CreateInputDialog
  
  ```
</details>

### Fader Dialog
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="470" height="286" alt="FaderDlg" src="https://github.com/user-attachments/assets/12a8054b-233c-49dd-a47c-c5d6ca4c2d4a" />
</p>



```LUA
local pluginName = select(1, ...)
local componentName = select(2, ...)
local signalTable = select(3, ...)
local myHandle = select(4, ...)

function CreateFaderDialog(displayHandle)  
 
   -- Get the index of the display on which to create the dialog.
  local displayIndex = Obj.Index(GetFocusDisplay())
  if displayIndex > 5 then
    displayIndex = 1
  end
  
  -- Get the colors.
  local colorTransparent = Root().ColorTheme.ColorGroups.Global.Transparent
  local colorBackground = Root().ColorTheme.ColorGroups.Button.Background
  local colorBackgroundPlease = Root().ColorTheme.ColorGroups.Button.BackgroundPlease
  
  -- Get the overlay.
  local display = GetDisplayByIndex(displayIndex)
  local screenOverlay = display.ScreenOverlay
  
  -- Delete any UI elements currently displayed on the overlay.
  screenOverlay:ClearUIChildren()   
  
  -- Create the dialog base.
  local dialogWidth = 650
  local baseInput = screenOverlay:Append("BaseInput")
  baseInput.Name = "DMXTesterWindow"
  baseInput.H = "0"
  baseInput.W = dialogWidth
  baseInput.MaxSize = string.format("%s,%s", display.W * 0.8, display.H)
  baseInput.MinSize = string.format("%s,400", dialogWidth - 100)
  baseInput.Columns = 1  
  baseInput.Rows = 2
  baseInput[1][1].SizePolicy = "Fixed"
  baseInput[1][1].Size = "60"
  baseInput[1][2].SizePolicy = "Stretch"
  baseInput.AutoClose = "No"
  baseInput.CloseOnEscape = "Yes"
  
  -- Create the title bar.
  local titleBar = baseInput:Append("TitleBar")
  titleBar.Columns = 2  
  titleBar.Rows = 1
  titleBar.Anchors = "0,0"
  titleBar[2][2].SizePolicy = "Fixed"
  titleBar[2][2].Size = "50"
  titleBar.Texture = "corner2"
  
  local titleBarIcon = titleBar:Append("TitleButton")
  titleBarIcon.Text = "Dialog Example"
  titleBarIcon.Texture = "corner1"
  titleBarIcon.Anchors = "0,0"
  titleBarIcon.Icon = "star"
  
  local titleBarCloseButton = titleBar:Append("CloseButton")
  titleBarCloseButton.Anchors = "1,0"
  titleBarCloseButton.Texture = "corner2"
  
  -- Create the dialog's main frame.
  local dlgFrame = baseInput:Append("DialogFrame")
  dlgFrame.H = "100%"
  dlgFrame.W = "100%"
  dlgFrame.Columns = 1  
  dlgFrame.Rows = 3
  dlgFrame.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  dlgFrame[1][1].SizePolicy = "Fixed"
  dlgFrame[1][1].Size = "60"
  dlgFrame[1][2].SizePolicy = "Stretch"
  --dlgFrame[1][2].Size = "200"
  dlgFrame[1][3].SizePolicy = "Fixed"  
  dlgFrame[1][3].Size = "80"    
  
  -- Create the sub title.
  -- This is row 1 of the dlgFrame.
  local subTitle = dlgFrame:Append("UIObject")
  subTitle.Text = "This example shows multiple faders."
  subTitle.ContentDriven = "Yes"
  subTitle.ContentWidth = "No"
  subTitle.TextAutoAdjust = "No"
  subTitle.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  subTitle.Padding = {
    left = 20,
    right = 20,
    top = 15,
    bottom = 15
  }
  subTitle.Font = "Medium20"
  subTitle.HasHover = "No"
  subTitle.BackColor = colorTransparent  
  
  -- Create the fader grid.
  -- This is row 2 of the dlgFrame.
  local faderGrid = dlgFrame:Append("UILayoutGrid")
  faderGrid.Columns = 3
  faderGrid.Rows = 1
  faderGrid.Anchors = {
    left = 0,
    right = 0,
    top = 1,
    bottom = 1
  }
  faderGrid.Margin = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 5    
  }
  
  local fader1 = faderGrid:Append("UiFader")
  fader1.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  fader1.Text = "Fader 1"
  fader1.Changed = "OnOutputLevelChanged"
  fader1.PluginComponent = myHandle
  
  local fader2 = faderGrid:Append("UiFader")
  fader2.Anchors = {
    left = 1,
    right = 1,
    top = 0,
    bottom = 0
  }
  fader2.Text = "Fader 2"
  fader2.Changed = "OnOutputLevelChanged"
  fader2.PluginComponent = myHandle  
  
  local fader3 = faderGrid:Append("UiFader")
  fader3.Anchors = {
    left = 2,
    right = 2,
    top = 0,
    bottom = 0
  }
  fader3.Text = "Fader 3"
  fader3.Changed = "OnOutputLevelChanged"
  fader3.PluginComponent = myHandle
  
  -- Create the button grid.
  -- This is row 3 of the dlgFrame.
  local buttonGrid = dlgFrame:Append("UILayoutGrid")
  buttonGrid.Columns = 2
  buttonGrid.Rows = 1
  buttonGrid.Anchors = {
    left = 0,
    right = 0,
    top = 2,
    bottom = 2
  }
  
  local applyButton = buttonGrid:Append("Button");
  applyButton.Anchors = {
    left = 0,
    right = 0,
    top = 0,
    bottom = 0
  }
  applyButton.Textshadow = 1;
  applyButton.HasHover = "Yes";
  applyButton.Text = "Apply";
  applyButton.Font = "Medium20";
  applyButton.TextalignmentH = "Centre";
  applyButton.PluginComponent = myHandle
  applyButton.Clicked = "ApplyButtonClicked"  

  local cancelButton = buttonGrid:Append("Button");
  cancelButton.Anchors = {
    left = 1,
    right = 1,
    top = 0,
    bottom = 0
  }
  cancelButton.Textshadow = 1;
  cancelButton.HasHover = "Yes";
  cancelButton.Text = "Cancel";
  cancelButton.Font = "Medium20";
  cancelButton.TextalignmentH = "Centre";
  cancelButton.PluginComponent = myHandle
  cancelButton.Clicked = "CancelButtonClicked"
  cancelButton.Visible = "Yes"
  
  -- Resizer.
  local resizer = baseInput:Append("ResizeCorner")
  resizer.Anchors = "0,1" 
  resizer.AlignmentH = "Right"
  resizer.AlignmentV = "Bottom"  
  
  -- Handlers.
  signalTable.CancelButtonClicked = function(caller)
    
    Echo("Cancel button clicked.")
    Obj.Delete(screenOverlay, Obj.Index(baseInput))
    
  end  
  
  signalTable.ApplyButtonClicked = function(caller)
    
    Echo("Apply button clicked.")    
    
    if (applyButton.BackColor == colorBackground) then
      applyButton.BackColor = colorBackgroundPlease
    else
      applyButton.BackColor = colorBackground
    end  
    
  end
  
  signalTable.OnOutputLevelChanged = function(caller)
 
    Echo(caller.Text .. " changed: '" .. caller.Value .. "'")
    
  end
  
end

-- Run the plugin.
return CreateFaderDialog
  
  ```
</details>


---
### UI Examples By: [ahuramazda](https://forum.malighting.com/user/2423-ahuramazda/)

### Property Input Example
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="209" height="62" alt="PropertyInput" src="https://github.com/user-attachments/assets/0a543838-f08a-480a-a195-e5ad2b148f7f" />
</p>



```LUA
return function ()
    local dialog = GetFocusDisplay().ScreenOverlay:Append('BaseInput')
    dialog.H, dialog.W = 100, 300
    dialog.columns = 2
    local property_control1 = dialog:Append('PropertyInput')
    property_control1.anchors = '0,1,0,1'
    property_control1.target = CurrentProfile()
    property_control1.Property='screenencoder'
    local property_control2 = dialog:Append('PropertyInput')
    property_control2.anchors = '1,1,1,1'
    property_control2.target = CurrentProfile()
    property_control2.Property='colorreadout'
end
  ```
</details>

### Indicator Button Example
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="211" height="58" alt="IndicatorButton" src="https://github.com/user-attachments/assets/a8e4371f-5542-475f-ac78-63905ea2ffe0" />
</p>



```LUA
return function ()
    local dialog = GetFocusDisplay().ScreenOverlay:Append('BaseInput')
    dialog.H, dialog.W = 100, 300
    local button = dialog:Append('IndicatorButton')    
    button.textleftcorner = 'Berry'
    button.colorindicatorheight = 0
    button.text = 'Strawberry'
end
  ```
</details>

### Scroll + Autoscroll Example
<details> <Summary>Click to Expand</summary>


[ScrollAndAutoScroll.webm](https://github.com/user-attachments/assets/52b86500-d604-48d1-9184-eae12a557582)



```LUA
local my_table,this_component = select(3,...)
local amount_of_lines = 1000
local scroll_step = 2

local function create_ui_object(parent,class,properties)
    local element = parent:Append(class)
    for k, v in pairs(properties) do
        element[k] = v
    end
    return element, element[1], element[2]
end

return function ()
    local base_input,base_input_rows = create_ui_object(GetFocusDisplay().ScreenOverlay,'ShadedOverlay',{
        alignmenth = 'Center',
        alignmentv = 'Center',
        H = 900,
        W = 700,
        rows = 2
    })
    base_input_rows[1].SizePolicy = 'Stretch'
    base_input_rows[1].Size = 10
    base_input_rows[2].SizePolicy = 'Stretch'
    base_input_rows[2].Size = 1

    local scroll_container = create_ui_object(base_input,'ScrollContainer',{
        anchors = '0,0'
    })

    local scrollbox = create_ui_object(scroll_container,'ScrollBox',{
    })

    local text_view = create_ui_object(scrollbox,'UIObject',{
        text = string.rep('I\'m the line\n',amount_of_lines),
        ContentDriven = true,
        TextalignmentH = 'Left',
        font = 'Console20',
        BackColor = 'Global.Transparent'
    })

    local autoscroll_toggle = create_ui_object(base_input,'Button',{
        text = 'Toggle autoscroll',
        anchors = '0,1',
        clicked = 'autoscroll_toggle',
        PluginComponent = this_component
    })

    function my_table.autoscroll_toggle(caller)
        if caller.state == 1 then
            caller.state = 0
        else
            caller.state = 1
        end
    end

    local function scroll(_,_,cntxt)
        while IsObjectValid(cntxt) do
            if cntxt.state == 1 then
                scrollbox:ScrollDo(Enums.ScrollType.Vertical, Enums.ScrollParamEntity.Area, Enums.ScrollParamValueType.Relative, scroll_step, false)
            end
            coroutine.yield(0)
        end
    end

    Timer(scroll,0,1,nil,autoscroll_toggle)
end
  ```
</details>

### Numeric Input Example
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="239" height="297" alt="NumericInput" src="https://github.com/user-attachments/assets/486c1a4a-8bcf-4bbd-984d-06bfa1727272" />
</p>



```LUA

local function NumInput(title,value,length)
    local v
    local num_input = Root().Menus.TextInputNumOnly
    if num_input then
        local num_input_UI = num_input:CommandCall(nil,false)
        if num_input_UI then
            num_input_UI:InputSetTitle(title)
            num_input_UI:InputSetMaxLength(length)
            num_input_UI:InputSetValue(value)
            local result = num_input_UI:InputRun()
            if result then
                v = tonumber(result.Value)
            end
            num_input_UI:Parent():Remove(num_input_UI:Index())
            coroutine.yield()
        end
    end
    return v
end 

local function num_input_test()
    Echo(NumInput('My num input','123',0))
end 

return num_input_test
  ```
</details>

### Left Or Right Click Example
<details> <Summary>Click to Expand</summary>


<p align="center">
  <img width="243" height="142" alt="LeftOrRightClick" src="https://github.com/user-attachments/assets/3449b095-25fe-41dd-97d2-b56d32438cf5" />
</p>



```LUA
local my_table, my_handle = select(3, ...)

my_table.click_handler = function(caller, _, buttonID)
  if buttonID == 1 then 
    PopupInput{caller = GetFocusDisplay(), items = {'one','two','three'}}

  else
    caller.state = caller.state==0 and 1 or 0
  end
end

return function()
  local dialog = GetFocusDisplay().ScreenOverlay:Append('BaseInput')
  dialog.H, dialog.W = 100, 300
  local button = dialog:Append('Button')
  button.text = 'Hello World'
  button.plugincomponent = my_handle
  button.clicked = 'click_handler'
end

  ```
</details>

---

### UI Examples By: [vasyl](https://forum.malighting.com/user/23740-vasyl)
### DynamicUIButtons
<details> <Summary>Click to Expand</summary> <Summary>Click to Expand</summary>


[DyanmicUIBUttons.webm](https://github.com/user-attachments/assets/8fa7e288-a4b1-423a-b979-ed2f755c46d8)



```LUA
local signalTable = select(3, ...)
local myHandle = select(4, ...)
local my_table = select(3, ...)


my_table.buttonCount = my_table.buttonCount or 1


signalTable.buttonarray_handler = function(caller)
    local idx = 0
    if caller and caller.Name then
        local n = string.match(caller.Name, 'Button(%d+)')
        if n then idx = tonumber(n) end
    end
    Printf('Button ' .. idx .. ' clicked!')
end

signalTable.addonebutton = function()
    my_table.buttonCount = my_table.buttonCount + 1
    MainPlugin()
end

signalTable.removeonebutton = function()
    if my_table.buttonCount > 1 then
        my_table.buttonCount = my_table.buttonCount - 1
        MainPlugin()
    end
end


function MainPlugin()
    local screenOverlay = GetFocusDisplay().ScreenOverlay
    screenOverlay:ClearUIChildren()

    local baseInput = GetFocusDisplay().ScreenOverlay:Append('BaseInput')
    baseInput.Name = 'DMXTesterWindow'
    baseInput.H = 0
    baseInput.W = 1200
    baseInput.Columns = 1
    baseInput.Rows = 2
    baseInput[1][1].SizePolicy = 'Fixed'
    baseInput[1][1].Size = 60
    baseInput[1][2].SizePolicy = 'Stretch'
    baseInput.AutoClose = 'No'
    baseInput.CloseOnEscape = 'Yes'

    local titleBar = baseInput:Append('TitleBar')
    titleBar.Columns = 2
    titleBar.Rows = 1
    titleBar.Anchors = '0,0'
    titleBar[2][2].SizePolicy = 'Fixed'
    titleBar[2][2].Size = 50
    titleBar.Texture = 'corner2'

    local titleBarIcon = titleBar:Append('TitleButton')
    titleBarIcon.Text = 'Dialog Example'
    titleBarIcon.Texture = 'corner1'
    titleBarIcon.Anchors = '0,0'
    titleBarIcon.Icon = 'star'

    local titleBarCloseButton = titleBar:Append('CloseButton')
    titleBarCloseButton.Anchors = '1,0'
    titleBarCloseButton.Texture = 'corner2'

    local dlgFrame = baseInput:Append('DialogFrame')
    dlgFrame.H = '100%'
    dlgFrame.W = '100%'
    dlgFrame.Columns = 2
    dlgFrame.Rows = 1
    dlgFrame.Anchors = '0,1'
    dlgFrame[1][1].SizePolicy = 'Fixed'
    dlgFrame[1][1].Size = 100
    dlgFrame[2][1].SizePolicy = 'Fixed'
    dlgFrame[2][1].Size = 50
    dlgFrame[2][2].SizePolicy = 'Stretch'

    local buttongrid = dlgFrame:Append('UILayoutGrid')
    buttongrid.Columns = 1
    buttongrid.Rows = 2
    buttongrid.Anchors = { left = 0, right = 0, top = 0, bottom = 0 }

    local buttonPlus = buttongrid:Append('Button')
    buttonPlus.Icon = 'Plus'
    buttonPlus.Anchors = { left = 0, right = 0, top = 0, bottom = 0 }
    buttonPlus.clicked = 'addonebutton'
    buttonPlus.plugincomponent = myHandle

    local buttonMinus = buttongrid:Append('Button')
    buttonMinus.Icon = 'Minus'
    buttonMinus.Anchors = { left = 0, right = 0, top = 1, bottom = 1 }
    buttonMinus.clicked = 'removeonebutton'
    buttonMinus.plugincomponent = myHandle

    local buttonarray = dlgFrame:Append('UILayoutGrid')
    buttonarray.Columns = my_table.buttonCount
    buttonarray.Rows = 1
    buttonarray.Anchors = { left = 1, right = 1, top = 0, bottom = 0 }
    for i = 1, my_table.buttonCount do
        local btn = buttonarray:Append('Button')
        btn.Text = 'Button' .. i
        btn.Name = 'Button' .. i
        btn.Anchors = { left = i - 1, right = i - 1, top = 0, bottom = 0 }
        btn.clicked = 'buttonarray_handler'
        btn.plugincomponent = myHandle
    end
end

return MainPlugin
  ```
</details>
