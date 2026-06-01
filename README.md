--!strict
local playersService = game:GetService("Players")
local localPlayer = playersService.LocalPlayer
local tweens = game:GetService("TweenService")
local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")
local lightingService = game:GetService("Lighting")

-- Criação direta na PlayerGui para compatibilidade total com celular
local playerGui = localPlayer:WaitForChild("PlayerGui")
local oldGui = playerGui:FindFirstChild("HubLukaMenuMobile")
if oldGui then oldGui:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "HubLukaMenuMobile"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = playerGui

-- Paleta de cores escura e neon
local BG_COLOR = Color3.fromRGB(15, 15, 18)
local PANEL_COLOR = Color3.fromRGB(24, 24, 30)
local ACCENT_COLOR = Color3.fromRGB(0, 240, 255) 
local TEXT_COLOR = Color3.fromRGB(240, 240, 245)
local TOGGLE_ON = Color3.fromRGB(0, 200, 115)
local TOGGLE_OFF = Color3.fromRGB(40, 40, 50)
local TROLL_COLOR = Color3.fromRGB(255, 0, 100)

-- Janela Principal
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 540, 0, 280)
MainFrame.Position = UDim2.new(0.5, -270, 0.4, -140)
MainFrame.BackgroundColor3 = BG_COLOR
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = false
MainFrame.Parent = ScreenGui

local cornerMain = Instance.new("UICorner")
cornerMain.CornerRadius = UDim.new(0, 10)
cornerMain.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = ACCENT_COLOR
MainStroke.Thickness = 1.5
MainStroke.Parent = MainFrame

-- Topbar do Menu
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 40)
TopBar.BackgroundTransparency = 1
TopBar.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 1, 0)
Title.Position = UDim2.new(0, 15, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "⚡ LUKA HUB <font color='#00f0ff'>v1.5 Pure Luau</font>"
Title.RichText = true
Title.TextColor3 = TEXT_COLOR
Title.TextSize = 14
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

-- Botão Minimizar
local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Size = UDim2.new(0, 28, 0, 28)
MinimizeButton.Position = UDim2.new(1, -38, 0, 6)
MinimizeButton.BackgroundColor3 = PANEL_COLOR
MinimizeButton.Text = "—"
MinimizeButton.TextColor3 = ACCENT_COLOR
MinimizeButton.TextSize = 12
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.Parent = TopBar
local cornerMin = Instance.new("UICorner")
cornerMin.CornerRadius = UDim.new(0, 6)
cornerMin.Parent = MinimizeButton

-- Botão Flutuante (Abre o menu)
local FloatButton = Instance.new("TextButton")
FloatButton.Size = UDim2.new(0, 50, 0, 50)
FloatButton.Position = UDim2.new(0.05, 0, 0.25, 0)
FloatButton.BackgroundColor3 = BG_COLOR
FloatButton.BackgroundTransparency = 0.2
FloatButton.Text = ""
FloatButton.Active = true
FloatButton.Draggable = true
FloatButton.Visible = true
FloatButton.Parent = ScreenGui

local cornerFloat = Instance.new("UICorner")
cornerFloat.CornerRadius = UDim.new(1, 0)
cornerFloat.Parent = FloatButton

local FloatStroke = Instance.new("UIStroke")
FloatStroke.Color = ACCENT_COLOR
FloatStroke.Thickness = 2
FloatStroke.Parent = FloatButton

local FloatLogo = Instance.new("TextLabel")
FloatLogo.Size = UDim2.new(1, 0, 1, 0)
FloatLogo.BackgroundTransparency = 1
FloatLogo.Text = "LK"
FloatLogo.TextColor3 = ACCENT_COLOR
FloatLogo.TextSize = 14
FloatLogo.Font = Enum.Font.GothamBold
FloatLogo.Parent = FloatButton

FloatButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    FloatButton.Visible = false
end)

MinimizeButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    FloatButton.Visible = true
end)

-- Painel 1: Configurações Gerais (Esquerda)
local LeftScroll = Instance.new("ScrollingFrame")
LeftScroll.Size = UDim2.new(0, 165, 1, -55)
LeftScroll.Position = UDim2.new(0, 12, 0, 45)
LeftScroll.BackgroundTransparency = 1
LeftScroll.BorderSizePixel = 0
LeftScroll.ScrollBarThickness = 2
LeftScroll.ScrollBarImageColor3 = ACCENT_COLOR
LeftScroll.Parent = MainFrame

local LeftLayout = Instance.new("UIListLayout")
LeftLayout.Padding = UDim.new(0, 6)
LeftLayout.Parent = LeftScroll

