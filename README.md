
--[[
    NEURAL AI V1.0
    COMPLETE EDITION
    Purple / Black Interface
    UI and local utilities only
]]

-- SERVICES
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- CLEAN OLD GUI
local Old = PlayerGui:FindFirstChild("NEURAL_AI_V1")
if Old then Old:Destroy() end

-- SETTINGS
local Version = "1.0"
local Started = os.clock()
local CurrentTheme = "Purple"
local SoundEnabled = true
local CurrentTab = "Home"
local Profiles = {}
local Notifications = {}
local StopwatchRunning = false
local StopwatchStart = 0
local StopwatchElapsed = 0

local Themes = {
    Purple = {
        Main = Color3.fromRGB(13,13,23),
        Panel = Color3.fromRGB(23,18,39),
        Accent = Color3.fromRGB(135,75,255),
        Text = Color3.fromRGB(240,235,255),
        Muted = Color3.fromRGB(160,150,180)
    },

    Red = {
        Main = Color3.fromRGB(22,12,17),
        Panel = Color3.fromRGB(42,17,26),
        Accent = Color3.fromRGB(255,65,95),
        Text = Color3.fromRGB(255,240,245),
        Muted = Color3.fromRGB(190,145,155)
    },

    Blue = {
        Main = Color3.fromRGB(10,16,27),
        Panel = Color3.fromRGB(17,29,48),
        Accent = Color3.fromRGB(55,145,255),
        Text = Color3.fromRGB(235,245,255),
        Muted = Color3.fromRGB(145,170,195)
    },

    Green = {
        Main = Color3.fromRGB(10,22,17),
        Panel = Color3.fromRGB(17,40,29),
        Accent = Color3.fromRGB(50,220,130),
        Text = Color3.fromRGB(235,255,240),
        Muted = Color3.fromRGB(145,190,160)
    }
}

local Theme = Themes[CurrentTheme]

-- GUI
local GUI = Instance.new("ScreenGui")
GUI.Name = "NEURAL_AI_V1"
GUI.ResetOnSpawn = false
GUI.IgnoreGuiInset = true
GUI.Parent = PlayerGui

-- HELPERS
local function Create(class, properties, parent)
    local object = Instance.new(class)
    for key, value in pairs(properties) do
        object[key] = value
    end
    object.Parent = parent
    return object
end

local function Round(object, radius)
    Create("UICorner", {
        CornerRadius = UDim.new(0, radius or 10)
    }, object)
end

local function Stroke(object, color, thickness)
    Create("UIStroke", {
        Color = color or Theme.Accent,
        Thickness = thickness or 1.5
    }, object)
end

local function Label(parent, text, size, position, textSize)
    return Create("TextLabel", {
        BackgroundTransparency = 1,
        Text = text,
        Size = size,
        Position = position,
        Font = Enum.Font.Gotham,
        TextSize = textSize or 13,
        TextColor3 = Theme.Text,
        TextXAlignment = Enum.TextXAlignment.Left
    }, parent)
end

local function Button(parent, text, callback)
    local button = Create("TextButton", {
        Size = UDim2.new(1, 0, 0, 38),
        BackgroundColor3 = Theme.Panel,
        Text = text,
        TextColor3 = Theme.Text,
        Font = Enum.Font.GothamBold,
        TextSize = 12,
        AutoButtonColor = false
    }, parent)

    Round(button, 8)
    Stroke(button, Theme.Accent, 1)

    button.MouseEnter:Connect(function()
        TweenService:Create(button, TweenInfo.new(.15), {
            BackgroundColor3 = Theme.Accent
        }):Play()
    end)

    button.MouseLeave:Connect(function()
        TweenService:Create(button, TweenInfo.new(.15), {
            BackgroundColor3 = Theme.Panel
        }):Play()
    end)

    button.MouseButton1Click:Connect(function()
        if SoundEnabled then
            -- Sound setting placeholder
        end
        if callback then callback() end
    end)

    return button
end

