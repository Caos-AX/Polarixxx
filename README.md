local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local flying = false
local combatActive = false
local stopAtLowHP = false
local noclipActive = false
local speed = 100 

-- Variáveis do Combate
local AlvoTRAVADO = nil
local Angulo, Tempo, TempoSoco = 0, 0, 0
local RAIO, VELOCIDADE_GIRO, SUAVIDADE = 3.3, 35, 0.12
local DISTANCIA_MAX, ALTURA_PULO, VELOCIDADE_PULO, VELOCIDADE_SOCO = 22, 3.4, 2.2, 0.25

-- Objeto de Velocidade Único
local bv = Instance.new("BodyVelocity")
bv.MaxForce = Vector3.new(0,0,0)

----------------------------------------------------------------
-- LOCAL SEGURO PARA A GUI
----------------------------------------------------------------
local guiParent
pcall(function()
    guiParent = (gethui and gethui()) or CoreGui
end)
if not guiParent then
    guiParent = player:WaitForChild("PlayerGui")
end

----------------------------------------------------------------
-- FERRAMENTA DE TELEPORTE
----------------------------------------------------------------
local function criarToolTeleporte()
    if player.Backpack:FindFirstChild("📍 Teleporte") then return end
    local tool = Instance.new("Tool")
    tool.Name = "📍 Teleporte"
    tool.RequiresHandle = false
    tool.CanBeDropped = false
    tool.Parent = player.Backpack

    tool.Activated:Connect(function()
        local mouse = player:GetMouse()
        local alvoMouse = mouse.Target
        if alvoMouse and alvoMouse.Parent then
            local characterAlvo = alvoMouse.Parent:IsA("Model") and alvoMouse.Parent or alvoMouse.Parent.Parent
            local rootAlvo = characterAlvo:FindFirstChild("HumanoidRootPart")
            local meuRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            if rootAlvo and meuRoot then
                meuRoot.CFrame = rootAlvo.CFrame * CFrame.new(0, 0, 3)
            end
        end
    end)
end
criarToolTeleporte()
player.CharacterAdded:Connect(criarToolTeleporte)

----------------------------------------------------------------
-- GUI PRINCIPAL
----------------------------------------------------------------
if guiParent:FindFirstChild("FlyHeroV21_Delta") then
    guiParent["FlyHeroV21_Delta"]:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "FlyHeroV21_Delta"
gui.ResetOnSpawn = false
gui.Parent = guiParent

local menuButton = Instance.new("ImageButton")
menuButton.Size = UDim2.new(0, 35, 0, 35)
menuButton.Position = UDim2.new(0, 110, 0, 10)
menuButton.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
menuButton.Image = "rbxassetid://7072718381" 
menuButton.Parent = gui
Instance.new("UICorner", menuButton).CornerRadius = UDim.new(1, 0)

local panel = Instance.new("Frame")
panel.Size = UDim2.new(0, 130, 0, 275)
panel.Position = UDim2.new(0, 110, 0, 50)
panel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
panel.BackgroundTransparency = 0.2
panel.Visible = false 
panel.Parent = gui
Instance.new("UICorner", panel)

local function createBtn(text, pos, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 110, 0, 28)
    btn.Position = pos
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 11
    btn.Parent = panel
    Instance.new("UICorner", btn)
    return btn
end

local flyToggle = createBtn("FLY: OFF", UDim2.new(0.5, -55, 0, 30), Color3.fromRGB(150, 0, 0))
local combatToggle = createBtn("AUTO COMBAT", UDim2.new(0.5, -55, 0, 65), Color3.fromRGB(50, 50, 50))
local stopHPToggle = createBtn("STOP AT 5HP: OFF", UDim2.new(0.5, -55, 0, 100), Color3.fromRGB(130, 80, 0))
local noclipToggle = createBtn("NOCLIP: OFF", UDim2.new(0.5, -55, 0, 135), Color3.fromRGB(150, 0, 0))

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, 0, 0, 20)
speedLabel.Position = UDim2.new(0, 0, 0, 170)
speedLabel.Text = "V: " .. speed
speedLabel.TextColor3 = Color3.new(1, 1, 1)
speedLabel.Parent = panel
speedLabel.BackgroundTransparency = 1

local btnMinus = createBtn("-", UDim2.new(0.2, -15, 0, 195), Color3.fromRGB(40, 40, 40))
btnMinus.Size = UDim2.new(0, 40, 0, 30)
local btnPlus = createBtn("+", UDim2.new(0.8, -25, 0, 195), Color3.fromRGB(40, 40, 40))
btnPlus.Size = UDim2.new(0, 40, 0, 30)

-- FUNÇÃO PARA PARAR TUDO
local function forceStopAll()
    flying = false
    combatActive = false
    noclipActive = false
    AlvoTRAVADO = nil
    
    flyToggle.Text = "FLY: OFF"
    flyToggle.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
    noclipToggle.Text = "NOCLIP: OFF"
    noclipToggle.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
    combatToggle.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    
    bv.MaxForce = Vector3.new(0,0,0)
    bv.Velocity = Vector3.zero -- Para o boneco na hora
    bv.Parent = nil
    
    local char = player.Character
    if char and char:FindFirstChildOfClass("Humanoid") then
        char.Humanoid.AutoRotate = true
        char.Humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
    end