-- Painel 2: ÁREA TROLL (Centro)
local CenterPanel = Instance.new("Frame")
CenterPanel.Size = UDim2.new(0, 165, 1, -55)
CenterPanel.Position = UDim2.new(0, 187, 0, 45)
CenterPanel.BackgroundTransparency = 1
CenterPanel.Parent = MainFrame

local TrollTitle = Instance.new("TextLabel")
TrollTitle.Size = UDim2.new(1, 0, 0, 18)
TrollTitle.BackgroundTransparency = 1
TrollTitle.Text = "😈 ABA TROLL"
TrollTitle.TextColor3 = TROLL_COLOR
TrollTitle.TextSize = 10
TrollTitle.Font = Enum.Font.GothamBold
TrollTitle.TextXAlignment = Enum.TextXAlignment.Left
TrollTitle.Parent = CenterPanel

local CenterScroll = Instance.new("ScrollingFrame")
CenterScroll.Size = UDim2.new(1, 0, 1, -22)
CenterScroll.Position = UDim2.new(0, 0, 0, 22)
CenterScroll.BackgroundTransparency = 1
CenterScroll.BorderSizePixel = 0
CenterScroll.ScrollBarThickness = 2
CenterScroll.ScrollBarImageColor3 = TROLL_COLOR
CenterScroll.Parent = CenterPanel

local CenterLayout = Instance.new("UIListLayout")
CenterLayout.Padding = UDim.new(0, 6)
CenterLayout.Parent = CenterScroll

-- Painel 3: Lista de Usuários / Teleporte (Direita)
local RightPanel = Instance.new("Frame")
RightPanel.Size = UDim2.new(0, 160, 1, -55)
RightPanel.Position = UDim2.new(0, 362, 0, 45)
RightPanel.BackgroundTransparency = 1
RightPanel.Parent = MainFrame

local TpTitle = Instance.new("TextLabel")
TpTitle.Size = UDim2.new(1, 0, 0, 18)
TpTitle.BackgroundTransparency = 1
TpTitle.Text = "🎯 TELEPORTE"
TpTitle.TextColor3 = Color3.fromRGB(150, 150, 160)
TpTitle.TextSize = 10
TpTitle.Font = Enum.Font.GothamBold
TpTitle.TextXAlignment = Enum.TextXAlignment.Left
TpTitle.Parent = RightPanel

local PlayerList = Instance.new("ScrollingFrame")
PlayerList.Size = UDim2.new(1, 0, 1, -22)
PlayerList.Position = UDim2.new(0, 0, 0, 22)
PlayerList.BackgroundColor3 = PANEL_COLOR
PlayerList.BorderSizePixel = 0
PlayerList.ScrollBarThickness = 2
PlayerList.ScrollBarImageColor3 = ACCENT_COLOR
PlayerList.Parent = RightPanel
local cornerList = Instance.new("UICorner")
cornerList.CornerRadius = UDim.new(0, 6)
cornerList.Parent = PlayerList

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 5)
ListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
ListLayout.Parent = PlayerList

-- Construtor de Botões de Alternância
local function createToggle(name: string, parent: Instance, isTroll: boolean, callback: (boolean) -> ()): TextButton
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -6, 0, 30)
    button.BackgroundColor3 = TOGGLE_OFF
    button.Text = name .. " • OFF"
    button.TextColor3 = Color3.fromRGB(180, 180, 190)
    button.TextSize = 10
    button.Font = Enum.Font.GothamBold
    button.Parent = parent
    
    local cornerBtn = Instance.new("UICorner")
    cornerBtn.CornerRadius = UDim.new(0, 6)
    cornerBtn.Parent = button
    
    local activeColor = if isTroll then TROLL_COLOR else TOGGLE_ON
    local enabled = false
    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        tweens:Create(button, TweenInfo.new(0.15), {
            BackgroundColor3 = if enabled then activeColor else TOGGLE_OFF,
            TextColor3 = if enabled then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(180, 180, 190)
        }):Play()
        button.Text = name .. (if enabled then " • ON" else " • OFF")
        callback(enabled)
    end)
    return button
end

local function styleInput(input: TextBox, placeholder: string)
    input.Size = UDim2.new(1, -6, 0, 24)
    input.BackgroundColor3 = PANEL_COLOR
    input.TextColor3 = ACCENT_COLOR
    input.PlaceholderText = placeholder
    input.PlaceholderColor3 = Color3.fromRGB(90, 90, 100)
    input.TextSize = 10
    input.Font = Enum.Font.GothamBold
    input.Parent = LeftScroll
    
    local cornerIn = Instance.new("UICorner")
    cornerIn.CornerRadius = UDim.new(0, 6)
    cornerIn.Parent = input
    
    local strokeIn = Instance.new("UIStroke")
    strokeIn.Color = ACCENT_COLOR
    strokeIn.Thickness = 1
    strokeIn.Parent = input