local function Notify(message)
    local toast = Create("TextLabel", {
        Size = UDim2.new(0, 240, 0, 45),
        Position = UDim2.new(1, 260, 0, 70),
        BackgroundColor3 = Theme.Panel,
        Text = "  ✦  " .. message,
        TextColor3 = Theme.Text,
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left
    }, GUI)

    Round(toast, 9)
    Stroke(toast, Theme.Accent, 1.5)

    TweenService:Create(toast, TweenInfo.new(.3), {
        Position = UDim2.new(1, -255, 0, 70)
    }):Play()

    task.delay(2.5, function()
        if toast.Parent then
            TweenService:Create(toast, TweenInfo.new(.3), {
                Position = UDim2.new(1, 260, 0, 70)
            }):Play()
            task.wait(.35)
            toast:Destroy()
        end
    end)
end

-- STARTUP
local Startup = Create("Frame", {
    Size = UDim2.fromScale(1,1),
    BackgroundColor3 = Theme.Main,
    BorderSizePixel = 0
}, GUI)

local StartupText = Create("TextLabel", {
    Size = UDim2.new(1,0,0,70),
    Position = UDim2.new(0,0,.38,0),
    BackgroundTransparency = 1,
    Text = "✦ NEURAL AI",
    TextColor3 = Theme.Accent,
    Font = Enum.Font.GothamBlack,
    TextSize = 34
}, Startup)

local Loading = Create("TextLabel", {
    Size = UDim2.new(1,0,0,30),
    Position = UDim2.new(0,0,.52,0),
    BackgroundTransparency = 1,
    Text = "INITIALIZING SYSTEM...",
    TextColor3 = Theme.Muted,
    Font = Enum.Font.Gotham,
    TextSize = 11
}, Startup)

task.wait(1.2)

TweenService:Create(Startup, TweenInfo.new(.5), {
    BackgroundTransparency = 1
}):Play()

task.wait(.5)
Startup:Destroy()

-- MAIN WINDOW
local Main = Create("Frame", {
    Size = UDim2.fromOffset(360, 460),
    Position = UDim2.new(.5,-180,.5,-230),
    BackgroundColor3 = Theme.Main,
    BorderSizePixel = 0,
    ClipsDescendants = true
}, GUI)

Round(Main, 15)
Stroke(Main, Theme.Accent, 2)

-- HEADER
local Header = Create("Frame", {
    Size = UDim2.new(1,0,0,55),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0
}, Main)

local Title = Label(Header, "✦ NEURAL AI", UDim2.new(0,210,1,0),
    UDim2.fromOffset(15,0), 20)
Title.Font = Enum.Font.GothamBlack
Title.TextColor3 = Theme.Accent

local Close = Create("TextButton", {
    Size = UDim2.fromOffset(32,32),
    Position = UDim2.new(1,-42,0,11),
    BackgroundColor3 = Color3.fromRGB(190,45,65),
    Text = "X",
    TextColor3 = Color3.new(1,1,1),
    Font = Enum.Font.GothamBold,
    TextSize = 15
}, Header)
Round(Close, 8)

local Minimize = Create("TextButton", {
    Size = UDim2.fromOffset(32,32),
    Position = UDim2.new(1,-80,0,11),
    BackgroundColor3 = Theme.Main,
    Text = "_",
    TextColor3 = Theme.Text,
    Font = Enum.Font.GothamBold,
    TextSize = 18
}, Header)
Round(Minimize, 8)

-- DRAGGING
local dragging = false
local dragStart, startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- MINIMIZE / REOPEN
local Reopen = Create("TextButton", {
    Size = UDim2.fromOffset(120,38),
    Position = UDim2.new(0,15,.5,0),
    BackgroundColor3 = Theme.Panel,
    Text = "✦ NEURAL AI",
    TextColor3 = Theme.Text,
    Font = Enum.Font.GothamBold,
    TextSize = 12,
    Visible = false
}, GUI)
Round(Reopen, 9)
Stroke(Reopen, Theme.Accent, 2)

Minimize.MouseButton1Click:Connect(function()
    Main.Visible = false
    Reopen.Visible = true
end)

Reopen.MouseButton1Click:Connect(function()
    Main.Visible = true
    Reopen.Visible = false
end)

