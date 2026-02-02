-- HUD F1B / Endurance Brookhaven (GT3)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

-- ================= CONFIG =================
local MAX_GEAR = 6
local MAX_SPEED = 318
local MAX_RPM = 8500
local MIN_RPM = 900
local SHIFT_DROP = 0.55
local REVERSE_MAX_SPEED = 60
local REDLINE_PERCENT = 0.82 -- 82% do RPM fica vermelho
-- =========================================

local seat = nil
local gear = "N"
local lastGear = "N"
local currentRPM = MIN_RPM
local hudClosed = false

-- ================= LIMPAR HUDS =================
pcall(function()
    if player.PlayerGui:FindFirstChild("RacingHUD") then
        player.PlayerGui.RacingHUD:Destroy()
    end
    if player.PlayerGui:FindFirstChild("MiniHUD") then
        player.PlayerGui.MiniHUD:Destroy()
    end
end)

-- ================= HUD PRINCIPAL =================
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.Name = "RacingHUD"
gui.ResetOnSpawn = false

local main = Instance.new("Frame", gui)
main.Size = UDim2.new(0,320,0,175)
main.Position = UDim2.new(1,-350,1,-205)
main.BackgroundColor3 = Color3.fromRGB(15,15,15)
main.BackgroundTransparency = 0.35
main.BorderSizePixel = 0
Instance.new("UICorner", main).CornerRadius = UDim.new(0,16)

-- VELOCIDADE
local speedLbl = Instance.new("TextLabel", main)
speedLbl.Size = UDim2.new(0,200,0,70)
speedLbl.Position = UDim2.new(0,15,0,8)
speedLbl.BackgroundTransparency = 1
speedLbl.Font = Enum.Font.GothamBlack
speedLbl.TextSize = 52
speedLbl.TextColor3 = Color3.fromRGB(0,255,200)
speedLbl.TextXAlignment = Enum.TextXAlignment.Left
speedLbl.Text = "0"

local kmhLbl = Instance.new("TextLabel", main)
kmhLbl.Size = UDim2.new(0,100,0,22)
kmhLbl.Position = UDim2.new(0,15,0,72)
kmhLbl.BackgroundTransparency = 1
kmhLbl.Font = Enum.Font.GothamBold
kmhLbl.TextSize = 16
kmhLbl.TextColor3 = Color3.fromRGB(180,180,180)
kmhLbl.TextXAlignment = Enum.TextXAlignment.Left
kmhLbl.Text = "KM/H"

-- MARCHA
local gearLbl = Instance.new("TextLabel", main)
gearLbl.Size = UDim2.new(0,60,0,60)
gearLbl.Position = UDim2.new(1,-75,0,12)
gearLbl.BackgroundColor3 = Color3.fromRGB(80,80,80)
gearLbl.Font = Enum.Font.GothamBlack
gearLbl.TextSize = 40
gearLbl.TextColor3 = Color3.fromRGB(255,255,255)
gearLbl.Text = "N"
Instance.new("UICorner", gearLbl).CornerRadius = UDim.new(0,12)

local gearsTxt = Instance.new("TextLabel", main)
gearsTxt.Size = UDim2.new(0,80,0,20)
gearsTxt.Position = UDim2.new(1,-85,0,72)
gearsTxt.BackgroundTransparency = 1
gearsTxt.Font = Enum.Font.GothamBold
gearsTxt.TextSize = 14
gearsTxt.TextColor3 = Color3.fromRGB(180,180,180)
gearsTxt.Text = "GEARS"

-- RPM TEXTO
local rpmTxt = Instance.new("TextLabel", main)
rpmTxt.Size = UDim2.new(0,60,0,18)
rpmTxt.Position = UDim2.new(0,15,0,98)
rpmTxt.BackgroundTransparency = 1
rpmTxt.Font = Enum.Font.GothamBold
rpmTxt.TextSize = 14
rpmTxt.TextColor3 = Color3.fromRGB(180,180,180)
rpmTxt.Text = "RPM"

-- BARRA RPM
local rpmBg = Instance.new("Frame", main)
rpmBg.Size = UDim2.new(1,-30,0,12)
rpmBg.Position = UDim2.new(0,15,0,120)
rpmBg.BackgroundColor3 = Color3.fromRGB(40,40,40)
rpmBg.BorderSizePixel = 0
Instance.new("UICorner", rpmBg).CornerRadius = UDim.new(0,6)