end

-- Gerenciamento de Estados
local speedEnabled, jumpEnabled, noclipEnabled, flyEnabled, infJumpEnabled, afkEnabled, flingEnabled = false, false, false, false, false, false, false
local pullBlocksEnabled, bringPlayersEnabled = false, false
local speedValue, jumpValue = 16, 50
local flySpeed = 40

-- Ajustes de Movimentação do Personagem
createToggle("Mudar Velocidade", LeftScroll, false, function(state) speedEnabled = state end)
local SpeedInput = Instance.new("TextBox")
styleInput(SpeedInput, "Velocidade (Ex: 50)")
SpeedInput.Text = "16"
SpeedInput.FocusLost:Connect(function()
    local num = tonumber(SpeedInput.Text)
    speedValue = if num then math.clamp(num, 1, 150) else speedValue
    SpeedInput.Text = tostring(speedValue)
end)

createToggle("Mudar Altura Pulo", LeftScroll, false, function(state) jumpEnabled = state end)
local JumpInput = Instance.new("TextBox")
styleInput(JumpInput, "Força Pulo (Ex: 100)")
JumpInput.Text = "50"
JumpInput.FocusLost:Connect(function()
    local num = tonumber(JumpInput.Text)
    jumpValue = if num then math.clamp(num, 50, 500) else jumpValue
    JumpInput.Text = tostring(jumpValue)
end)

runService.RenderStepped:Connect(function()
    local char = localPlayer.Character
    local hum = if char then char:FindFirstChildOfClass("Humanoid") else nil
    if hum then 
        if speedEnabled then hum.WalkSpeed = speedValue end
        if jumpEnabled then
            hum.UseJumpPower = true
            hum.JumpPower = jumpValue
        end
    end
end)

-- =========================================================
-- 🔥 ABA TROLL ATIVADA (CENTRO DO MENU)
-- =========================================================

-- TROLL: FLING (Matar Encostando)
local flingBv = nil
createToggle("Fling (Matar Encostando)", CenterScroll, true, function(state)
    flingEnabled = state
    if flingEnabled then
        task.spawn(function()
            while flingEnabled do
                runService.Heartbeat:Wait()
                local char = localPlayer.Character
                local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
                if hrp then
                    if not flingBv or flingBv.Parent ~= hrp then
                        if flingBv then flingBv:Destroy() end
                        flingBv = Instance.new("BodyAngularVelocity")
                        flingBv.MaxTorque = Vector3.new(1, 1, 1) * math.huge
                        flingBv.P = math.huge
                        flingBv.Parent = hrp
                    end
                    flingBv.AngularVelocity = if flingBv.AngularVelocity.Y == 95000 then Vector3.new(0, 95160, 0) else Vector3.new(0, 95000, 0)
                    for _, part in char:GetDescendants() do
                        if part:IsA("BasePart") then part.CanCollide = false end
                    end
                end
            end
            if flingBv then flingBv:Destroy(); flingBv = nil end
        end)
    else
        if flingBv then flingBv:Destroy(); flingBv = nil end
    end
end)

-- TROLL: ÍMÃ DE BLOCOS
createToggle("Puxar Blocos (Imã)", CenterScroll, true, function(state)
    pullBlocksEnabled = state
    if pullBlocksEnabled then
        task.spawn(function()
            while pullBlocksEnabled do
                task.wait(0.15)
                local char = localPlayer.Character
                local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
                if hrp then
                    for _, obj in workspace:GetDescendants() do
                        if obj:IsA("BasePart") and not obj.Anchored and not obj:IsDescendantOf(char) and not obj.Parent:FindFirstChildOfClass("Humanoid") then
                            local distance = (obj.Position - hrp.Position).Magnitude
                            if distance < 150 then
                                obj.AssemblyLinearVelocity = (hrp.Position - obj.Position).Unit * 60
                            end
                        end
                    end
                end
            end
        end)
    end
end)

-- TROLL: PUXAR PLAYERS (Otimizado Mobile Delta)
createToggle("Puxar Todos Players", CenterScroll, true, function(state)
    bringPlayersEnabled = state
    if bringPlayersEnabled then
        task.spawn(function()
            while bringPlayersEnabled do
                task.wait(0.4)
                local myChar = localPlayer.Character
                local myHrp = if myChar then myChar:FindFirstChild("HumanoidRootPart") else nil
                if myHrp then
                    for _, p in playersService:GetPlayers() do
                        if p ~= localPlayer and p.Character then
                            local tHrp = p.Character:FindFirstChild("HumanoidRootPart")
                            if tHrp then
                                myHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 1.2)
                            end
                        end
                    end
                end
            end
        end)
    end
