## Script Template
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
local UIHandler = loadstring(game:HttpGet("https://versusairlines.top/scripts/test.lua"))()

-- Initialize Versus with desired settings
UIHandler:Setup({
    Location = coreGui,
    SaveFile = "Nothing",
    LoadingScreen = false,
    Supported = {} -- Leave blank to be implemented in the versus loader.
})
```

Create a category named "Farm"
Returns: A folder that can be opened/closed in the UI
```lua
UIHandler:CreateCategory("Farm")
```