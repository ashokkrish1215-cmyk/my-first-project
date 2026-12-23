-- NEURAL AI GUI
-- Single-file Roblox Lua script

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

local flying = false
local flySpeed = 50
local jumpHeight = 50
local walkSpeed = 16

local gui = Instance.new("ScreenGui")
gui.Name = "NeuralAI"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- MAIN WINDOW
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 340, 0, 390)
main.Position = UDim2.new(0.5, -170, 0.5, -195)
main.BackgroundColor3 = Color3.fromRGB(13, 13, 23)
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 15)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(125, 65, 255)
stroke.Thickness = 2
stroke.Parent = main

-- TITLE
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 0, 50)
title.Position = UDim2.new(0, 15, 0, 0)
title.BackgroundTransparency = 1
title.Text = "✦ NEURAL AI"
title.TextColor3 = Color3.fromRGB(180, 130, 255)
title.TextSize = 23
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = main

-- CLOSE BUTTON
local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 35, 0, 35)
close.Position = UDim2.new(1, -45, 0, 8)
close.BackgroundColor3 = Color3.fromRGB(180, 45, 75)
close.Text = "X"
close.TextColor3 = Color3.new(1, 1, 1)
close.Font = Enum.Font.GothamBold
close.TextSize = 18
close.Parent = main

Instance.new("UICorner", close)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- DRAGGING
local dragging = false
local dragStart, startPos

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- STATUS
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -30, 0, 30)
status.Position = UDim2.new(0, 15, 0, 55)
status.BackgroundTransparency = 1
status.Text = "● AI SYSTEM ONLINE"
status.TextColor3 = Color3.fromRGB(70, 255, 160)
status.TextSize = 13
status.Font = Enum.Font.Gotham
status.Parent = main

-- BUTTON CREATOR
local function createButton(text, y, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -30, 0, 42)
    button.Position = UDim2.new(0, 15, 0, y)
    button.BackgroundColor3 = Color3.fromRGB(32, 25, 55)
    button.Text = text
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 15
    button.Font = Enum.Font.GothamBold
    button.Parent = main

    Instance.new("UICorner", button)

    button.MouseButton1Click:Connect(callback)

    return button
end

-- FLY
local flyButton

flyButton = createButton("🪽 FLY: OFF", 100, function()
    flying = not flying

    flyButton.Text = flying and "🪽 FLY: ON" or "🪽 FLY: OFF"

    if flying then
        status.Text = "● FLIGHT ENABLED"
    else
        status.Text = "● AI SYSTEM ONLINE"
    end
end)

-- WALK SPEED
createButton("🏃 WALK SPEED +", 155, function()
    local humanoid = player.Character
        and player.Character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        walkSpeed = math.min(walkSpeed + 5, 100)
        humanoid.WalkSpeed = walkSpeed
        status.Text = "● WALK SPEED: " .. walkSpeed
    end
end)

-- JUMP HEIGHT
createButton("🦘 JUMP HEIGHT +", 210, function()
    local humanoid = player.Character
        and player.Character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        jumpHeight = math.min(jumpHeight + 10, 200)
        humanoid.UseJumpPower = true
        humanoid.JumpPower = jumpHeight
        status.Text = "● JUMP: " .. jumpHeight
    end
end)

-- RESET
createButton("↺ RESET SETTINGS", 265, function()
    local humanoid = player.Character
        and player.Character:FindFirstChildOfClass("Humanoid")

    walkSpeed = 16
    jumpHeight = 50
    flying = false
    flyButton.Text = "🪽 FLY: OFF"

    if humanoid then
        humanoid.WalkSpeed = 16
        humanoid.JumpPower = 50
    end

    status.Text = "● SETTINGS RESET"
end)

-- FOOTER
local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, 0, 0, 30)
footer.Position = UDim2.new(0, 0, 1, -30)
footer.BackgroundTransparency = 1
footer.Text = "NEURAL AI  •  V1.0"
footer.TextColor3 = Color3.fromRGB(120, 100, 160)
footer.TextSize = 11
footer.Font = Enum.Font.GothamBold
footer.Parent = main

-- ANIMATION
main.Size = UDim2.new(0, 0, 0, 0)

TweenService:Create(
    main,
    TweenInfo.new(0.5, Enum.EasingStyle.Back),
    {Size = UDim2.new(0, 340, 0, 390)}
):Play()
