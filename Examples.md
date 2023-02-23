# Bracket V3
```lua
local Config = {
    WindowName = "Example Library",
	Color = Color3.fromRGB(255,128,64),
	Keybind = Enum.KeyCode.RightBracket
}

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/AlexR32/Roblox/main/BracketV3.lua"))()
local Window = Library:CreateWindow(Config, game:GetService("CoreGui"))

local Tab1 = Window:CreateTab("Example")
local Tab2 = Window:CreateTab("UI Settings")

local Section1 = Tab1:CreateSection("First Section")
local Section2 = Tab1:CreateSection("Second Section")
local Section3 = Tab2:CreateSection("Menu")
local Section4 = Tab2:CreateSection("Background")

local Label1 = Section1:CreateLabel("Label 1")
Label1:UpdateText("lol")
-------------
local Button1 = Section1:CreateButton("Button 1", function()
	print("Click Button 1")
end)
Button1:AddToolTip("Button 1 ToolTip")
-------------
local Toggle1 = Section1:CreateToggle("Toggle 1", nil, function(State)
	print(State)
end)
Toggle1:AddToolTip("Toggle 1 ToolTip")
Toggle1:CreateKeybind("Y", function(Key)
	print(Key)
end)

local TextBox1 = Section1:CreateTextBox("TextBox 1", "Only numbers", true, function(Value)
	print(Value)
end)
TextBox1:AddToolTip("Yes only numbers")
TextBox1:SetValue("new value here")
Section1:CreateTextBox("TextBox 1\nMultiline", "numbers and letters", false, function(String)
	print(String)
end)
-------------
local Slider1 = Section1:CreateSlider("Slider 1", 0,100,nil,true, function(Value)
	print(Value)
end)
Slider1:AddToolTip("Slider 1 ToolTip")
Slider1:SetValue(50)
-------------
local Dropdown1 = Section1:CreateDropdown("Dropdown 1", {"Option 1","Option 2","Option 3"}, function(String)
	print(String)
end)
Dropdown1:AddToolTip("Dropdown 1 ToolTip")
Dropdown1:SetOption("Option 1")
-------------
local Colorpicker1 = Section1:CreateColorpicker("Colorpicker 1", function(Color)
	print(Color)
end)
Colorpicker1:AddToolTip("Colorpicker 1 ToolTip")
Colorpicker1:UpdateColor(Color3.fromRGB(255,0,0))
-------------
Section2:CreateLabel("Label 2\nMultiline")
-------------
local Button2 = Section2:CreateButton("Button 2\nMultiline", function()
	print("Click Button 2")
end)
Button2:AddToolTip("Button 2 ToolTip\nMultiline")
-------------
local Toggle2 = Section2:CreateToggle("Toggle 2\nMultiline", nil, function(State)
	print(State)
end)
Toggle2:AddToolTip("Toggle 2 ToolTip\nMultiline")
Toggle2:CreateKeybind("U", function(Key)
	print(Key)
end)
-------------
local Slider2 = Section2:CreateSlider("Slider 2\nMultiline", 0,100,nil,false, function(Value)
	print(Value)
end)
Slider2:AddToolTip("Slider 2 ToolTip\nMultiline")
Slider2:SetValue(25)
-------------
local Dropdown2 = Section2:CreateDropdown("Dropdown 2\nMultiline", {"Option 4","Option 5","Option 6"}, function(String)
	print(String)
end)
Dropdown2:AddToolTip("Dropdown 2 ToolTip")
Dropdown2:SetOption("Option 6")
-------------
local Colorpicker2 = Section2:CreateColorpicker("Colorpicker 2\nMultiline", function(Color)
	print(Color)
end)
Colorpicker2:AddToolTip("Colorpicker 2 ToolTip")
Colorpicker2:UpdateColor(Color3.fromRGB(0,0,255))
-------------
local Toggle3 = Section3:CreateToggle("UI Toggle", nil, function(State)
	Window:Toggle(State)
end)
Toggle3:CreateKeybind(tostring(Config.Keybind):gsub("Enum.KeyCode.", ""), function(Key)
	Config.Keybind = Enum.KeyCode[Key]
end)
Toggle3:SetState(true)

local Colorpicker3 = Section3:CreateColorpicker("UI Color", function(Color)
	Window:ChangeColor(Color)
end)
Colorpicker3:UpdateColor(Config.Color)

-- credits to jan for patterns
local Dropdown3 = Section4:CreateDropdown("Image", {"Default","Hearts","Abstract","Hexagon","Circles","Lace With Flowers","Floral"}, function(Name)
	if Name == "Default" then
		Window:SetBackground("2151741365")
	elseif Name == "Hearts" then
		Window:SetBackground("6073763717")
	elseif Name == "Abstract" then
		Window:SetBackground("6073743871")
	elseif Name == "Hexagon" then
		Window:SetBackground("6073628839")
	elseif Name == "Circles" then
		Window:SetBackground("6071579801")
	elseif Name == "Lace With Flowers" then
		Window:SetBackground("6071575925")
	elseif Name == "Floral" then
		Window:SetBackground("5553946656")
	end
end)
Dropdown3:SetOption("Default")

local Colorpicker4 = Section4:CreateColorpicker("Color", function(Color)
	Window:SetBackgroundColor(Color)
end)
Colorpicker4:UpdateColor(Color3.new(1,1,1))

local Slider3 = Section4:CreateSlider("Transparency",0,1,nil,false, function(Value)
	Window:SetBackgroundTransparency(Value)
end)
Slider3:SetValue(0)

local Slider4 = Section4:CreateSlider("Tile Scale",0,1,nil,false, function(Value)
	Window:SetTileScale(Value)
end)
Slider4:SetValue(0.5)
```
# Bracket V3.1
```lua
local Library = loadstring(game:GetObjects("rbxassetid://7974127463")[1].Source)()
Library:Notification("Title","Description",5,function()end)
local Window = Library:Window({Name = "Window",Enabled = true,Color = Color3.new(1,0.5,0.25),Size = UDim2.new(0,496,0,496),Position = UDim2.new(0.5,-248,0.5,-248)}) do
	--Window:ChangeName("Window")
	--Window:ChangeSize(UDim2.new(0,496,0,496))
	--Window:ChangePosition(UDim2.new(0.5,-248,0.5,-248))
	--Window:ChangeColor(Color3.new(1,0.5,0.25))
	--Window:Toggle(true)
	--Window.Background -- ImageLabel
	local Tab = Window:Tab({Name = "Tab"}) do
		--Tab:ChangeName("Tab")

		--Side might be "Left", "Right" or nil for auto side choose
		--if callback nil then it will be replaced with print function
		Tab:Divider({Text = "Divider",Side = "Left"})

		local Label = Tab:Label({Text = "Label",Side = "Left"})
		--Label:ChangeText("Label")

		local Button = Tab:Button({Name = "Button",Side = "Left",Callback = function()end})
		--Button:ChangeName("Button")
		--Button:ChangeCallback(function()end)
		--Button:ToolTip("ToolTip")

		local Toggle = Tab:Toggle({Name = "Toggle",Side = "Left",Value = false,Callback = function(Bool)end})
		--Toggle:ChangeName("Toggle")
		--Toggle:ChangeValue(true)
		--Toggle:ChangeCallback(function(Bool)end)
		--Toggle:ToolTip("ToolTip")
		--Toggle:Keybind({Key = "NONE",Mouse = false,Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"},Callback = function(Bool,Key)end})

		local Slider = Tab:Slider({Name = "Slider",Side = "Left",Min = 0,Max = 100,Value = 50,Precise = 2,Unit = "",Callback = function(Number)end})
		--Slider:ChangeName("Slider")
		--Slider:ChangeValue(50)
		--Slider:ChangeCallback(function(Number)end)
		--Slider:ToolTip("ToolTip")

		local Textbox = Tab:Textbox({Name = "Textbox",Side = "Left",Text = "Text",Placeholder = "Placeholder",NumberOnly = false,Callback = function(String)end})
		--Textbox:ChangeName("Textbox")
		--Textbox:ChangeText("Text")
		--Textbox:ChangePlaceholder("Placeholder")
		--Textbox:ChangeCallback(function(String)end)
		--Textbox:ToolTip("ToolTip")

		local Keybind = Tab:Keybind({Name = "Keybind",Side = "Left",Key = "NONE",Mouse = false,Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"},Callback = function(Bool,Key)end})
		--Keybind:ChangeName("Keybind")
		--Keybind:ChangeCallback(function(Bool,Key)end)
		--Keybind:ToolTip("ToolTip")
		local BodyParts = {"Head"}
		local Dropdown = Tab:Dropdown({Name = "Dropdown",Side = "Left",Default = BodyParts,List = {
			{
				Name = "Head",
				Mode = "Toggle",
				Value = false,
				Callback = function(Selected)
					BodyParts = Selected
					print(BodyParts)
				end
			},
			{
				Name = "HumanoidRootPart",
				Mode = "Toggle",
				Value = false,
				Callback = function(Selected)
					BodyParts = Selected
					print(BodyParts)
				end
			}
		}})
		--Dropdown:Clear()
		--Dropdown:AddOption("Option")
		--Dropdown:RemoveOption("Option")
		--Dropdown:SelectOption("Option")
		--Dropdown:ChangeName("Dropdown")
		--Dropdown:ToolTip("ToolTip")

		local Colorpicker = Tab:Colorpicker({Name = "Colorpicker",Side = "Left",Color = Color3.new(1,0,0),Callback = function(Color,Table)end})
		--Colorpicker:ChangeName("Colorpicker")
		--Colorpicker:ChangeCallback(function(Color3)end)
		--Colorpicker:ChangeValue(Color3.new(1,0,0))
		--Colorpicker:ToolTip("ToolTip")

		local Section = Tab:Section({Name = "Section",Side = "Right"}) do
			--Same Elements as in tab but without side option
			Section:Divider()
			Section:Label()
			Section:Button()
			Section:Toggle()
			Section:Slider()
			Section:Textbox()
			Section:Keybind()
			Section:Dropdown()
			Section:Colorpicker()
		end
	end
end
```
# Bracket V3.2
```lua
local Bracket = loadstring(game:HttpGet("https://raw.githubusercontent.com/AlexR32/Bracket/main/BracketV32.lua"))()
Bracket:Notification({Title = "Text",Description = "Text",Duration = 10}) -- Duration can be nil for "x" to pop up
Bracket:Notification2({Title = "Text",Duration = 10})

-- see source code for more hidden things i forgot to add in this example
local Window = Bracket:Window({Name = "Window",Enabled = true,Color = Color3.new(1,0.5,0.25),Size = UDim2.new(0,496,0,496),Position = UDim2.new(0.5,-248,0.5,-248)}) do
    --Window:SetName("Name")
    --Window:SetSize(UDim2.new(0,496,0,496))
    --Window:SetPosition(UDim2.new(0.5,-248,0.5,-248))
    --Window:SetColor(Color3.new(1,0.5,0.25))
    --Window:Toggle(true)

    --Window:SetValue("Flag",Value)
    --Window:GetValue("Flag")

    --Window:SaveConfig("FolderName","ConfigName")
    --Window:LoadConfig("FolderName","ConfigName")
    --Window:DeleteConfig("FolderName","ConfigName")
    --Window:GetDefaultConfig("FolderName")
    --Window:LoadDefaultConfig("FolderName")

    --Window.Background -- ImageLabel

    local Watermark = Window:Watermark({
        Title = "Bracket V3.2 | Example",
        Flag = "UI/Watermark/Position",
        Enabled = true,
    })
    --Watermark:Toggle(true)
    --Watermark:Transparency(1)
    --Watermark:SetTitle("Text")
    --Watermark:SetValue({1,0,1,0}) -- Position, UDim2 but table

    local Tab = Window:Tab({Name = "Tab"}) do
        --Side might be "Left", "Right" or nil for auto side choose
        --Tab:AddConfigSection("FolderName","Side")
        --Tab:SetName("Tab")

        local Divider = Tab:Divider({Text = "Divider",Side = "Left"})
        --Divider:SetText("Text")

        local Label = Tab:Label({Text = "Label",Side = "Left"})
        --Label:SetText("Text")

        local Button = Tab:Button({Name = "Button",Side = "Left",Callback = function() end})
        --Button:SetName("Name")
        --Button:SetCallback(function() end)
        --Button:ToolTip("Text")

        local Toggle = Tab:Toggle({Name = "Toggle",Flag = "Toggle",Side = "Left",Value = false,Callback = function(Toggle_Bool) end})
        --Toggle:SetName("Name")
        --Toggle:SetValue(true) -- Boolean
        --Toggle:SetCallback(function(Toggle_Bool) end)
        --Toggle:ToolTip("Text")

        local ToggleKeybind = Toggle:Keybind({Value = "NONE",Flag = "Toggle/Keybind",DoNotClear = false,Mouse = false,Callback = function(Key_String,Pressed_Bool) end,
        Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"}})
        --ToggleKeybind:SetValue("B")
        --ToggleKeybind:SetCallback(function(Key_String,Bool) end)

        local Slider = Tab:Slider({Name = "Slider",Flag = "Slider",Side = "Left",Min = 0,Max = 100,Value = 50,Precise = 2,Unit = "",Callback = function(Value_Number) end})
        --Slider:SetName("Name")
        --Slider:SetValue(50)
        --Slider:SetCallback(function(Value_Number) end)
        --Slider:ToolTip("Text")

        local Textbox = Tab:Textbox({Name = "Textbox",Flag = "Textbox",Side = "Left",Value = "Text",Placeholder = "Placeholder",NumberOnly = false,Callback = function(Text_String) end})
        --Textbox:SetName("Name")
        --Textbox:SetValue("Text")
        --Textbox:SetPlaceholder("Text")
        --Textbox:SetCallback(function(Text_String) end)
        --Textbox:ToolTip("Text")

        local Keybind = Tab:Keybind({Name = "Keybind",Flag = "Keybind",Side = "Left",Value = "NONE",Mouse = false,DoNotClear = false,Callback = function(Key_String,Pressed_Bool,Toggle_Bool) end,
        Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"}})
        --Keybind:SetName("Name")
        --Keybind:SetValue("B")
        --Keybind:SetCallback(function(Key_String,Pressed_Bool,Toggle_Bool) end)
        --Keybind:ToolTip("Text")
        
        local BodyParts = {"Head"}
        local Dropdown = Tab:Dropdown({Name = "Dropdown",Flag = "Dropdown",Side = "Left",List = {
            {
                Name = "Head",
                Mode = "Toggle", -- Button or Toggle
                Value = false, -- Default
                Callback = function(Selected)
                    BodyParts = Selected
                    print(BodyParts)
                end
            },
            {
                Name = "HumanoidRootPart",
                Mode = "Toggle",
                Value = false,
                Callback = function(Selected)
                    BodyParts = Selected
                    print(BodyParts)
                end
            }
        }})
        --Dropdown:BulkAdd(List_Table)
        --Dropdown:RemoveOption("Name")
        --Dropdown:Clear()
        --Dropdown:SetValue(Options_Table)
        --Dropdown:SetName("Name")
        --Dropdown:ToolTip("Text")

        local Colorpicker = Tab:Colorpicker({Name = "Colorpicker",Flag = "Colorpicker",Side = "Left",Value = {1,1,1,0,false},Callback = function(HSVAR_Table,Color3) end})
        --Colorpicker:SetName("Name")
        --Colorpicker:SetCallback(function(HSVAR_Table,Color3) end)
        --Colorpicker:SetValue({1,1,1,0,false}) -- HSV A R
        --Colorpicker:ToolTip("Text")

        local Section = Tab:Section({Name = "Section",Side = "Right"}) do
            --Section:SetName("Section")

            --Same Elements as in tab but "Side" key in table does nothing
            Section:Divider()
            Section:Label()
            Section:Button()
            Section:Toggle()
            Section:Slider()
            Section:Textbox()
            Section:Keybind()
            Section:Dropdown()
            Section:Colorpicker()
        end
    end
end

```
# Bracket V3.3
```lua
local Bracket = loadstring(game:HttpGet("https://raw.githubusercontent.com/AlexR32/Bracket/main/BracketV33.lua"))()
Bracket:Notification({Title = "Text",Description = "Text",Duration = 10}) -- Duration can be nil for "x" to pop up
Bracket:Notification2({Title = "Text",Duration = 10})

-- see source code for more hidden things i forgot to add in this example
local Window = Bracket:Window({Name = "Window",Enabled = true,Color = Color3.new(1,0.5,0.25),Size = UDim2.new(0,496,0,496),Position = UDim2.new(0.5,-248,0.5,-248)}) do
    --Window.Name = "Name"
    --Window.Size = UDim2.new(0,496,0,496)
    --Window.Position = UDim2.new(0.5,-248,0.5,-248)
    --Window.Color = Color3.new(1,0.5,0.25)
    --Window.Enabled = true
    --Window.Blur = true

    --Window:SetValue("Flag",Value)
    --Window:GetValue("Flag")

    --Window:SaveConfig("FolderName","ConfigName")
    --Window:LoadConfig("FolderName","ConfigName")
    --Window:DeleteConfig("FolderName","ConfigName")

    --Window:GetAutoLoadConfig("FolderName")
    --Window:AddToAutoLoad("FolderName","ConfigName")
    --Window:RemoveFromAutoLoad("FolderName")
    --Window:AutoLoadConfig("FolderName")

    --Window.Background -- ImageLabel
    --Window.Background.ImageTransparency = 0
    --Window.Background.ImageColor3 = Color3.new(0,0,0)
    --Window.Background.Image = "rbxassetid://5553946656"

    -- Watermark draggable
    local Watermark = Window:Watermark({
        Title = "Bracket V3.2 | Example",
        Flag = "UI/Watermark/Position",
        Enabled = true,
    })
    --Watermark.Enabled = true
    --Watermark.Title = "Text"
    --Watermark.Value = {0,0,0,0} -- Position, UDim2 but table

    local Tab = Window:Tab({Name = "Tab"}) do
        --Side might be "Left", "Right" or nil for auto side choose
        --Tab:AddConfigSection("FolderName","Side")
        --Tab.Name = "Name"

        local Divider = Tab:Divider({Text = "Divider",Side = "Left"})
        --Divider.Text = "Text"

        local Label = Tab:Label({Text = "Label",Side = "Left"})
        --Label.Text = "Text"

        local Button = Tab:Button({Name = "Button",Side = "Left",Callback = function() end})
        --Button.Name = "Name"
        --Button.Callback = function() end
        --Button:ToolTip("Text")

        local Toggle = Tab:Toggle({Name = "Toggle",Flag = "Toggle",Side = "Left",Value = false,Callback = function(Toggle_Bool) end})
        --Toggle.Name = "Name"
        --Toggle.Value = true
        --Toggle.Callback = function(Toggle_Bool) end
        --Toggle:ToolTip("Text")

        local ToggleKeybind = Toggle:Keybind({Flag = "Toggle/Keybind",Value = "NONE",DoNotClear = false,Mouse = false,Callback = function(Key_String,Pressed_Bool,Toggle_Bool) end,
        Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"}})
        --ToggleKeybind.Value = "B" -- KeyCode Name
        --ToggleKeybind.Callback = function(Key_String,Pressed_Bool,Toggle_Bool) end

        local ToggleColorpicker = Toggle:Colorpicker({Flag = "Toggle/Colorpicker",Value = {1,1,1,0,false},Callback = function(HSVAR_Table,Color3) end})
        --ToggleColorpicker.Value = {1,1,1,0,false} -- H,S,V,Alpha,Rainbow (HSVAR)
        --ToggleColorpicker.Callback = function(HSVAR_Table,Color3) end

        local Slider = Tab:Slider({Name = "Slider",Flag = "Slider",Side = "Left",Min = 0,Max = 100,Value = 50,Precise = 2,Unit = "",Callback = function(Value_Number) end})
        --Slider.Name = "Name"
        --Slider.Value = 50
        --Slider.Callback = function(Value_Number) end
        --Slider:ToolTip("Text")

        local Textbox = Tab:Textbox({Name = "Textbox",Flag = "Textbox",Side = "Left",Value = "Text",Placeholder = "Placeholder",NumberOnly = false,Callback = function(Text_String,EnterPressed) end})
        --Textbox.Name = "Name"
        --Textbox.Value = "Text"
        --Textbox.Placeholder = "Text"
        --Textbox.Callback = function(Text_String,EnterPressed) end
        --Textbox:ToolTip("Text")

        local Keybind = Tab:Keybind({Name = "Keybind",Flag = "Keybind",Side = "Left",Value = "NONE",Mouse = false,DoNotClear = false,Callback = function(Key_String,Pressed_Bool,Toggle_Bool) end,
        Blacklist = {"W","A","S","D","Slash","Tab","Backspace","Escape","Space","Delete","Unknown","Backquote"}})
        --Keybind.Name = "Name"
        --Keybind.Value = "B" -- KeyCode Name
        --Keybind.Callback = function(Key_String,Pressed_Bool,Toggle_Bool) end
        --Keybind:ToolTip("Text")
        
        local Dropdown = Tab:Dropdown({Name = "Dropdown",Flag = "Dropdown",Side = "Left",List = {
            {
                Name = "Head",
                Mode = "Toggle", -- Button or Toggle
                Value = false, -- Default
                Callback = function(Selected)
                    print(Selected)
                end
            },
            {
                Name = "HumanoidRootPart",
                Mode = "Toggle",
                Value = false,
                Callback = function(Selected)
                    print(Selected)
                end
            }
        }})
        --Dropdown.Name = "Name"
        --Dropdown.Value = {"Head"} -- Array of options to enable/select
        --Dropdown:BulkAdd(List_Table)
        --Dropdown:AddOption(Option_Table)
        --Dropdown:RemoveOption("OptionName")
        --Dropdown:Clear()
        --Dropdown:ToolTip("Text")

        local Colorpicker = Tab:Colorpicker({Name = "Colorpicker",Flag = "Colorpicker",Side = "Left",Value = {1,1,1,0,false},Callback = function(HSVAR_Table,Color3) end})
        --Colorpicker.Name = "Name"
        --Colorpicker.Value = {1,1,1,0,false} -- H,S,V,Alpha,Rainbow (HSVAR)
        --Colorpicker.Callback = function(HSVAR_Table,Color3) end
        --Colorpicker:ToolTip("Text")

        local Section = Tab:Section({Name = "Section",Side = "Right"}) do
            --Section.Name = "Name"

            --Same Elements as in tab but "Side" not used
            Section:Divider()
            Section:Label()
            Section:Button()

            local Toggle = Section:Toggle()
            Toggle:Keybind() Toggle:Colorpicker()

            Section:Slider()
            Section:Textbox()
            Section:Keybind()
            Section:Dropdown()
            Section:Colorpicker()
        end
    end
    local OptionsTab = Window:Tab({Name = "Options"}) do
        local MenuSection = OptionsTab:Section({Name = "Menu",Side = "Left"}) do
            local UIToggle = MenuSection:Toggle({Name = "UI Enabled",Flag = "UI/Enabled",IgnoreFlag = true,
            Value = Window.Enabled,Callback = function(Bool) Window.Enabled = Bool end})
            UIToggle:Keybind({Value = "RightShift",Flag = "UI/Keybind",DoNotClear = true})
            UIToggle:Colorpicker({Flag = "UI/Color",Value = {1,0.25,1,0,true},
            Callback = function(HSVAR,Color) Window.Color = Color end})

            MenuSection:Toggle({Name = "Open On Load",Flag = "UI/OOL",Value = true})
            MenuSection:Toggle({Name = "Blur Gameplay",Flag = "UI/Blur",Value = false,
            Callback = function(Bool) Window.Blur = Bool end})

            MenuSection:Toggle({Name = "Watermark",Flag = "UI/Watermark/Enabled",Value = true,
            Callback = function(Bool) Window.Watermark.Enabled = Bool end}):Keybind({Flag = "UI/Watermark/Keybind"})
        end

        OptionsTab:AddConfigSection("Bracket_Example","Left")

        local BackgroundSection = OptionsTab:Section({Name = "Background",Side = "Right"}) do
            BackgroundSection:Colorpicker({Name = "Color",Flag = "Background/Color",Value = {1,1,0,0,false},
            Callback = function(HSVAR,Color) Window.Background.ImageColor3 = Color Window.Background.ImageTransparency = HSVAR[4] end})
            BackgroundSection:Textbox({HideName = true,Flag = "Background/CustomImage",Placeholder = "rbxassetid://ImageId",
            Callback = function(String,EnterPressed) if EnterPressed then Window.Background.Image = String end end})
            BackgroundSection:Dropdown({HideName = true,Flag = "Background/Image",List = {
                {Name = "Legacy",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://2151741365"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Hearts",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://6073763717"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Abstract",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://6073743871"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Hexagon",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://6073628839"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Circles",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://6071579801"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Lace With Flowers",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://6071575925"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Floral",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://5553946656"
                    Window.Flags["Background/CustomImage"] = ""
                end,Value = true},
                {Name = "Halloween",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://11113209821"
                    Window.Flags["Background/CustomImage"] = ""
                end},
                {Name = "Christmas",Mode = "Button",Callback = function()
                    Window.Background.Image = "rbxassetid://11711560928"
                    Window.Flags["Background/CustomImage"] = ""
                end}
            }})
            BackgroundSection:Slider({Name = "Tile Offset",Flag = "Background/Offset",Wide = true,Min = 74,Max = 296,Value = 74,
            Callback = function(Number) Window.Background.TileSize = UDim2.fromOffset(Number,Number) end})
        end
    end
end

Window:SetValue("Background/Offset",74)
Window:AutoLoadConfig("Bracket_Example")
Window:SetValue("UI/Enabled",Window.Flags["UI/OOL"])


```