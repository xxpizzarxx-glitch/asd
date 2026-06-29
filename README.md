--[[
    SCRIPT: Hitbox (ESP) + Aimbot + Hub Simples
    TECLAS: 8 = Ativar/Desativar Hitbox | 9 = Ativar/Desativar Aimbot
    EXECUTOR: Synapse, KRNL, ScriptWare, etc.
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualInput = game:GetService("VirtualInputManager")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ========== CONFIGURAÇÕES ==========
local ESP_COLOR = Color3.fromRGB(255, 50, 50) -- Vermelho para a hitbox
local AIMBOT_FOV = 200 -- Distância máxima do mouse para mirar (em pixels)
local AIMBOT_SMOOTH = 1 -- 1 = Instantâneo, maior = mais suave (ex: 5)

-- ========== VARIÁVEIS DE ESTADO ==========
local hitboxEnabled = false
local aimbotEnabled = false
local espObjects = {} -- Guarda os objetos de desenho
local hubObjects = {} -- Guarda os objetos do menu

-- ========== FUNÇÃO PARA CRIAR O HUB ==========
local function CreateHub()
    -- Fundo do Hub
    local background = Drawing.new("Square")
    background.Visible = true
    background.Filled = true
    background.Color = Color3.fromRGB(20, 20, 25)
    background.Transparency = 0.7
    background.Size = Vector2.new(180, 110)
    background.Position = Vector2.new(15, 15)
    table.insert(hubObjects, background)

    -- Título
    local title = Drawing.new("Text")
    title.Visible = true
    title.Text = "🚀 SCRIPT HUB"
    title.Color = Color3.fromRGB(255, 255, 255)
    title.Size = 18
    title.Position = Vector2.new(25, 20)
    title.Center = false
    title.Font = 3
    table.insert(hubObjects, title)

    -- Linha Hitbox
    local hitboxText = Drawing.new("Text")
    hitboxText.Visible = true
    hitboxText.Text = "[8] Hitbox: DESLIGADO"
    hitboxText.Color = Color3.fromRGB(255, 100, 100)
    hitboxText.Size = 15
    hitboxText.Position = Vector2.new(25, 50)
    hitboxText.Center = false
    hitboxText.Font = 3
    table.insert(hubObjects, hitboxText)

    -- Linha Aimbot
    local aimbotText = Drawing.new("Text")
    aimbotText.Visible = true
    aimbotText.Text = "[9] Aimbot: DESLIGADO"
    aimbotText.Color = Color3.fromRGB(100, 100, 255)
    aimbotText.Size = 15
    aimbotText.Position = Vector2.new(25, 75)
    aimbotText.Center = false
    aimbotText.Font = 3
    table.insert(hubObjects, aimbotText)
    
    return hitboxText, aimbotText
end

local hubHitboxLabel, hubAimbotLabel = CreateHub()

-- ========== ATUALIZAR TEXTO DO HUB ==========
local function UpdateHub()
    if hubHitboxLabel then
        hubHitboxLabel.Text = hitboxEnabled and "[8] Hitbox: LIGADO" or "[8] Hitbox: DESLIGADO"
        hubHitboxLabel.Color = hitboxEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 100, 100)
    end
    if hubAimbotLabel then
        hubAimbotLabel.Text = aimbotEnabled and "[9] Aimbot: LIGADO" or "[9] Aimbot: DESLIGADO"
        hubAimbotLabel.Color = aimbotEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(100, 100, 255)
    end
end

-- ========== LIMPAR DESENHOS DO ESP ==========
local function ClearESP()
    for _, obj in pairs(espObjects) do
        pcall(function() obj:Remove() end)
    end
    espObjects = {}
end

-- ========== SISTEMA DE HITBOX (ESP) ==========
local function UpdateESP()
    ClearESP()
    if not hitboxEnabled then return end

    for _, player in pairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        local character = player.Character
        if not character then continue end

        local root = character:FindFirstChild("HumanoidRootPart")
        local head = character:FindFirstChild("Head")
        if not root or not head then continue end

        -- Pega a posição da cabeça e do pé (para calcular altura)
        local headPos, headOnScreen = Camera:WorldToViewportPoint(head.Position)
        local rootPos, rootOnScreen = Camera:WorldToViewportPoint(root.Position)
        
        if not headOnScreen and not rootOnScreen then continue end

        -- Calcula altura e largura da caixa
        local height = math.abs(headPos.Y - rootPos.Y) * 1.8
        local width = height * 0.6
        
        -- Desenha a Caixa (Hitbox)
        local box = Drawing.new("Square")
        box.Visible = true
        box.Filled = false
        box.Thickness = 2
        box.Color = ESP_COLOR
        box.Position = Vector2.new(headPos.X - (width / 2), headPos.Y - (height * 0.15))
        box.Size = Vector2.new(width, height)
        table.insert(espObjects, box)

        -- Desenha a Linha da Cabeça (um círculo/quadrado pequeno na cabeça)
        local headDot = Drawing.new("Square")
        headDot.Visible = true
        headDot.Filled = true
        headDot.Color = ESP_COLOR
        headDot.Size = Vector2.new(6, 6)
        headDot.Position = Vector2.new(headPos.X - 3, headPos.Y - 3)
        table.insert(espObjects, headDot)

        -- Desenha o nome do jogador (opcional)
        local nameTag = Drawing.new("Text")
        nameTag.Visible = true
        nameTag.Text = player.Name
        nameTag.Color = Color3.fromRGB(255, 255, 255)
        nameTag.Size = 12
        nameTag.Font = 3
        nameTag.Position = Vector2.new(headPos.X - (string.len(player.Name) * 3), headPos.Y - height - 15)
        nameTag.Center = false
        table.insert(espObjects, nameTag)
    end
end

-- ========== SISTEMA DE AIMBOT ==========
local function GetClosestPlayer()
    local mousePos = UserInputService:GetMouseLocation()
    local closestPlayer = nil
    local closestDist = AIMBOT_FOV

    for _, player in pairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        local character = player.Character
        if not character then continue end
        local head = character:FindFirstChild("Head")
        if not head then continue end

        local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
        if not onScreen then continue end

        local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
        if distance < closestDist then
            closestDist = distance
            closestPlayer = player
        end
    end
    return closestPlayer
end

local function RunAimbot()
    if not aimbotEnabled then return end
    local target = GetClosestPlayer()
    if not target then return end
    local head = target.Character and target.Character:FindFirstChild("Head")
    if not head then return end

    local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
    if not onScreen then return end

    -- Move o mouse para a cabeça do inimigo (Instantâneo ou Suave)
    -- Usando VirtualInputManager para compatibilidade com a maioria dos executors
    pcall(function()
        VirtualInput:SendMouseMoveEvent(screenPos.X, screenPos.Y, false)
    end)
end

-- ========== LOOP PRINCIPAL (RENDER) ==========
RunService.RenderStepped:Connect(function()
    -- Atualiza o ESP
    UpdateESP()
    
    -- Atualiza o Aimbot (se ativado)
    RunAimbot()
end)

-- ========== SISTEMA DE TECLAS (8 e 9) ==========
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end

    if input.KeyCode == Enum.KeyCode.Eight then
        hitboxEnabled = not hitboxEnabled
        if not hitboxEnabled then
            ClearESP() -- Limpa os desenhos ao desativar
        end
        UpdateHub()
    end

    if input.KeyCode == Enum.KeyCode.Nine then
        aimbotEnabled = not aimbotEnabled
        UpdateHub()
    end
end)

-- ========== LIMPEZA AO FECHAR (OPCIONAL) ==========
game:GetService("Players").LocalPlayer.CharacterAdded:Connect(function()
    -- Se o personagem morrer, não faz nada, mas o loop continua.
end)

-- Atualiza o Hub no início
UpdateHub()

print("✅ Script carregado! Tecla 8 = Hitbox | Tecla 9 = Aimbot")
