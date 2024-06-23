## Introduction
The Versus library is designed to simplify the creation of user interfaces (UI) in Lua-based games on the Roblox platform. It provides a set of functions for easily creating and managing UI elements such as buttons, toggles, sliders, and dropdowns.
```lua
local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local coreGui = game:GetService("CoreGui")
local rs = game:GetService("ReplicatedStorage")
local ws = game:GetService("Workspace")
local vr = game:GetService("VirtualUser")

-- Prevent player from idling out
player.Idled:Connect(function()
    vr:Button2Down(Vector2.new(0, 0), Workspace.CurrentCamera.CFrame)
    wait(1)
    vr:Button2Up(Vector2.new(0, 0), Workspace.CurrentCamera.CFrame)
end)

-- Load the Versus library
local UIHandler = loadstring(game:HttpGet("https://versusairlines.top/scripts/Library.lua"))()

-- Setup
UIHandler:Setup({
    Location = coreGui, -- It's recommended just to keep this as coreGui But it's up to you
    SaveFile = "Nothing", -- This will be changed when put into the loader, But it's the name of the file which the saves for that game get saved in.
    LoadingScreen = false, -- If you want to disable the LoadingScreen for whatever reason...
    Supported = {} -- Leave blank to be implemented in the versus loader.
})
```

## Category's are folders within the UI, they can open & close all the files within the category.
```lua
local CategoryName = UIHandler:CreateCategory("Category Name Here")
```


## Sections are like files within folders but they hold Buttons, Toggles, Sliders, Dropdowns instead of code.
```lua
-- For custom icons, use these keywords in your title: "Egg", "Farm", "Collect", "Rebirth"

local SectionName = CategoryName:CreateSection("Section Name Here")
```


# Button, Labels, Inputs, Toggle, Dropdown. Multi-Dropdown, Slider.
## Button
```lua
SectionName:CreateButton({
    Name = "This is a button", -- Give this a name and it'll show up as that name.
    Callback = function()
        print("Hello World")
    end,
})

-- Optionals:
Description = "",
```

## Label
```lua
_G.Label = SectionName:CreateLabel({
    Name = "I'm a label."
})

-- Optionals:
Description = "",
```

## Input
```lua
_G.Input = SectionName:CreateInput({
    Name = "I do input stuff", -- Give this a name and it'll show up as that name.
    Callback = function(output)
        print(output)
    end,
})

-- Optionals:
Description = "",
Discriminator = "", -- doesn't matter what you put as this, as the library will encode the name of the toggle and use that as the Discriminator.
DefaultValue = "", -- What is the default input that is shown.
```

## Toggle
```lua
_G.Toggle = SectionName:CreateToggle({
    Name = "This is a toggle",
    Callback = function(val)
        print("Hello :D", val)
    end,
})

-- Optionals:
Description = "",
Discriminator = "", -- doesn't matter what you put as this, as the library will encode the name of the toggle and use that as the Discriminator.
DefaultValue = false, -- Even tho it says DefaultValue, this will change when it's toggled on / off
Continuous = true, -- Why would you put a while loop in the toggle when you can just use this :D

-- Example for using _G.Toggle:
task.spawn(function() -- makes a new task function
    while task.wait(5) do -- task.waits 5 seconds every time before checking if _G.Toggle.DefaultValue = true then prints a print message
        if _G.Toggle.DefaultValue then
            print("Toggle is toggling and raring to go!")
        end
    end
end)
```

## Slider
```lua
_G.Slider = SectionName:CreateSlider({
    Name = "This is a Slider",
    MinValue = 0, -- The smallest value a slider can go down to
    MaxValue = 100, -- the max value a slider can go up to
    Callback = function(val)
        -- could print out val which would be the number the slider is at.
    end,
})

-- Optionals:
Discriminator = "", -- doesn't matter what you put as this, as the library will encode the name of the slider and use that as the Discriminator.
DefaultValue = 50, -- Even tho it says DefaultValue, this will change when it's toggled on / off

-- Example for using _G.Slider:
task.spawn(function()
    while task.wait(5) do
        print(_G.Slider.DefaultValue) -- could print out 50 or 69 or 32, etc
    end
end)
```

## Dropdown
```lua
_G.Dropdown = SectionName:CreateDropdown({
    Name = "This is a Dropdown",
    Options = {"Option 1", "Option 2", "Option 3"},
    Callback = function(option)
        print(option[1]) -- will print whatever is selected.
    end,
})

-- Optionals:
Description = "",
Discriminator = "", -- doesn't matter what you put as this, as the library will encode the name of the toggle and use that as the Discriminator.
MultiDropdown = false, -- if false then the user can only select 1 option rather than infinite
Selected = {"Option 1"}, -- What options are pre-selected
```

## SetNewValue & ChangeOptions is a function you can use to change the value of something
```lua
_G.Toggle:SetNewValue(true) -- sets the toggle's value to true
_G.Slider:SetNewValue(69) -- sets the slider to 69
_G.Dropdown:SetNewValue({"Option 2"}) -- Changes what is selected
_G.Input:SetNewValue("Hello") -- Changes the input text to "Hello"

_G.Dropdown:ChangeOptions({"Option 4", "Option 5", "Option 6"}) -- Changes all the dropdown's options to this
```

## Color Picker For Toggles Only
```lua
_G.Toggle:CreateColorPicker({
   Color = Color3.fromRGB(167, 255, 99), -- Default Color
   Callback = function(clr)
       print(clr)
   end,   
})
```

## Extra label functions
```lua
_G.Label:ChangeText("Hello You ;)") -- Changes the label's title

_G.Label:ChangeDescription("Wooow") -- Changes the label's description
```

## Want a function to detect when the kill-switch has been executed?
## (The kill switch executes when the user destroy's the UI.)
## ps: the kill switch calls all the toggles with the value of false.
```lua
local function amIKilled(killed)
        -- killed will return true when it's killed.
	if killed then
                -- Put your code here :P
		print("I've been Killed AAAAAAHHHHHHHHHHHHHHHH")
	end
end

UIHandler:IsKilled(amIKilled)
```

## If you want to auto load your last save, put this at the bottom of your script.
## if you don't, then a message at the bottom left of the screen will popup to remind you, that saving is not enabled.
```lua
UIHandler:LoadConfiguration()
```

## If you want to create a keybind then use this (users can also change the key in the keybinds page + it saves.):
```lua
-- This function also returns the correct key if it's already created.

local key = UIHandler:CreateKeybind("Keybind Name", "F") -- make sure the key is always a capital letter.

print(key) -- this would print Enum.KeyCode.F
```

## When i'm doing a Script I like to do this for toggles:
```lua
-- Define handleError function
local function handleError(success, errorMessage)
    if not success then
        warn("Error occurred:", errorMessage)
    end
    return success
end

-- Function to handle repetitive tasks
local function handleRepetitiveTask(toggle, wait, action)
    task.spawn(function()
        while task.wait(wait) do
            if toggle.DefaultValue then
                local success, errorInfo = pcall(action)
                handleError(success, errorInfo)
            end
        end
    end)
end

-- Task for auto-tasking
handleRepetitiveTask(_G.Toggle, 10, function()
    print("Hello :D")
end)
```