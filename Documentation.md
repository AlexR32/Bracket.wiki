# Window
```js
<table> Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/AlexR32/BracketRewrite/main/Library.lua"))()
<table> Window = Library(<table> Options)
```
### Options
always available options
Option|Type|Definition
-|-|-
Name|String|Window Name
Color|Color3|Main Color of Window
Enabled|Boolean|Determines when the library will be opened or closed on load

options available on load:
Option|Type|Definition
-|-|-
Background|ImageLabel|Window Background Image
### Functions
#### ChangeName
```js
<void> Window:ChangeName(<string> Name)
```
#### ChangeColor
```js
<void> Window:ChangeColor(<Color3> Color)
```
#### Toggle
```js
<void> Window:Toggle(<boolean> State)
```
## Tab
```js
<table> Tab = Window:AddTab(<table> Options)
```
### Options
Option|Type|Definition
-|-|-
Name|String|Tab Name
### Functions
#### ChangeName
```js
<void> Tab:ChangeName(<string> Name)
```
### Section
```js
<table> Section = Tab:AddSection(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Section Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
#### Functions
##### ChangeName
```js
<void> Section:ChangeName(<string> Name)
```
p.s you can use items in tab and section
### Label
```js
<table> Label = Tab:AddLabel(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Text|String|Label Text
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest | nil
#### Functions
##### ChangeText
```js
<void> Label:ChangeText(<string> Text)
```
### Button
```js
<table> Button = Tab:AddButton(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Button Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Callback|Function|Executes code when you click button
#### Functions
##### ChangeName
```js
<void> Button:ChangeName(<string> Name)
```
##### ChangeCallback
```js
<void> Button:ChangeCallback(<function> Callback)
```
### Toggle
```js
<table> Toggle = Tab:AddToggle(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Toggle Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Value|Boolean|Determines state of toggle by default|true \| false
Callback|Function|Executes code when you click toggle|State
#### Functions
##### ChangeName
```js
<void> Toggle:ChangeName(<string> Name)
```
##### ChangeValue
```js
<void> Toggle:ChangeValue(<boolean> State)
```
##### ChangeCallback
```js
<void> Toggle:ChangeCallback(<function> Callback)
```
##### AddBind
```js
<table> Toggle:AddBind(<table> Options)
```
See [Bind](https://github.com/AlexR32/BracketRewrite/wiki/Documentation#bind) for list of options and functions
### Slider
```js
<table> Slider = Tab:AddSlider(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Slider Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Max|Number|Max number
Min|Number|Min number
Precise|Number|Determines where point will be after an integer (0 = integer)
Unit|String|Determines what unit behind the number
Value|Number|Determines value of slider by default
Callback|Function|Executes code when you click button|Number
#### Functions
##### ChangeName
```js
<void> Slider:ChangeName(<string> Name)
```
##### ChangeValue
```js
<void> Slider:ChangeValue(<number> Value)
```
##### ChangeCallback
```js
<void> Slider:ChangeCallback(<function> Callback)
```
### Textbox
```js
<table> Textbox = Tab:AddTextbox(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Textbox Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Text|String|Textbox text by default
Placeholder|String|Placeholder for textbox by default
NumbersOnly|Boolean|callback only numbers?
Callback|Function|Executes code when you press enter on textbox
#### Functions
##### ChangeName
```js
<void> Textbox:ChangeName(<string> Name)
```
##### ChangeText
```js
<void> Textbox:ChangeText(<string> Text)
```
##### ChangePlaceholder
```js
<void> Textbox:ChangePlaceholder(<string> Text)
```
##### ChangeCallback
```js
<void> Textbox:ChangeCallback(<function> Callback)
```
### Bind
```js
<table> Bind = Tab:AddBind(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Keybind Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Key|String|Determines what key will be by default
Mouse|Boolean|Toggle mouse binds?
Callback|Function|Executes code when you press key|Pressed \| Key
Blacklist|Table|Already have some blacklisted buttons
#### Functions
##### ChangeName
```js
<void> Bind:ChangeName(<string> Name)
```
##### ChangeCallback
```js
<void> Bind:ChangeCallback(<function> Callback)
```
### Dropdown
```js
<table> Dropdown = Tab:AddDropdown(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Dropdown Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
List|Table|adds options in list
Default|String|Chooses default option in list
Callback|Function|Executes code when choosing option|Option Name
#### Functions
##### ChangeName
```js
<void> Dropdown:ChangeName(<string> Name)
```
##### AddOption
```js
<void> Dropdown:AddOption(<string> Name)
```
##### RemoveOption
```js
<void> Dropdown:RemoveOption(<string> Name)
```
##### SelectOption
```js
<void> Dropdown:SelectOption(<string> Name)
```
### Colorpicker
```js
<table> Colorpicker = Tab:AddColorpicker(<table> Options)
```
#### Options
Option|Type|Definition|Value
-|-|-|-
Name|String|Colorpicker Name
Side|String|Determines on what side of tab it will be|Right \| Left \| Longest \| nil
|||
Color|Color3|Default color
Callback|Function|Executes code when choosing color
#### Functions
##### ChangeName
```js
<void> Dropdown:ChangeName(<string> Name)
```
##### ChangeColor
```js
<void> Colorpicker:ChangeColor(<Color3> Color)
```
##### ChangeCallback
```js
<void> Colorpicker:ChangeCallback(<function> Callback)
```