end)

-- =========================================================

-- Passar por objetos (NoClip)
createToggle("NoClip (Paredes)", LeftScroll, false, function(state) noclipEnabled = state end)
runService.Stepped:Connect(function()
    if (noclipEnabled or flingEnabled) and localPlayer.Character then
        for _, part in localPlayer.Character:GetDescendants() do
            if part:IsA("BasePart") then part.CanCollide = false end
        end
    end
end)

-- Sistema de Voo (Fly)
local bodyGyro, bodyVelocity
createToggle("Fly (Voar)", LeftScroll, false, function(state)
    flyEnabled = state
    if flyEnabled then
        local char = localPlayer.Character
        local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
        if hrp then
            bodyGyro = Instance.new("BodyGyro")
            bodyVelocity = Instance.new("BodyVelocity")
            
            bodyGyro.P = 9e4
            bodyGyro.maxTorque = Vector3.new(9e9, 9e9, 9e9)
            bodyGyro.cframe = hrp.CFrame
            bodyGyro.Parent = hrp
            
            bodyVelocity.velocity = Vector3.new(0, 0.1, 0)
            bodyVelocity.maxForce = Vector3.new(9e9, 9e9, 9e9)
            bodyVelocity.Parent = hrp
            
            local cam = workspace.CurrentCamera
            task.spawn(function()
                while flyEnabled and char and hrp and bodyVelocity and bodyGyro do
                    task.wait()
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    local move = if hum then hum.MoveDirection else Vector3.zero
                    bodyVelocity.velocity = if move.Magnitude > 0 then cam.CFrame.LookVector * flySpeed * move.Magnitude else Vector3.new(0, 0.1, 0)
                    bodyGyro.cframe = cam.CFrame
                end
            end)
        end
    else
        if bodyGyro then bodyGyro:Destroy() end
        if bodyVelocity then bodyVelocity:Destroy() end
    end
end)

-- Identificação Visual (ESP)
createToggle("ESP Contorno", LeftScroll, false, function(state)
    if state then
        local function addHl(p)
            if p == localPlayer then return end
            local function run(c)
                if not c or c:FindFirstChild("ESPHighlight") then return end
                local hl = Instance.new("Highlight")
                hl.Name = "ESPHighlight"
                hl.FillColor = ACCENT_COLOR
                hl.FillTransparency = 0.5
                hl.Adornee = c
                hl.Parent = c
            end
            if p.Character then run(p.Character) end
            p.CharacterAdded:Connect(run)
        end
        for _, p in playersService:GetPlayers() do addHl(p) end
        playersService.PlayerAdded:Connect(addHl)
    else
        for _, obj in workspace:GetDescendants() do
            if obj.Name == "ESPHighlight" then obj:Destroy() end
        end
    end
end)

