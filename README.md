-- DTexe Hub - Executor

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Małe GUI z przyciskiem (pierwszy ekran)
local sg = Instance.new("ScreenGui")
sg.Name = "RedDTexe"
sg.Parent = LocalPlayer:WaitForChild("PlayerGui")
sg.ResetOnSpawn = false
sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local frame = Instance.new("Frame")
frame.Name = "HubFrame"
frame.Parent = sg
frame.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
frame.BorderColor3 = Color3.fromRGB(255, 0, 0)
frame.BorderSizePixel = 2
frame.Position = UDim2.new(0.4, 0, 0.4, 0)
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Active = true
frame.Draggable = true

local title = Instance.new("TextLabel")
title.Parent = frame
title.BackgroundColor3 = Color3.fromRGB(50, 0, 0)
title.BorderColor3 = Color3.fromRGB(255, 0, 0)
title.BorderSizePixel = 2
title.Size = UDim2.new(1, 0, 0, 30)
title.Font = Enum.Font.SourceSansBold
title.Text = "DTexe Hub"
title.TextColor3 = Color3.fromRGB(255, 80, 80)
title.TextSize = 22

local btn = Instance.new("TextButton")
btn.Parent = frame
btn.Name = "DTexe"
btn.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
btn.BorderColor3 = Color3.fromRGB(255, 0, 0)
btn.BorderSizePixel = 3
btn.Position = UDim2.new(0.1, 0, 0.4, 0)
btn.Size = UDim2.new(0.8, 0, 0.4, 0)
btn.Font = Enum.Font.SourceSansBold
btn.Text = "DTexe"
btn.TextColor3 = Color3.fromRGB(255, 150, 150)
btn.TextSize = 24
btn.TextWrapped = true

-- Po kliknięciu otwiera się główny Executor
btn.MouseButton1Click:Connect(function()
    local main = Instance.new("ScreenGui")
    main.Name = "main"
    main.Parent = game:GetService("CoreGui")

    local frame2 = Instance.new("Frame")
    frame2.Name = "frame"
    frame2.Parent = main
    frame2.BackgroundColor3 = Color3.fromRGB(25, 0, 0)
    frame2.BorderColor3 = Color3.fromRGB(255, 0, 0)
    frame2.BorderSizePixel = 3
    frame2.Position = UDim2.new(0.3, 0, 0.3, 0)
    frame2.Size = UDim2.new(0, 438, 0, 238)
    frame2.Active = true
    frame2.Draggable = true

    local tilter = Instance.new("TextLabel")
    tilter.Name = "tilter"
    tilter.Parent = frame2
    tilter.BackgroundColor3 = Color3.fromRGB(45, 0, 0)
    tilter.BorderColor3 = Color3.fromRGB(255, 0, 0)
    tilter.BorderSizePixel = 3
    tilter.Size = UDim2.new(1, 0, 0, 30)
    tilter.Font = Enum.Font.GothamSemibold
    tilter.Text = "DTexe Executor"
    tilter.TextColor3 = Color3.fromRGB(255, 100, 100)
    tilter.TextScaled = true

    local scriptBox = Instance.new("TextBox")
    scriptBox.Name = "script"
    scriptBox.Parent = frame2
    scriptBox.BackgroundColor3 = Color3.fromRGB(15, 0, 0)
    scriptBox.BorderColor3 = Color3.fromRGB(255, 0, 0)
    scriptBox.Position = UDim2.new(0.03, 0, 0.2, 0)
    scriptBox.Size = UDim2.new(0.94, 0, 0.55, 0)
    scriptBox.ClearTextOnFocus = false
    scriptBox.Font = Enum.Font.GothamSemibold
    scriptBox.Text = "-- Wklej skrypt tutaj..."
    scriptBox.TextColor3 = Color3.fromRGB(255, 140, 140)
    scriptBox.TextSize = 14
    scriptBox.TextWrapped = true
    scriptBox.MultiLine = true

    local execute = Instance.new("TextButton")
    execute.Name = "execute"
    execute.Parent = frame2
    execute.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
    execute.BorderColor3 = Color3.fromRGB(255, 0, 0)
    execute.BorderSizePixel = 3
    execute.Position = UDim2.new(0.03, 0, 0.8, 0)
    execute.Size = UDim2.new(0.45, 0, 0.15, 0)
    execute.Font = Enum.Font.SourceSansBold
    execute.Text = "Execute"
    execute.TextColor3 = Color3.fromRGB(255, 220, 220)
    execute.TextSize = 24

    execute.MouseButton1Click:Connect(function()
        loadstring(scriptBox.Text)()
    end)

    local clear = Instance.new("TextButton")
    clear.Name = "clear"
    clear.Parent = frame2
    clear.BackgroundColor3 = Color3.fromRGB(160, 0, 0)
    clear.BorderColor3 = Color3.fromRGB(255, 0, 0)
    clear.BorderSizePixel = 3
    clear.Position = UDim2.new(0.52, 0, 0.8, 0)
    clear.Size = UDim2.new(0.45, 0, 0.15, 0)
    clear.Font = Enum.Font.SourceSansBold
    clear.Text = "Clear"
    clear.TextColor3 = Color3.fromRGB(255, 220, 220)
    clear.TextSize = 24

    clear.MouseButton1Click:Connect(function()
        scriptBox.Text = ""
    end)
end)