local rpmBar = Instance.new("Frame", rpmBg)
rpmBar.Size = UDim2.new(0,0,1,0)
rpmBar.BackgroundColor3 = Color3.fromRGB(0,255,200)
rpmBar.BorderSizePixel = 0
Instance.new("UICorner", rpmBar).CornerRadius = UDim.new(0,6)

-- ================= MINI HUD (X DRAG) =================
local miniGui = Instance.new("ScreenGui", player.PlayerGui)
miniGui.Name = "MiniHUD"
miniGui.ResetOnSpawn = false

local miniFrame = Instance.new("Frame", miniGui)
miniFrame.Size = UDim2.new(0,46,0,46)
miniFrame.Position = UDim2.new(0.5,-23,0.5,-23)
miniFrame.BackgroundColor3 = Color3.fromRGB(20,20,20)
miniFrame.BorderSizePixel = 0
miniFrame.Active = true
Instance.new("UICorner", miniFrame).CornerRadius = UDim.new(1,0)

local closeBtn = Instance.new("TextButton", miniFrame)
closeBtn.Size = UDim2.new(1,0,1,0)
closeBtn.BackgroundTransparency = 1
closeBtn.Font = Enum.Font.GothamBlack
closeBtn.TextSize = 24
closeBtn.TextColor3 = Color3.fromRGB(255,80,80)
closeBtn.Text = "X"
closeBtn.AutoButtonColor = false

-- DRAG SEM FECHAR
local dragging, moved = false, false
local dragStart, startPos
local DRAG_THRESHOLD = 6

local function startDrag(input)
    dragging = true
    moved = false
    dragStart = input.Position
    startPos = miniFrame.Position
end

miniFrame.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then startDrag(i) end
end)
closeBtn.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then startDrag(i) end
end)

UIS.InputChanged:Connect(function(i)
    if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then
        local d = i.Position - dragStart
        if math.abs(d.X) > DRAG_THRESHOLD or math.abs(d.Y) > DRAG_THRESHOLD then
            moved = true
        end
        miniFrame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + d.X,
            startPos.Y.Scale, startPos.Y.Offset + d.Y
        )
    end
end)

UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
        if not moved then
            hudClosed = true
            gui:Destroy()
            miniGui:Destroy()
        end
    end
end)

-- ================= LÓGICA RPM / MARCHAS =================
RunService.RenderStepped:Connect(function()
    if hudClosed then return end

    local speed = 0

    if seat and seat.Parent then
        local vel = seat.AssemblyLinearVelocity
        local look = seat.CFrame.LookVector
        local dot = vel:Dot(look)
        speed = vel.Magnitude * 3.6

        if dot < -2 then
            gear = "R"
            local t = math.clamp(speed / REVERSE_MAX_SPEED, 0, 1)
            currentRPM += ((MIN_RPM + t*(MAX_RPM-MIN_RPM)) - currentRPM) * 0.15
        else
            local step = MAX_SPEED / MAX_GEAR
            gear = math.clamp(math.floor(speed / step) + 1, 1, MAX_GEAR)

            if gear ~= lastGear then
                currentRPM = currentRPM * SHIFT_DROP
                lastGear = gear
            end

            local minS = (gear-1)*step
            local maxS = gear*step
            local t = math.clamp((speed-minS)/(maxS-minS),0,1)
            local targetRPM = MIN_RPM + t*(MAX_RPM-MIN_RPM)
            currentRPM += (targetRPM-currentRPM)*0.15
        end
    else
        gear = "N"
        currentRPM += (MIN_RPM-currentRPM)*0.1
        lastGear = "N"
    end

    local rpmPercent = math.clamp(currentRPM / MAX_RPM, 0, 1)

    speedLbl.Text = tostring(math.floor(speed))
    gearLbl.Text = tostring(gear)
    rpmBar.Size = UDim2.new(rpmPercent,0,1,0)

    -- COR VERMELHA NO LIMITE
    if rpmPercent >= REDLINE_PERCENT then
        rpmBar.BackgroundColor3 = Color3.fromRGB(255,60,60)
    else
        rpmBar.BackgroundColor3 = Color3.fromRGB(0,255,200)
    end
end)

-- ================= DETECTAR VEÍCULO =================
local function setupCharacter(char)
    local hum = char:WaitForChild("Humanoid",5)
    if not hum then return end
    hum.Seated:Connect(function(sit, s)
        if sit and s and s:IsA("VehicleSeat") then
            seat = s
        else
            seat = nil
        end
    end)
end

if player.Character then setupCharacter(player.Character) end
player.CharacterAdded:Connect(setupCharacter)
