
--==================================================
-- NEURAL AI V1.0
-- Premium Control Panel
--==================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- SETTINGS
local walkSpeed = 16
local jumpHeight = 50
local flying = false
local animationsEnabled = true
local buttonScale = 1

local startTime = os.clock()
local frames = 0
local fps = 0
local lastFPSUpdate = os.clock()

-- CLEAN OLD GUI
local old = playerGui:FindFirstChild("NeuralAI")
if old then old:Destroy() end

-- THEMES
local themes = {
    Purple = {
        background = Color3.fromRGB(13,13,23),
        button = Color3.fromRGB(32,25,55),
        accent = Color3.fromRGB(125,65,255),
        text = Color3.fromRGB(180,130,255)
    },

    Red = {
        background = Color3.fromRGB(23,12,16),
        button = Color3.fromRGB(55,25,32),
        accent = Color3.fromRGB(255,55,85),
        text = Color3.fromRGB(255,130,145)
    },

    Blue = {
        background = Color3.fromRGB(10,16,28),
        button = Color3.fromRGB(24,37,62),
        accent = Color3.fromRGB(50,130,255),
        text = Color3.fromRGB(125,180,255)
    },

    Green = {
        background = Color3.fromRGB(10,22,17),
        button = Color3.fromRGB(22,48,35),
        accent = Color3.fromRGB(45,210,125),
        text = Color3.fromRGB(120,255,175)
    }
}

local themeNames = {"Purple","Red","Blue","Green"}
local themeIndex = 1
local currentTheme = themes.Purple

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "NeuralAI"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 100
gui.Parent = playerGui

-- MAIN WINDOW
local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(350,460)
main.Position = UDim2.new(0.5,-175,0.5,-230)
main.BackgroundColor3 = currentTheme.background
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner",main)
corner.CornerRadius = UDim.new(0,15)

local stroke = Instance.new("UIStroke",main)
stroke.Color = currentTheme.accent
stroke.Thickness = 2

-- TITLE
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,-100,0,45)
title.Position = UDim2.fromOffset(15,0)
title.BackgroundTransparency = 1
title.Text = "✦ NEURAL AI"
title.TextColor3 = currentTheme.text
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = main

-- MINIMIZE
local minimize = Instance.new("TextButton")
minimize.Size = UDim2.fromOffset(35,32)
minimize.Position = UDim2.new(1,-85,0,7)
minimize.Text = "—"
minimize.TextSize = 20
minimize.Font = Enum.Font.GothamBold
minimize.TextColor3 = Color3.new(1,1,1)
minimize.BackgroundColor3 = currentTheme.button
minimize.Parent = main
Instance.new("UICorner",minimize)

-- CLOSE
local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(35,32)
close.Position = UDim2.new(1,-43,0,7)
close.Text = "X"
close.TextSize = 16
close.Font = Enum.Font.GothamBold
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(180,45,75)
close.Parent = main
Instance.new("UICorner",close)

-- FLOATING REOPEN BUTTON
local reopen = Instance.new("TextButton")
reopen.Size = UDim2.fromOffset(115,40)
reopen.Position = UDim2.new(0,15,0.5,0)
reopen.Text = "✦ NEURAL AI"
reopen.TextColor3 = Color3.new(1,1,1)
reopen.TextSize = 13
reopen.Font = Enum.Font.GothamBold
reopen.BackgroundColor3 = currentTheme.accent
reopen.Visible = false
reopen.Parent = gui
Instance.new("UICorner",reopen)

minimize.MouseButton1Click:Connect(function()
    main.Visible = false
    reopen.Visible = true
end)

reopen.MouseButton1Click:Connect(function()
    main.Visible = true
    reopen.Visible = false
end)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- DRAGGING
local dragging = false
local dragStart
local startPos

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
status.Size = UDim2.new(1,-30,0,25)
status.Position = UDim2.fromOffset(15,45)
status.BackgroundTransparency = 1
status.Text = "● AI SYSTEM ONLINE"
status.TextColor3 = Color3.fromRGB(70,255,160)
status.TextSize = 12
status.Font = Enum.Font.Gotham
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = main