-- Pulo Contínuo
createToggle("Pulo Infinito", LeftScroll, false, function(state) infJumpEnabled = state end)
userInputService.JumpRequest:Connect(function()
    if infJumpEnabled then
        local char = localPlayer.Character
        local hum = if char then char:FindFirstChildOfClass("Humanoid") else nil
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

-- Recursos Gráficos e de Câmera
createToggle("NoClip de Câmera", LeftScroll, false, function(state)
    localPlayer.DevCameraOcclusionMode = if state then Enum.DevCameraOcclusionMode.Invisicam else Enum.DevCameraOcclusionMode.Zoom
end)

createToggle("FullBright", LeftScroll, false, function(state)
    lightingService.Ambient = if state then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(127, 127, 127)
    lightingService.OutdoorAmbient = if state then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(127, 127, 127)
    lightingService.GlobalShadows = not state
end)

createToggle("Anti-Lag", LeftScroll, false, function(state)
    if state then
        for _, obj in workspace:GetDescendants() do
            if obj:IsA("Texture") or obj:IsA("Decal") then obj:Destroy() end
        end
    end
end)

createToggle("Prevenção de Ausência (AFK)", LeftScroll, false, function(state) afkEnabled = state end)
localPlayer.Idled:Connect(function()
    if afkEnabled then 
        game:GetService("VirtualUser"):CaptureController()
        game:GetService("VirtualUser"):ClickButton2(Vector2.new(0, 0)) 
    end
end)

-- Rolagem automática adaptável
runService.RenderStepped:Connect(function()
    LeftScroll.CanvasSize = UDim2.new(0, 0, 0, LeftLayout.AbsoluteContentSize.Y + 15)
    CenterScroll.CanvasSize = UDim2.new(0, 0, 0, CenterLayout.AbsoluteContentSize.Y + 15)
end)

-- Gerenciamento de Teleporte para Jogadores
local spectatingPlayer = nil
local function updateList()
    for _, child in PlayerList:GetChildren() do if child:IsA("Frame") then child:Destroy() end end
    for _, p in playersService:GetPlayers() do
        if p ~= localPlayer then
            local container = Instance.new("Frame")
            container.Size = UDim2.new(1, -8, 0, 30)
            container.BackgroundTransparency = 1
            container.Parent = PlayerList
            
            local tpBtn = Instance.new("TextButton")
            tpBtn.Size = UDim2.new(0.65, -2, 1, 0)
            tpBtn.BackgroundColor3 = TOGGLE_OFF
            tpBtn.Text = p.DisplayName or p.Name
            tpBtn.TextColor3 = TEXT_COLOR
            tpBtn.TextSize = 9
            tpBtn.Font = Enum.Font.GothamBold
            tpBtn.Parent = container
            local cornerTp = Instance.new("UICorner")
            cornerTp.CornerRadius = UDim.new(0, 4)
            cornerTp.Parent = tpBtn
            
            local viewBtn = Instance.new("TextButton")
            viewBtn.Size = UDim2.new(0.35, -2, 1, 0)
            viewBtn.Position = UDim2.new(0.65, 2, 0, 0)
            viewBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 45)
            viewBtn.Text = "Olhar"
            viewBtn.TextColor3 = ACCENT_COLOR
            viewBtn.TextSize = 9
            viewBtn.Font = Enum.Font.GothamBold
            viewBtn.Parent = container
            local cornerV = Instance.new("UICorner")
            cornerV.CornerRadius = UDim.new(0, 4)
            cornerV.Parent = viewBtn
            
            tpBtn.MouseButton1Click:Connect(function()
                local tChar, mChar = p.Character, localPlayer.Character
                if tChar and mChar then
                    local tHrp = tChar:FindFirstChild("HumanoidRootPart")
                    local mHrp = mChar:FindFirstChild("HumanoidRootPart")
                    if tHrp and mHrp then mHrp.CFrame = tHrp.CFrame * CFrame.newend)

MinimizeButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    FloatButton.Visible = true
end)

-- 1. Painel de Funções Gerais (Esquerda)
local LeftScroll = Instance.new("ScrollingFrame")
LeftScroll.Size = UDim2.new(0, 175, 1, -55)
LeftScroll.Position = UDim2.new(0, 12, 0, 45)
LeftScroll.BackgroundTransparency = 1
LeftScroll.BorderSizePixel = 0
LeftScroll.ScrollBarThickness = 2
LeftScroll.ScrollBarImageColor3 = ACCENT_COLOR
LeftScroll.Parent = MainFrame

local LeftLayout = Instance.new("UIListLayout")
LeftLayout.Padding = UDim.new(0, 6)
LeftLayout.Parent = LeftScroll

-- 2. Painel Troll (Centro)
local CenterPanel = Instance.new("Frame")
CenterPanel.Size = UDim2.new(0, 175, 1, -55)
CenterPanel.Position = UDim2.new(0, 197, 0, 45)
CenterPanel.BackgroundTransparency = 1
CenterPanel.Parent = MainFrame

local TrollTitle = Instance.new("TextLabel")
TrollTitle.Size = UDim2.new(1, 0, 0, 18)
TrollTitle.BackgroundTransparency = 1
TrollTitle.Text = "😈 ABA TROLL"
TrollTitle.TextColor3 = TROLL_COLOR
TrollTitle.TextSize = 10
TrollTitle.Font = Enum.Font.GothamBold
TrollTitle.TextXAlignment = Enum.TextXAlignment.Left
TrollTitle.Parent = CenterPanel

local CenterScroll = Instance.new("ScrollingFrame")
CenterScroll.Size = UDim2.new(1, 0, 1, -22)
CenterScroll.Position = UDim2.new(0, 0, 0, 22)
CenterScroll.BackgroundTransparency = 1
CenterScroll.BorderSizePixel = 0
CenterScroll.ScrollBarThickness = 2
CenterScroll.ScrollBarImageColor3 = TROLL_COLOR
CenterScroll.Parent = CenterPanel

local CenterLayout = Instance.new("UIListLayout")
CenterLayout.Padding = UDim.new(0, 6)
CenterLayout.Parent = CenterScroll

-- 3. Painel de Jogadores (Direita)
local RightPanel = Instance.new("Frame")
RightPanel.Size = UDim2.new(0, 165, 1, -55)
RightPanel.Position = UDim2.new(0, 382, 0, 45)
RightPanel.BackgroundTransparency = 1
RightPanel.Parent = MainFrame

