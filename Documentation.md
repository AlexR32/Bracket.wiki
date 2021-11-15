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
Side|String|Determines on what side of tab it will be|Right / Left / Longest / nil
#### Functions
##### ChangeName
```js
<void> Section:ChangeName(<string> Name)
```
