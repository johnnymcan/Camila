-- ETA PETA TIMER V1
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

pcall(function()
    CoreGui.ETAPetaTimer:Destroy()
end)

local gui = Instance.new("ScreenGui")
gui.Name = "ETAPetaTimer"
gui.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,220,0,70)
frame.Position = UDim2.new(0.5,-110,0,30)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BorderSizePixel = 0
frame.Parent = gui

local total = Instance.new("TextLabel")
total.Parent = frame
total.Size = UDim2.new(1,0,0.5,0)
total.BackgroundTransparency = 1
total.TextColor3 = Color3.new(1,1,1)
total.TextScaled = true
total.Font = Enum.Font.GothamBold

local gameplay = Instance.new("TextLabel")
gameplay.Parent = frame
gameplay.Position = UDim2.new(0,0,0.5,0)
gameplay.Size = UDim2.new(1,0,0.5,0)
gameplay.BackgroundTransparency = 1
gameplay.TextColor3 = Color3.fromRGB(0,255,0)
gameplay.TextScaled = true
gameplay.Font = Enum.Font.GothamBold

local inicio = tick()
local ultimo = tick()

local tempoGameplay = 0
local emCutscene = false

local function formatar(t)
    local m = math.floor(t/60)
    local s = math.floor(t%60)
    local ms = math.floor((t%1)*1000)
    return string.format("%02d:%02d.%03d",m,s,ms)
end

RunService.RenderStepped:Connect(function()

    local agora = tick()
    local delta = agora-ultimo
    ultimo = agora

    local tempoTotal = agora-inicio

    if not emCutscene then
        tempoGameplay += delta
    end

    total.Text = "🕒 Total: "..formatar(tempoTotal)
    gameplay.Text = "⏱ Gameplay: "..formatar(tempoGameplay)

end)