local TpTitle = Instance.new("TextLabel")
TpTitle.Size = UDim2.new(1, 0, 0, 18)
TpTitle.BackgroundTransparency = 1
TpTitle.Text = "🎯 JOGADORES"
TpTitle.TextColor3 = Color3.fromRGB(150, 150, 160)
TpTitle.TextSize = 10
TpTitle.Font = Enum.Font.GothamBold
TpTitle.TextXAlignment = Enum.TextXAlignment.Left
TpTitle.Parent = RightPanel

local PlayerList = Instance.new("ScrollingFrame")
PlayerList.Size = UDim2.new(1, 0, 1, -22)
PlayerList.Position = UDim2.new(0, 0, 0, 22)
PlayerList.BackgroundColor3 = PANEL_COLOR
PlayerList.BorderSizePixel = 0
PlayerList.ScrollBarThickness = 2
PlayerList.ScrollBarImageColor3 = ACCENT_COLOR
PlayerList.Parent = RightPanel
Instance.new("UICorner", PlayerList).CornerRadius = UDim.new(0, 8)

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 5)
ListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
ListLayout.Parent = PlayerList

-- Construtor de Toggles Otimizado
local function createToggle(name: string, parent: Instance, isTroll: boolean, callback: (boolean) -> ()): TextButton
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -6, 0, 30)
    button.BackgroundColor3 = TOGGLE_OFF
    button.Text = name .. " • OFF"
    button.TextColor3 = Color3.fromRGB(180, 180, 190)
    button.TextSize = 10
    button.Font = Enum.Font.GothamBold
    button.Parent = parent
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 6)
    
    local activeColor = if isTroll then TROLL_COLOR else TOGGLE_ON
    local enabled = false
    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        tweens:Create(button, TweenInfo.new(0.2), {
            BackgroundColor3 = if enabled then activeColor else TOGGLE_OFF,
            TextColor3 = if enabled then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(180, 180, 190)
        }):Play()
        button.Text = name .. (if enabled then " • ON" else " • OFF")
        callback(enabled)
    end)
    return button
end

local function styleInput(input: TextBox, placeholder: string)
    input.Size = UDim2.new(1, -6, 0, 24)
    input.BackgroundColor3 = PANEL_COLOR
    input.TextColor3 = ACCENT_COLOR
    input.PlaceholderText = placeholder
    input.PlaceholderColor3 = Color3.fromRGB(90, 90, 100)
    input.TextSize = 10
    input.Font = Enum.Font.GothamBold
    input.Parent = LeftScroll
    Instance.new("UICorner", input).CornerRadius = UDim.new(0, 6)
    local stroke = Instance.new("UIStroke", input)
    stroke.Color = ACCENT_COLOR
    stroke.Thickness = 1
end

-- Estados de Variáveis
local speedEnabled, jumpEnabled, noclipEnabled, flyEnabled, infJumpEnabled, afkEnabled, flingEnabled = false, false, false, false, false, false, false
local pullBlocksEnabled, bringPlayersEnabled = false, false
local speedValue, jumpValue = 16, 50
local flySpeed = 50

-- MUDAR VELOCIDADE
createToggle("Mudar Velocidade", LeftScroll, false, function(state) speedEnabled = state end)
local SpeedInput = Instance.new("TextBox")
styleInput(SpeedInput, "Velocidade (Ex: 50)")
SpeedInput.Text = "16"
SpeedInput.FocusLost:Connect(function()
    local num = tonumber(SpeedInput.Text)
    speedValue = if num then math.clamp(num, 1, 150) else speedValue
    SpeedInput.Text = tostring(speedValue)
end)

-- MUDAR PULO
createToggle("Mudar Altura Pulo", LeftScroll, false, function(state) jumpEnabled = state end)
local JumpInput = Instance.new("TextBox")
styleInput(JumpInput, "Força Pulo (Ex: 100)")
JumpInput.Text = "50"
JumpInput.FocusLost:Connect(function()
    local num = tonumber(JumpInput.Text)
    jumpValue = if num then math.clamp(num, 50, 500) else jumpValue
    JumpInput.Text = tostring(jumpValue)
end)

runService.RenderStepped:Connect(function()
    local char = localPlayer.Character
    local hum = if char then char:FindFirstChildOfClass("Humanoid") else nil
    if hum then 
        hum.WalkSpeed = if speedEnabled then speedValue else 16 
        if jumpEnabled then
            hum.UseJumpPower = true; hum.JumpPower = jumpValue
        else
            hum.JumpPower = 50
        end
    end
end)