Close.MouseButton1Click:Connect(function()
    GUI:Destroy()
end)

-- STATUS
local Status = Label(Main, "● AI SYSTEM ONLINE",
    UDim2.new(1,-30,0,22), UDim2.fromOffset(15,60), 11)
Status.TextColor3 = Color3.fromRGB(80,230,130)

-- NAVIGATION
local Nav = Create("Frame", {
    Size = UDim2.new(1,-20,0,36),
    Position = UDim2.fromOffset(10,88),
    BackgroundTransparency = 1
}, Main)

local NavLayout = Create("UIListLayout", {
    FillDirection = Enum.FillDirection.Horizontal,
    Padding = UDim.new(0,5),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Nav)

local Content = Create("ScrollingFrame", {
    Size = UDim2.new(1,-20,1,-175),
    Position = UDim2.fromOffset(10,130),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    CanvasSize = UDim2.new(0,0,0,0),
    AutomaticCanvasSize = Enum.AutomaticSize.Y
}, Main)

local Layout = Create("UIListLayout", {
    Padding = UDim.new(0,8),
    SortOrder = Enum.SortOrder.LayoutOrder
}, Content)

local Padding = Create("UIPadding", {
    PaddingBottom = UDim.new(0,10)
}, Content)

local function ClearContent()
    for _, item in ipairs(Content:GetChildren()) do
        if item:IsA("GuiObject") then
            item:Destroy()
        end
    end
end

local function Section(text)
    local label = Label(Content, text, UDim2.new(1,0,0,25),
        UDim2.new(), 13)
    label.Font = Enum.Font.GothamBold
    label.TextColor3 = Theme.Accent
    return label
end

local function Info(text)
    local label = Label(Content, text, UDim2.new(1,0,0,32),
        UDim2.new(), 12)
    label.TextColor3 = Theme.Muted
    return label
end

local function Action(text, callback)
    return Button(Content, text, callback)
end

-- CONSOLE STATE
local ConsoleOutput = {}

local function ConsoleMessage(message)
    table.insert(ConsoleOutput, tostring(message))
    if #ConsoleOutput > 30 then
        table.remove(ConsoleOutput, 1)
    end
end

-- TAB CONTENT
local function ShowTab(tab)
    CurrentTab = tab
    ClearContent()

    if tab == "Home" then
        Section("ORIGINAL CONTROLS")
        Info("Gameplay controls are display-only in this edition.")

        Action("🪽 FLY: OFF", function()
            Notify("Fly control is display-only")
        end)

        Action("🏃 WALK SPEED +", function()
            Notify("Speed control is display-only")
        end)

        Action("🦘 JUMP HEIGHT +", function()
            Notify("Jump control is display-only")
        end)

        Action("↺ RESET SETTINGS", function()
            Notify("Display settings reset")
        end)

        Section("LIVE INFORMATION")

        local fpsLabel = Info("FPS: Calculating...")
        local uptimeLabel = Info("SESSION: 0s")
        local coordinateLabel = Info("POSITION: Waiting...")
        local healthLabel = Info("HEALTH: Waiting...")
        local deviceLabel = Info("DEVICE: Detecting...")

        local function UpdateInfo()
            local character = Player.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")

            if root then
                local p = root.Position
                coordinateLabel.Text = string.format(
                    "POSITION: %.1f, %.1f, %.1f", p.X, p.Y, p.Z
                )
            else
                coordinateLabel.Text = "POSITION: Waiting..."
            end

            if humanoid then
                healthLabel.Text = "HEALTH: " ..
                    math.floor(humanoid.Health) .. " / " ..
                    math.floor(humanoid.MaxHealth)
            else
                healthLabel.Text = "HEALTH: Waiting..."
            end

            uptimeLabel.Text = "SESSION: " ..
                math.floor(os.clock() - Started) .. "s"

            deviceLabel.Text = UIS.TouchEnabled
                and "DEVICE: TOUCH"
                or "DEVICE: KEYBOARD / MOUSE"
        end

        task.spawn(function()
            while GUI.Parent and CurrentTab == "Home" do
                UpdateInfo()
                task.wait(1)
            end
        end)

        local frames = 0
        local lastFPS = os.clock()

        RunService.RenderStepped:Connect(function()
            if not GUI.Parent then return end
            frames += 1
            if os.clock() - lastFPS >= 1 then
                local fps = frames
                frames = 0
                lastFPS = os.clock()
                if CurrentTab == "Home" and fpsLabel.Parent then
                    fpsLabel.Text = "FPS: " .. fps
                end
            end
        end)

    elseif tab == "Settings" then
        Section("THEME SELECTOR")

        for name, _ in pairs(Themes) do
            Action("THEME: " .. name, function()
                CurrentTheme = name
                Theme = Themes[name]
                Notify("Theme selected: " .. name)
                ShowTab("Settings")
            end)
        end

        Section("SOUND SETTINGS")
        Action("SOUND: " .. (SoundEnabled and "ON" or "OFF"), function()
            SoundEnabled = not SoundEnabled
            Notify("Sound " .. (SoundEnabled and "enabled" or "disabled"))
            ShowTab("Settings")
        end)

        Section("KEYBINDS")
        Info("RightShift: Hide / show the main window")
        Info("F4: Show the utility console")

        Section("PROFILES")
        Action("SAVE CURRENT PROFILE", function()
            Profiles.Default = {
                Theme = CurrentTheme,
                Sound = SoundEnabled
            }
            Notify("Default profile saved for this session")
        end)

        Action("LOAD DEFAULT PROFILE", function()
            if Profiles.Default then
                CurrentTheme = Profiles.Default.Theme
                Theme = Themes[CurrentTheme]
                SoundEnabled = Profiles.Default.Sound
                Notify("Profile loaded")
                ShowTab("Settings")
            else
                Notify("No saved profile found")
            end
        end)

    elseif tab == "Console" then
        Section("COMMAND CONSOLE")
        Info("Available: help, status, clear, theme purple/red/blue/green")

        local output = Label(Content, table.concat(ConsoleOutput, "\n"),
            UDim2.new(1,0,0,120), UDim2.new(), 11)
        output.TextWrapped = true
        output.TextYAlignment = Enum.TextYAlignment.Top
        output.BackgroundColor3 = Theme.Panel
        output.BackgroundTransparency = 0
        Round(output, 8)

        local input = Create("TextBox", {
            Size = UDim2.new(1,0,0,38),
            BackgroundColor3 = Theme.Panel,
            Text = "",
            PlaceholderText = "Enter command...",
            TextColor3 = Theme.Text,
            PlaceholderColor3 = Theme.Muted,
            Font = Enum.Font.Code,
            TextSize = 12,
            ClearTextOnFocus = false
        }, Content)
        Round(input, 8)
        Stroke(input, Theme.Accent, 1)

        Action("RUN COMMAND", function()
            local command = string.lower(input.Text)
            if command == "help" then
                ConsoleMessage("help | status | clear | theme purple/red/blue/green")
            elseif command == "status" then
                ConsoleMessage("NEURAL AI V1.0 ONLINE")
            elseif command == "clear" then
                ConsoleOutput = {}
            elseif command:match("^theme ") then
                local name = command:match("^theme (%a+)")
                if Themes[name:sub(1,1):upper() .. name:sub(2)] then
                    CurrentTheme = name:sub(1,1):upper() .. name:sub(2)
                    Theme = Themes[CurrentTheme]
                    ConsoleMessage("Theme changed to " .. CurrentTheme)
                else
                    ConsoleMessage("Unknown theme")
                end
            else
                ConsoleMessage("Unknown command. Type help.")
            end
            input.Text = ""
            ShowTab("Console")
        end)

    elseif tab == "Utilities" then
        Section("UTILITY HUB")

        local stopwatchLabel = Info("STOPWATCH: 00:00")
        Action("START / PAUSE STOPWATCH", function()
            if StopwatchRunning then
                StopwatchElapsed += os.clock() - StopwatchStart
                StopwatchRunning = false
            else
                StopwatchStart = os.clock()
                StopwatchRunning = true
            end
            Notify(StopwatchRunning and "Stopwatch started" or "Stopwatch paused")
        end)

        Action("RESET STOPWATCH", function()
            StopwatchRunning = false
            StopwatchElapsed = 0
            Notify("Stopwatch reset")
        end)

        task.spawn(function()
            while GUI.Parent and CurrentTab == "Utilities" do
                local elapsed = StopwatchElapsed
                if StopwatchRunning then
                    elapsed += os.clock() - StopwatchStart
                end
                stopwatchLabel.Text = string.format(
                    "STOPWATCH: %02d:%02d",
                    math.floor(elapsed / 60),
                    math.floor(elapsed % 60)
                )
                task.wait(.2)
            end
        end)

        Section("CALCULATOR")
        local calculatorInput = Create("TextBox", {
            Size = UDim2.new(1,0,0,38),
            BackgroundColor3 = Theme.Panel,
            Text = "",
            PlaceholderText = "Example: 12 + 5",
            TextColor3 = Theme.Text,
            Font = Enum.Font.Code,
            TextSize = 13
        }, Content)
        Round(calculatorInput, 8)

        Action("CALCULATE", function()
            local a, operator, b = calculatorInput.Text:match(
                "^%s*(-?%d+%.?%d*)%s*([%+%-%*/])%s*(-?%d+%.?%d*)%s*$"
            )

            if not a then
                Notify("Enter a simple calculation")
                return
            end

            a = tonumber(a)
            b = tonumber(b)
            local result

            if operator == "+" then result = a + b
            elseif operator == "-" then result = a - b
            elseif operator == "*" then result = a * b
            elseif operator == "/" and b ~= 0 then result = a / b
            else
                Notify("Invalid calculation")
                return
            end

            Notify("Result: " .. tostring(result))
        end)

    elseif tab == "Updates" then
        Section("UPDATE CENTER")
        Info("NEURAL AI V1.0")
        Info("Current edition: Complete")
        Info("Purple / Black interface")
        Info("All planned interface modules included")
        Info("This panel does not automatically download updates.")

        Action("SHOW VERSION", function()
            Notify("NEURAL AI VERSION " .. Version)
        end)

        Section("FEATURES")
        Info("Original control panel")
        Info("Live information and themes")
        Info("Command console and profiles")
        Info("Utilities and notifications")
        Info("Keybinds and session tools")
    end
end

-- NAV BUTTONS
local tabs = {"Home", "Settings", "Console", "Utilities", "Updates"}

for _, tab in ipairs(tabs) do
    local navButton = Create("TextButton", {
        Size = UDim2.new(0,65,1,0),
        BackgroundColor3 = Theme.Panel,
        Text = tab,
        TextColor3 = Theme.Text,
        Font = Enum.Font.GothamBold,
        TextSize = 9
    }, Nav)

    Round(navButton, 7)

    navButton.MouseButton1Click:Connect(function()
        ShowTab(tab)
    end)
end

-- FOOTER
local Footer = Label(Main, "NEURAL AI  •  V1.0",
    UDim2.new(1,-20,0,18), UDim2.new(0,10,1,-23), 10)
Footer.TextColor3 = Theme.Muted
Footer.TextXAlignment = Enum.TextXAlignment.Center

-- KEYBINDS
UIS.InputBegan:Connect(function(input, processed)
    if processed or not GUI.Parent then return end

    if input.KeyCode == Enum.KeyCode.RightShift then
        if Main.Visible then
            Main.Visible = false
            Reopen.Visible = true
        else
            Main.Visible = true
            Reopen.Visible = false
        end
    elseif input.KeyCode == Enum.KeyCode.F4 then
        if Main.Visible then
            ShowTab("Console")
        end
    end
end)

-- INITIAL DISPLAY
ShowTab("Home")

Main.Size = UDim2.fromOffset(0,0)

TweenService:Create(Main, TweenInfo.new(
    .5,
    Enum.EasingStyle.Back,
    Enum.EasingDirection.Out
), {
    Size = UDim2.fromOffset(360,460)
}):Play()

Notify("NEURAL AI V1.0 initialized")

print("NEURAL AI V1.0 loaded successfully")