end

-- EVENTOS
menuButton.Activated:Connect(function() panel.Visible = not panel.Visible end)

flyToggle.Activated:Connect(function()
    flying = not flying
    local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
    if flying then
        flyToggle.Text = "FLY: ON"
        flyToggle.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
        if hum then hum.AutoRotate = false end
    else
        flyToggle.Text = "FLY: OFF"
        flyToggle.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
        bv.MaxForce = Vector3.new(0,0,0)
        bv.Parent = nil
        if hum then 
            hum.AutoRotate = true 
            hum:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
    end
end)

combatToggle.Activated:Connect(function()
    combatActive = not combatActive
    combatToggle.BackgroundColor3 = combatActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(50, 50, 50)
    if not combatActive then AlvoTRAVADO = nil end
end)

stopHPToggle.Activated:Connect(function()
    stopAtLowHP = not stopAtLowHP
    stopHPToggle.Text = stopAtLowHP and "STOP AT 5HP: ON" or "STOP AT 5HP: OFF"
    stopHPToggle.BackgroundColor3 = stopAtLowHP and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(130, 80, 0)
end)

noclipToggle.Activated:Connect(function()
    noclipActive = not noclipActive
    noclipToggle.Text = noclipActive and "NOCLIP: ON" or "NOCLIP: OFF"
    noclipToggle.BackgroundColor3 = noclipActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
end)

btnPlus.Activated:Connect(function() speed = math.min(speed + 25, 1000); speedLabel.Text = "V: "..speed end)
btnMinus.Activated:Connect(function() speed = math.max(speed - 25, 25); speedLabel.Text = "V: "..speed end)

-- NOCLIP LOOP
RunService.Stepped:Connect(function()
    if noclipActive and player.Character then
        pcall(function()
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") and part.CanCollide then
                    part.CanCollide = false
                end
            end
        end)
    end
end)

-- LOOP PRINCIPAL
RunService.RenderStepped:Connect(function(Delta)
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not root or not hum then return end

    if flying then
        local cam = workspace.CurrentCamera
        bv.Parent = root
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        hum:ChangeState(Enum.HumanoidStateType.Physics)
        root.CFrame = CFrame.new(root.Position, root.Position + cam.CFrame.LookVector)
        
        if hum.MoveDirection.Magnitude > 0 then
            local camCF = cam.CFrame
            local direction = (camCF.LookVector * hum.MoveDirection:Dot(Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z).Unit)) + (camCF.RightVector * hum.MoveDirection:Dot(Vector3.new(camCF.RightVector.X, 0, camCF.RightVector.Z).Unit))
            bv.Velocity = direction.Unit * speed
        else
            bv.Velocity = Vector3.zero
        end
        root.RotVelocity = Vector3.zero
    end

    if combatActive then
        if not AlvoTRAVADO or not AlvoTRAVADO.Character or AlvoTRAVADO.Character:FindFirstChild("Humanoid").Health <= 0 then
            local mDist = DISTANCIA_MAX
            for _, J in pairs(Players:GetPlayers()) do
                if J ~= player and J.Character and J.Character:FindFirstChild("HumanoidRootPart") then
                    local d = (J.Character.HumanoidRootPart.Position - root.Position).Magnitude
                    if d < mDist then mDist = d; AlvoTRAVADO = J end
                end
            end
        end

        if AlvoTRAVADO and AlvoTRAVADO.Character:FindFirstChild("Humanoid") then
            local tRoot = AlvoTRAVADO.Character:FindFirstChild("HumanoidRootPart")
            local tHum = AlvoTRAVADO.Character:FindFirstChild("Humanoid")
            
            -- LÓGICA DE SALVAMENTO NO 5HP
            if stopAtLowHP and tHum.Health <= 5 then
                if tRoot then
                    -- Te joga pro chão seguro onde o alvo está antes de desligar tudo
                    root.CFrame = CFrame.new(tRoot.Position + Vector3.new(0, 2, 0))
                end
                forceStopAll()
                return
            end
            
            if tRoot then
                Angulo += math.rad(VELOCIDADE_GIRO * Delta)
                Tempo += Delta; TempoSoco += Delta
                local hPulo = math.sin(Tempo * VELOCIDADE_PULO * math.pi) * ALTURA_PULO
                local nPos = Vector3.new(tRoot.Position.X + math.cos(Angulo) * RAIO, tRoot.Position.Y + hPulo, tRoot.Position.Z + math.sin(Angulo) * RAIO)
                root.CFrame = root.CFrame:Lerp(CFrame.new(nPos, tRoot.Position), SUAVIDADE)
                if math.sin(Tempo * VELOCIDADE_PULO * math.pi) > 0.3 then hum.Jump = true end
                if TempoSoco >= VELOCIDADE_SOCO then
                    TempoSoco = 0
                    pcall(function() fireclickdetector(tRoot.Position + tRoot.CFrame.LookVector * 2) end)
                end
            end
        end
    end
end)