-- ABA TROLL - PUXAR BLOCOS (ÍMÃ)
createToggle("Puxar Blocos (Imã)", CenterScroll, true, function(state)
    pullBlocksEnabled = state
    if pullBlocksEnabled then
        task.spawn(function()
            while pullBlocksEnabled do
                task.wait(0.1)
                local char = localPlayer.Character
                local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
                if hrp then
                    for _, obj in workspace:GetDescendants() do
                        if obj:IsA("BasePart") and not obj.Anchored and not obj:IsDescendantOf(char) and not obj.Parent:FindFirstChildOfClass("Humanoid") then
                            local distance = (obj.Position - hrp.Position).Magnitude
                            if distance < 180 then
                                obj.AssemblyLinearVelocity = (hrp.Position - obj.Position).Unit * 65
                            end
                        end
                    end
                end
            end
        end)
    end
end)

-- ABA TROLL - PUXAR TODOS OS PLAYERS
createToggle("Puxar Todos Players", CenterScroll, true, function(state)
    bringPlayersEnabled = state
    if bringPlayersEnabled then
        task.spawn(function()
            while bringPlayersEnabled do
                task.wait(0.3) -- Delay para estabilidade de rede
                local myChar = localPlayer.Character
                local myHrp = if myChar then myChar:FindFirstChild("HumanoidRootPart") else nil
                if myHrp then
                    for _, p in playersService:GetPlayers() do
                        if p ~= localPlayer and p.Character then
                            local tHrp = p.Character:FindFirstChild("HumanoidRootPart")
                            if tHrp then
                                myHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 1)
                            end
                        end
                    end
                end
            end
        end)
    end
end)

-- ABA TROLL - FLING MOUSE/BODY
local flingBv = nil
createToggle("Fling (Matar Encostando)", CenterScroll, true, function(state)
    flingEnabled = state
    if flingEnabled then
        task.spawn(function()
            while flingEnabled do
                runService.Heartbeat:Wait()
                local char = localPlayer.Character
                local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
                if hrp then
                    if not flingBv or flingBv.Parent ~= hrp then
                        if flingBv then flingBv:Destroy() end
                        flingBv = Instance.new("BodyAngularVelocity")
                        flingBv.MaxTorque = Vector3.new(1, 1, 1) * math.huge
                        flingBv.P = math.huge; flingBv.Parent = hrp
                    end
                    flingBv.AngularVelocity = if flingBv.AngularVelocity.Y == 95000 then Vector3.new(0, 95162, 0) else Vector3.new(0, 95000, 0)
                    for _, part in char:GetDescendants() do
                        if part:IsA("BasePart") then part.CanCollide = false end
                    end
                end
            end
            if flingBv then flingBv:Destroy(); flingBv = nil end
        end)
    else
        if flingBv then flingBv:Destroy(); flingBv = nil end
    end
end)

-- NOCLIP
createToggle("NoClip (Paredes)", LeftScroll, false, function(state) noclipEnabled = state end)
runService.Stepped:Connect(function()
    if (noclipEnabled or flingEnabled) and localPlayer.Character then
        for _, part in localPlayer.Character:GetDescendants() do
            if part:IsA("BasePart") then part.CanCollide = false end
        end
    end
end)

-- FLY
local bodyGyro, bodyVelocity
createToggle("Fly (Voar)", LeftScroll, false, function(state)
    flyEnabled = state
    if flyEnabled then
        local char = localPlayer.Character
        local hrp = if char then char:FindFirstChild("HumanoidRootPart") else nil
        if hrp then
            bodyGyro, bodyVelocity = Instance.new("BodyGyro"), Instance.new("BodyVelocity")
            bodyGyro.P = 9e4; bodyGyro.maxTorque = Vector3.new(9e9, 9e9, 9e9); bodyGyro.cframe = hrp.CFrame; bodyGyro.Parent = hrp
            bodyVelocity.velocity = Vector3.new(0, 0.1, 0); bodyVelocity.maxForce = Vector3.new(9e9, 9e9, 9e9); bodyVelocity.Parent = hrp
            local cam = workspace.CurrentCamera
            task.spawn(function()
                while flyEnabled and char and hrp and bodyVelocity and bodyGyro do
                    task.wait()
                    local hum = char:FindFirstChildOfClass("Humanoid")
                    local move = Vector3.zero
                    if hum then move = hum.MoveDirection end
                    bodyVelocity.velocity = if move.Magnitude > 0 then cam.CFrame.LookVector * flySpeed * move.Magnitude else Vector3.zero
                    bodyGyro.cframe = cam.CFrame
                end
            end)
        end
    else
        if bodyGyro then bodyGyro:Destroy() end
        if bodyVelocity then bodyVelocity:Destroy() end
    end
end)

