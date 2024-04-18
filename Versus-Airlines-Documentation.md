### Below is a basic script template that demonstrates how to initialize the Versus library:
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

-- Initialize Versus with desired settings
UIHandler:Setup({
    Location = coreGui, -- It's recommended just to keep this as coreGui But it's up to you
    SaveFile = "Nothing", -- This will be changed when put into the loader, But it's the name of the file which the saves for that game get saved in.
    LoadingScreen = false, -- If you want to disable the LoadingScreen for whatever reason...
    Supported = {} -- Leave blank to be implemented in the versus loader.
})
```

### Category's are folders within the UI, they can open & close all the files within the category.
```lua
local CategoryName = UIHandler:CreateCategory("Category Name Here")
```


### Sections are like files within folders but they hold Buttons, Toggles, Dropdowns, Sliders instead of code.
```lua
local SectionName = CategoryName:CreateSection("Category Name Here")
```


# Buttons, Toggles, Dropdowns, Sliders
### Buttons are just buttons, You click them and then they callback your code.
```lua
SectionName:CreateButton({
    Name = "This is a button",
    Callback = function()
        print("Hello World")
    end,
})
```

### Toggles Only need a Name and callback, everything else is completely up to you.
```lua
_G.Toggle = SectionName:CreateToggle({
    Name = "This is a button",
    Description = "", -- Currently there isn't any descriptions so this is useless.
    DefaultValue = false, -- Even tho it says DefaultValue, this will change when it's toggled on / off
    Callback = function()
        print("Hello World")
    end,
})
```
Example for using _G.Toggle:
```lua
task.spawn(function()
    while task.wait(5) do
        if _G.Toggle.DefaultValue == true then
            print("Toggle is toggling and raring to go!")
        end
    end
end)
```