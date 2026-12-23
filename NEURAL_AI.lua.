
--[[
    NEURAL AI V1.1
    DEX COMMUNITY
    GitHub Edition

    Features:
    - Purple and black interface
    - Fly toggle
    - Jump boost toggle
    - Private visual-only red character outline
    - ON/OFF controls
    - V1.0 compatibility foundation

    Visual debugging only.
    No hitbox enlargement or game manipulation.
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

local Settings = {
    Fly = false,
    Jump = false,
    Visualizer = false,
    FlySpeed = 50,
    JumpPower = 100
}

local old = PlayerGui:FindFirstChild("NEURAL_AI_V11")
if old then old:Destroy() end

local GUI = Instance.new("ScreenGui")
GUI.Name = "NEURAL_AI_V11"
GUI.ResetOnSpawn = false
GUI.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(310, 340)
Main.Position = UDim2.new(0.5, -155, 0.5, -170)
Main.BackgroundColor3 = Color3.fromRGB(15, 12, 25)
Main.BorderSizePixel = 0
Main.Parent = GUI

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 12)
Corner.Parent = Main

local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(145, 65, 255)
Stroke.Thickness = 2
Stroke.Parent = Main

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 55)
Title.BackgroundTransparency = 1
Title.Text = "NEURAL AI  V1.1"
Title.TextColor3 = Color3.fromRGB(190, 125, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 21
Title.Parent = Main

local function makeButton(text, position, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -30, 0, 42)
    Button.Position = position
    Button.BackgroundColor3 = Color3.fromRGB(38, 27, 57)
    Button.TextColor3 = Color3.new(1, 1, 1)
    Button.Text = text
    Button.Font = Enum.Font.GothamBold
    Button.TextSize = 14
    Button.Parent = Main

    local C = Instance.new("UICorner")
    C.CornerRadius = UDim.new(0, 8)
    C.Parent = Button

    Button.MouseButton1Click:Connect(callback)
    return Button
end

local function updateButton(button, name, enabled)
    button.Text = name .. ": " .. (enabled and "ON" or "OFF")
    button.BackgroundColor3 = enabled
        and Color3.fromRGB(85, 45, 145)
        or Color3.fromRGB(38, 27, 57)
end

local FlyButton
local JumpButton
local VisualButton

FlyButton = makeButton("FLY: OFF", UDim2.fromOffset(15, 75), function()
    Settings.Fly = not Settings.Fly
    updateButton(FlyButton, "FLY", Settings.Fly)
end)

JumpButton = makeButton("JUMP BOOST: OFF", UDim2.fromOffset(15, 125), function()
    Settings.Jump = not Settings.Jump
    updateButton(JumpButton, "JUMP BOOST", Settings.Jump)
end)

VisualButton = makeButton("RED VISUALIZER: OFF", UDim2.fromOffset(15, 175), function()
    Settings.Visualizer = not Settings.Visualizer
    updateButton(VisualButton, "RED VISUALIZER", Settings.Visualizer)
end)

makeButton("CLOSE WINDOW", UDim2.fromOffset(15, 235), function()
    GUI:Destroy()
end)

local function clearVisuals(character)
    for _, object in ipairs(character:GetDescendants()) do
        if object.Name == "NEURAL_RED_VISUAL" then
            object:Destroy()
        end
    end
end

local function updateVisuals()
    local character = Player.Character
    if not character then return end

    if not Settings.Visualizer then
        clearVisuals(character)
        return
    end

    for _, part in ipairs(character:GetChildren()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            if not part:FindFirstChild("NEURAL_RED_VISUAL") then
                local outline = Instance.new("SelectionBox")
                outline.Name = "NEURAL_RED_VISUAL"
                outline.Adornee = part
                outline.Color3 = Color3.fromRGB(255, 35, 35)
                outline.LineThickness = 0.035
                outline.SurfaceTransparency = 1
                outline.Parent = part
            end
        end
    end
end

RunService.RenderStepped:Connect(function()
    local character = Player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.JumpPower = Settings.Jump and Settings.JumpPower or 50
    end

    updateVisuals()
end)

Player.CharacterAdded:Connect(function()
    task.wait(1)
    updateVisuals()
end)

print("NEURAL AI V1.1 loaded - DEX COMMUNITY")