-- ESP HIGHLIGHT
createToggle("ESP Contorno", LeftScroll, false, function(state)
    if state then
        local function addHl(p)
            if p == localPlayer then return end
            local function run(c)
                if not c or c:FindFirstChild("ESPHighlight") then return end
                local hl = Instance.new("Highlight")
                hl.Name = "ESPHighlight"; hl.FillColor = ACCENT_COLOR; hl.FillTransparency = 0.5
                hl.Adornee = c; hl.Parent = c
            end
            if p.Character then run(p.Character) end
            p.CharacterAdded:Connect(run)
        end
        for _, p in playersService:GetPlayers() do addHl(p) end
        playersService.PlayerAdded:Connect(addHl)
    else
        for _, obj in workspace:GetDescendants() do
            if obj.Name == "ESPHighlight" then obj:Destroy() end
        end
    end
end)

-- PULO INFINITO
createToggle("Pulo Infinito", LeftScroll, false, function(state) infJumpEnabled = state end)
userInputService.JumpRequest:Connect(function()
    if infJumpEnabled then
        local char = localPlayer.Character
        local hum = if char then char:FindFirstChildOfClass("Humanoid") else nil
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

-- CONFIGURAÇÕES VISUAIS E ANTI-LAG
createToggle("NoClip de Câmera", LeftScroll, false, function(state)
    localPlayer.DevCameraOcclusionMode = if state then Enum.DevCameraOcclusionMode.Invisicam else Enum.DevCameraOcclusionMode.Zoom
end)

createToggle("FullBright", LeftScroll, false, function(state)
    lightingService.Ambient = if state then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(127, 127, 127)
    lightingService.OutdoorAmbient = if state then Color3.fromRGB(255, 255, 255) else Color3.fromRGB(127, 127, 127)
    lightingService.GlobalShadows = not state
end)

createToggle("Anti-Lag", LeftScroll, false, function(state)
    if state then
        for _, obj in workspace:GetDescendants() do
            if obj:IsA("Texture") or obj:IsA("Decal") then obj:Destroy() end
        end
    end
end)

createToggle("Anti-AFK", LeftScroll, false, function(state) afkEnabled = state end)
localPlayer.Idled:Connect(function()
    if afkEnabled then game:GetService("VirtualUser"):CaptureController(); game:GetService("VirtualUser"):ClickButton2(Vector2.new(0, 0)) end
end)

LeftScroll.CanvasSize = UDim2.new(0, 0, 0, LeftLayout.AbsoluteContentSize.Y + 10)
CenterScroll.CanvasSize = UDim2.new(0, 0, 0, CenterLayout.AbsoluteContentSize.Y + 10)

-- SISTEMA DA LISTA DE TELEPORTE (DIREITA)
local spectatingPlayer = nil
local function updateList()
    for _, child in PlayerList:GetChildren() do if child:IsA("Frame") then child:Destroy() end end
    for _, p in playersService:GetPlayers() do
        if p ~= localPlayer then
            local container = Instance.new("Frame")
            container.Size = UDim2.new(1, -8, 0, 30)
            container.BackgroundTransparency = 1
            container.Parent = PlayerList
            
            local tpBtn = Instance.new("TextButton")
            tpBtn.Size = UDim2.new(0.7, -2, 1, 0)
            tpBtn.BackgroundColor3 = TOGGLE_OFF
            tpBtn.Text = p.DisplayName or p.Name
            tpBtn.TextColor3 = TEXT_COLOR
            tpBtn.TextSize = 9
            tpBtn.Font = Enum.Font.GothamBold
            tpBtn.Parent = container
            Instance.new("UICorner", tpBtn).CornerRadius = UDim.new(0, 5)
            
            local viewBtn = Instance.new("TextButton")
            viewBtn.Size = UDim2.new(0.3, -2, 1, 0)
            viewBtn.Position = UDim2.new(0.7, 2, 0, 0)
            viewBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 45)
            viewBtn.Text = "Olhar"
            viewBtn.TextColor3 = ACCENT_COLOR
            viewBtn.TextSize = 9
            viewBtn.Font = Enum.Font.GothamBold
            viewBtn.Parent = container
            Instance.new("UICorner", viewBtn).CornerRadius = UDim.new(0, 5)
            local vStroke = Instance.new("UIStroke", viewBtn)
            vStroke.Color = ACCENT_COLOR
            vStroke.Thickness = 1
            
            tpBtn.MouseButton1Click:Connect(function()
                local tChar, mChar = p.Character, localPlayer.Character
                if tChar and mChar then
                    local tHrp = tChar:FindFirstChild("HumanoidRootPart")
                    local mHrp = mChar:FindFirstChild("HumanoidRootPart")
                    if tHrp and mHrp then mHrp.CFrame = tHrp.CFrame * CFrame.new(0, 3, 0) end
                end
            end)
            
            viewBtn.MouseButton1Click:Connect(function()
                local cam = workspace.CurrentCamera
                if spectatingPlayer == p then
                    spectatingPlayer = 