-- TAB BUTTONS
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1,-30,0,38)
tabBar.Position = UDim2.fromOffset(15,75)
tabBar.BackgroundTransparency = 1
tabBar.Parent = main

local function makeTab(text,x)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0.5,-4,1,0)
    b.Position = UDim2.new(x,0,0,0)
    b.BackgroundColor3 = currentTheme.button
    b.Text = text
    b.TextColor3 = Color3.new(1,1,1)
    b.TextSize = 13
    b.Font = Enum.Font.GothamBold
    b.Parent = tabBar
    Instance.new("UICorner",b)
    return b
end

local mainTab = makeTab("MAIN",0)
local settingsTab = makeTab("SETTINGS",0.5)

-- PAGE CONTAINER
local pages = {}

local function makePage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Size = UDim2.new(1,-30,1,-160)
    page.Position = UDim2.fromOffset(15,120)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = currentTheme.accent
    page.CanvasSize = UDim2.new(0,0,0,0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page.Parent = main

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0,9)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = page

    pages[name] = page
    return page
end

local mainPage = makePage("MainPage")
local settingsPage = makePage("SettingsPage")
mainPage.Visible = true

local function showPage(name)
    for pageName,page in pairs(pages) do
        page.Visible = pageName == name
    end
end

mainTab.MouseButton1Click:Connect(function()
    showPage("MainPage")
    status.Text = "● MAIN PANEL"
end)

settingsTab.MouseButton1Click:Connect(function()
    showPage("SettingsPage")
    status.Text = "● SETTINGS"
end)

-- BUTTON CREATOR
local function createButton(parent,text,callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1,0,0,42)
    button.BackgroundColor3 = currentTheme.button
    button.Text = text
    button.TextColor3 = Color3.new(1,1,1)
    button.TextSize = 14
    button.Font = Enum.Font.GothamBold
    button.AutoButtonColor = false
    button.Parent = parent

    Instance.new("UICorner",button)

    local outline = Instance.new("UIStroke",button)
    outline.Color = currentTheme.accent
    outline.Transparency = 0.7

    button.MouseEnter:Connect(function()
        if animationsEnabled then
            TweenService:Create(button,TweenInfo.new(0.15),{
                BackgroundColor3 = currentTheme.accent
            }):Play()
        end
    end)

    button.MouseLeave:Connect(function()
        if animationsEnabled then
            TweenService:Create(button,TweenInfo.new(0.15),{
                BackgroundColor3 = currentTheme.button
            }):Play()
        end
    end)

    button.MouseButton1Click:Connect(callback)

    return button
end

-- MAIN FEATURES
local flyButton

flyButton = createButton(mainPage,"🪽 FLY: OFF",function()
    flying = not flying
    flyButton.Text = flying and "🪽 FLY: ON" or "🪽 FLY: OFF"
    status.Text = flying and "● FLIGHT SELECTED" or "● AI SYSTEM ONLINE"
end)

createButton(mainPage,"🏃 WALK SPEED +",function()
    local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")

    if hum then
        walkSpeed = math.min(walkSpeed + 5,100)
        hum.WalkSpeed = walkSpeed
        status.Text = "● WALK SPEED: "..walkSpeed
    end
end)

createButton(mainPage,"🦘 JUMP HEIGHT +",function()
    local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")

    if hum then
        jumpHeight = math.min(jumpHeight + 10,200)
        hum.UseJumpPower = true
        hum.JumpPower = jumpHeight
        status.Text = "● JUMP: "..jumpHeight
    end
end)

createButton(mainPage,"↺ RESET SETTINGS",function()
    walkSpeed = 16
    jumpHeight = 50
    flying = false
    flyButton.Text = "🪽 FLY: OFF"

    local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")

    if hum then
        hum.WalkSpeed = 16
        hum.UseJumpPower = true
        hum.JumpPower = 50
    end

    status.Text = "● SETTINGS RESET"
end)

-- PERFORMANCE MONITOR
local function createInfo(parent,text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1,0,0,34)
    label.BackgroundColor3 = currentTheme.button
    label.Text = text
    label.TextColor3 = currentTheme.text
    label.TextSize = 12
    label.Font = Enum.Font.Gotham
    label.Parent = parent
    Instance.new("UICorner",label)
    return label
end

local fpsLabel = createInfo(mainPage,"FPS: calculating...")
local uptimeLabel = createInfo(mainPage,"SESSION: 00:00:00")
local coordsLabel = createInfo(mainPage,"POSITION: loading...")
local deviceLabel = createInfo(mainPage,"DEVICE: detecting...")

-- DEVICE DETECTION
local deviceName = "PC"

if UIS.TouchEnabled then
    deviceName = "Mobile"
elseif UIS.GamepadEnabled then
    deviceName = "Console"
end

deviceLabel.Text = "DEVICE: "..deviceName

-- SETTINGS
local themeButton

themeButton = createButton(settingsPage,"🎨 THEME: PURPLE",function()
    themeIndex = themeIndex % #themeNames + 1
    local themeName = themeNames[themeIndex]
    currentTheme = themes[themeName]

    themeButton.Text = "🎨 THEME: "..string.upper(themeName)

    main.BackgroundColor3 = currentTheme.background
    stroke.Color = currentTheme.accent
    title.TextColor3 = currentTheme.text
    reopen.BackgroundColor3 = currentTheme.accent

    status.Text = "● THEME: "..string.upper(themeName)

    for _,object in ipairs(gui:GetDescendants()) do
        if object:IsA("TextButton") then
            if object ~= close then
                object.BackgroundColor3 = currentTheme.button
            end
        elseif object:IsA("UIStroke") then
            object.Color = currentTheme.accent
        elseif object:IsA("TextLabel") then
            if object ~= status then
                object.TextColor3 = currentTheme.text
            end
        end
    end

    close.BackgroundColor3 = Color3.fromRGB(180,45,75)
    reopen.BackgroundColor3 = currentTheme.accent
end)

local animationButton

animationButton = createButton(settingsPage,"✨ ANIMATIONS: ON",function()
    animationsEnabled = not animationsEnabled
    animationButton.Text = animationsEnabled
        and "✨ ANIMATIONS: ON"
        or "✨ ANIMATIONS: OFF"

    status.Text = "● ANIMATIONS UPDATED"
end)

createButton(settingsPage,"↺ RESET THEME",function()
    themeIndex = 1
    currentTheme = themes.Purple

    main.BackgroundColor3 = currentTheme.background
    stroke.Color = currentTheme.accent
    title.TextColor3 = currentTheme.text

    themeButton.Text = "🎨 THEME: PURPLE"
    status.Text = "● THEME RESET"
end)

-- LIVE MONITOR
local connection

connection = RunService.RenderStepped:Connect(function()
    if not gui.Parent then
        connection:Disconnect()
        return
    end

    frames += 1

    local now = os.clock()

    if now - lastFPSUpdate >= 1 then
        fps = frames
        frames = 0
        lastFPSUpdate = now

        fpsLabel.Text = "FPS: "..fps
    end

    local elapsed = math.floor(now - startTime)
    local hours = math.floor(elapsed / 3600)
    local minutes = math.floor((elapsed % 3600) / 60)
    local seconds = elapsed % 60

    uptimeLabel.Text = string.format(
        "SESSION: %02d:%02d:%02d",
        hours,minutes,seconds
    )

    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if root then
        local p = root.Position

        coordsLabel.Text = string.format(
            "POSITION: X %.1f | Y %.1f | Z %.1f",
            p.X,p.Y,p.Z
        )
    else
        coordsLabel.Text = "POSITION: unavailable"
    end
end)

-- FOOTER
local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1,0,0,25)
footer.Position = UDim2.new(0,0,1,-25)
footer.BackgroundTransparency = 1
footer.Text = "NEURAL AI  •  V1.0"
footer.TextColor3 = Color3.fromRGB(120,100,160)
footer.TextSize = 11
footer.Font = Enum.Font.GothamBold
footer.Parent = main

-- OPENING ANIMATION
main.Size = UDim2.fromOffset(0,0)

TweenService:Create(
    main,
    TweenInfo.new(0.5,Enum.EasingStyle.Back,Enum.EasingDirection.Out),
    {Size = UDim2.fromOffset(350,460)}
):Play()

print("NEURAL AI V1.0 loaded successfully")
