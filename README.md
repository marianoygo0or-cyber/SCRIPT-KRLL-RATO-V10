-- K R L L X - V18.21.1 (BLOCO 1/11)
local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

print("[KRLL X] Iniciando...")

local Conexoes = {}
local rodando = true

local function Conectar(ev, fn)
    local c = ev:Connect(fn)
    table.insert(Conexoes, c)
    return c
end

local function LimparConexoes()
    rodando = false
    for _, c in ipairs(Conexoes) do
        pcall(function() if c and typeof(c) == "RBXScriptConnection" then c:Disconnect() end end)
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"
sg.IgnoreGuiInset = true
sg.ResetOnSpawn = false
sg.DisplayOrder = 10
sg.Parent = pg

local function C(c, p, f)
    local o = Instance.new(c)
    for k, v in pairs(p) do o[k] = v end
    o.Parent = f
    return o
end

print("[KRLL X] ScreenGui criado")

local TC = Color3.fromRGB(58, 190, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local PANEL_GRAY = Color3.fromRGB(30, 30, 34)
local TAB_OFF = Color3.fromRGB(42, 42, 48)
local BOX_BG = Color3.fromRGB(45, 45, 50)
local WARNING_COLOR = Color3.fromRGB(255, 60, 60)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 10)

local exName = "Mobile"
pcall(function()
    local e = identifyexecutor()
    if type(e) == "string" and e ~= "" then exName = e end
end)

local mapName = game.Name
local gameId = game.PlaceId
local gameUniqueId = game.GameId

local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end

local function detectarCapitulo()
    local alvo = string.lower(mapName)
    if string.find(alvo, "podunk") or string.find(alvo, "pouso") then return 2 end
    if string.find(alvo, "rato") or string.find(alvo, "mickey") then return 1 end
    return 1
end
local CAPITULO_ATUAL = detectarCapitulo()
print("[KRLL X] Capítulo detectado: " .. CAPITULO_ATUAL)

local AI = "rbxthumb://type=Avatar&id=" .. lp.UserId .. "&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local BANNER_ID = nil
if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then
    BANNER_ID = "rbxthumb://type=Asset&id=" .. gameInfo.IconImageAssetId .. "&w=420&h=420"
else
    BANNER_ID = "rbxthumb://type=GameIcon&id=" .. gameUniqueId .. "&w=420&h=420"
end

local frames = 0
local lastTime = os.clock()
-- K R L L X - V18.21.1 (BLOCO 2/11)
-- CACHE DE PROMPTS
local cacheSearch = {}
local cacheItens = {}

local blacklistParent = {"door", "porte", "grille", "padlock", "cadenas", "lock", "chave", "key", "coffre"}

local function isParentBlacklistado(parent)
    if not parent then return false end
    local name = string.lower(parent.Name)
    for _, bl in ipairs(blacklistParent) do
        if string.find(name, bl) then return true end
    end
    return false
end

local function getPos(obj)
    if obj:IsA("BasePart") then return obj.Position end
    if obj:IsA("Model") then
        if obj.PrimaryPart then return obj.PrimaryPart.Position end
        local root = obj:FindFirstChild("Root") or obj:FindFirstChild("HumanoidRootPart")
        if root and root:IsA("BasePart") then return root.Position end
    end
    return nil
end

local function classificarPrompt(prompt)
    if not prompt:IsA("ProximityPrompt") or not prompt.Enabled or not prompt.Parent then return nil end
    local action = string.lower(prompt.ActionText or "")
    local object = string.lower(prompt.ObjectText or "")
    if string.find(action, "search") or string.find(action, "vasculh") or string.find(action, "procur") then return "search" end
    if string.find(action, "take") or string.find(action, "pegar") or string.find(action, "collect") then return "item" end
    if string.find(object, "gear") or string.find(object, "engrenagem") or string.find(object, "map") or string.find(object, "carte") then return "item" end
    return nil
end

local function fazerScanCompleto()
    local novosSearch = {}
    local novosItens = {}
    pcall(function()
        for _, obj in ipairs(workspace:GetDescendants()) do
            local tipo = classificarPrompt(obj)
            if tipo then
                local alvo = obj.Parent
                while alvo and alvo ~= workspace and not alvo:IsA("Model") and not alvo:IsA("BasePart") do
                    alvo = alvo.Parent
                end
                if alvo and alvo ~= workspace then
                    if tipo == "search" and not isParentBlacklistado(alvo) then
                        table.insert(novosSearch, alvo)
                    elseif tipo == "item" then
                        table.insert(novosItens, alvo)
                    end
                end
            end
        end
    end)
    cacheSearch = novosSearch
    cacheItens = novosItens
end

task.spawn(function()
    while rodando do
        fazerScanCompleto()
        task.wait(3)
    end
end)

local function teleportarProximo(cache, limiteDist)
    local char = lp.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return nil end
    local myPos = char.HumanoidRootPart.Position
    local melhor, melhorDist = nil, math.huge
    for _, alvo in ipairs(cache) do
        if alvo and alvo.Parent then
            local pos = getPos(alvo)
            if pos then
                local dist = (myPos - pos).Magnitude
                if dist < melhorDist and dist <= limiteDist then
                    melhorDist = dist
                    melhor = {obj = alvo, pos = pos}
                end
            end
        end
    end
    if melhor then
        char.HumanoidRootPart.CFrame = CFrame.new(melhor.pos + Vector3.new(0, 3, 0))
        return melhor, melhorDist
    end
    return nil
end

print("[KRLL X] Cache e funções criadas")
-- K R L L X - V18.21.1 (BLOCO 3/11)
-- AVISO DE PROXIMIDADE
local avisoProximidade = C("Frame", {Size = UDim2.new(0, 340, 0, 42), Position = UDim2.new(0.5, -170, 0, 70), BackgroundColor3 = WARNING_COLOR, BackgroundTransparency = 0.15, Visible = false, ZIndex = 9995}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, avisoProximidade)
C("UIStroke", {Color = Color3.fromRGB(255, 120, 120), Thickness = 2}, avisoProximidade)
local avisoTexto = C("TextLabel", {Size = UDim2.new(1, -20, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "⚠ ELE ESTA PERTO: -- studs", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 15, ZIndex = 9996}, avisoProximidade)

task.spawn(function()
    while rodando and avisoProximidade.Parent do
        if avisoProximidade.Visible then
            T:Create(avisoProximidade, TweenInfo.new(0.4, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.5}):Play()
            task.wait(0.4)
            if avisoProximidade.Visible then T:Create(avisoProximidade, TweenInfo.new(0.4, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.15}):Play() end
            task.wait(0.4)
        else
            task.wait(1)
        end
    end
end)

-- SPLASH
local ig = C("Frame", {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1, ZIndex = 10000}, sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size = UDim2.fromScale(1, 1), Position = UDim2.fromScale(0, 0), BackgroundColor3 = TC, BackgroundTransparency = 1, ZIndex = 10001, BorderSizePixel = 0}, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)})
    g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04)
local gBot = makeFullGlow(270, 0.04)
local lc = C("Frame", {Size = UDim2.fromOffset(450, 170), Position = UDim2.new(0.5, 0, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 10002}, ig)
local tvTitle = C("TextLabel", {Size = UDim2.new(1, 0, 0, 105), BackgroundTransparency = 1, Text = "KRLL X", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 95, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 10003}, lc)
local tvStroke = C("UIStroke", {Color = Color3.fromRGB(160, 235, 255), Thickness = 2, Transparency = 1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.42, TC), ColorSequenceKeypoint.new(0.50, Color3.fromRGB(230, 250, 255)), ColorSequenceKeypoint.new(0.58, TC), ColorSequenceKeypoint.new(1, TC)})
splashShine.Offset = Vector2.new(-1, 0)
splashShine.Parent = tvTitle
C("TextLabel", {Size = UDim2.new(1, 0, 0, 60), Position = UDim2.new(0, 0, 0, 95), BackgroundTransparency = 1, Text = "V18.21", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 55, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 10003}, lc)

-- FPS
local fpsBox = C("Frame", {Size = UDim2.fromOffset(115, 50), Position = UDim2.new(1, -130, 0, 10), BackgroundColor3 = DB, BackgroundTransparency = 0.3, ZIndex = 10000}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, fpsBox)
local fpsLabel = C("TextLabel", {Size = UDim2.new(1, -10, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "FPS: --\nPLAYERS: --", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 10001}, fpsBox)

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - fpsStart
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale
        local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X
        local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y
        local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end
        fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then fpsDrag = false end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames = frames + 1
    if os.clock() - lastTime >= 1 then
        fpsLabel.Text = "FPS: " .. frames .. "\nPLAYERS: " .. #P:GetPlayers()
        frames = 0; lastTime = os.clock()
    end
end)

print("[KRLL X] FPS e Splash criados")
-- K R L L X - V18.21.1 (BLOCO 4/11)
-- MENU BAR
local mb = C("Frame", {Size = UDim2.fromOffset(350, 16), Position = savedMbPos, BackgroundColor3 = DB, BackgroundTransparency = 0.4, Visible = false, ZIndex = 999, ClipsDescendants = true}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, mb)
local shine = C("Frame", {Size = UDim2.new(0, 50, 1, 0), Position = UDim2.new(-1, 0, 0, 0), BackgroundColor3 = Color3.fromRGB(200, 230, 255), BackgroundTransparency = 0.5, ZIndex = 998}, mb)
local shGrad = Instance.new("UIGradient")
shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1)})
shGrad.Parent = shine

task.spawn(function()
    while rodando and mb.Parent do
        shine.Position = UDim2.new(-1, 0, 0, 0)
        local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)})
        tw:Play(); tw.Completed:Wait(); task.wait(2.5)
    end
end)

C("TextLabel", {Size = UDim2.fromOffset(50, 16), Position = UDim2.fromOffset(15, 0), BackgroundTransparency = 1, Text = "V18.21", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 1000}, mb)
C("TextLabel", {Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "K R L L X", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 1000}, mb)
local mp = C("TextButton", {Size = UDim2.fromOffset(40, 16), Position = UDim2.new(1, -45, 0, 0), BackgroundTransparency = 1, Text = "≡", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 16, TextXAlignment = Enum.TextXAlignment.Center, TextYAlignment = Enum.TextYAlignment.Center, ZIndex = 1001}, mb)

local dM, sM, oM = false, nil, nil
Conectar(mb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local mouse = i.Position
        local mpPos = mp.AbsolutePosition
        local mpSize = mp.AbsoluteSize
        if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end
        dM = true; sM = i.Position; oM = mb.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if dM and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - sM
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local scaleX, scaleY = oM.X.Scale, oM.Y.Scale
        local absX = (vps.X * scaleX) + oM.X.Offset + delta.X
        local absY = (vps.Y * scaleY) + oM.Y.Offset + delta.Y
        local sizeX, sizeY = mb.AbsoluteSize.X, mb.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 36, vps.Y - sizeY) else absY = 36 end
        mb.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
        savedMbPos = mb.Position
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dM = false end
end)

print("[KRLL X] Menu Bar criada")
-- K R L L X - V18.21.1 (BLOCO 5/11)
-- PAINEL PRINCIPAL
local mf = C("Frame", {Size = UDim2.fromOffset(520, 310), Position = UDim2.new(.5, -260, .5, -155), BackgroundColor3 = PANEL_GRAY, BackgroundTransparency = 0.25, Visible = false, ClipsDescendants = true, ZIndex = 10}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 20)}, mf)

local tb = C("Frame", {Size = UDim2.new(1, 0, 0, 60), BackgroundTransparency = 1, ZIndex = 11}, mf)
C("Frame", {Size = UDim2.fromOffset(180, 2), Position = UDim2.new(0.5, 10, 0, 6), AnchorPoint = Vector2.new(0.5, 0), BackgroundColor3 = W, BorderSizePixel = 0, ZIndex = 13}, tb)

local panelPoke = nil
pcall(function()
    panelPoke = C("ImageLabel", {Size = UDim2.fromOffset(42, 42), Position = UDim2.fromOffset(15, 9), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 12}, tb)
end)

if panelPoke then
    task.spawn(function()
        local baseX, baseY = 15, 9
        local amplitude, speed = 3.2, 2.0
        local startT = os.clock()
        Conectar(R.RenderStepped, function()
            if not rodando or not panelPoke or not panelPoke.Parent then return end
            panelPoke.Position = UDim2.fromOffset(baseX, baseY + math.sin((os.clock() - startT) * speed) * amplitude)
        end)
    end)
end

local panelTitle = C("TextLabel", {Size = UDim2.fromOffset(200, 25), Position = UDim2.fromOffset(68, 16), BackgroundTransparency = 1, Text = "K R L L X", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 20, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, tb)
local titleGrad = Instance.new("UIGradient")
titleGrad.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.45, Color3.fromRGB(180, 240, 255)), ColorSequenceKeypoint.new(0.55, W), ColorSequenceKeypoint.new(1, TC)})
titleGrad.Offset = Vector2.new(-1, 0)
titleGrad.Parent = panelTitle

task.spawn(function()
    while rodando and panelTitle.Parent do
        titleGrad.Offset = Vector2.new(-1, 0)
        local tw = T:Create(titleGrad, TweenInfo.new(2.0, Enum.EasingStyle.Linear), {Offset = Vector2.new(1, 0)})
        tw:Play(); tw.Completed:Wait(); task.wait(1.5)
    end
end)

C("TextLabel", {Size = UDim2.fromOffset(250, 14), Position = UDim2.fromOffset(68, 38), BackgroundTransparency = 1, Text = "MAPA: " .. mapName .. " | CAP: " .. CAPITULO_ATUAL, TextColor3 = Color3.fromRGB(150, 150, 150), Font = Enum.Font.GothamMedium, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 12}, tb)

local mBtn = C("TextButton", {Size = UDim2.fromOffset(40, 40), Position = UDim2.new(1, -85, 0, 10), BackgroundTransparency = 1, Text = "-", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 30, ZIndex = 12}, tb)
local cBtn = C("TextButton", {Size = UDim2.fromOffset(40, 40), Position = UDim2.new(1, -40, 0, 10), BackgroundTransparency = 1, Text = "X", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 26, ZIndex = 12}, tb)

print("[KRLL X] Painel Principal criado")
-- K R L L X - V18.21.1 (BLOCO 6/11)
-- ABAS
local sb = C("Frame", {Size = UDim2.new(0, 135, 1, -80), Position = UDim2.fromOffset(15, 68), BackgroundColor3 = Color3.fromRGB(24, 24, 28), BackgroundTransparency = 0.35, ZIndex = 11}, mf)
C("UICorner", {CornerRadius = UDim.new(0, 16)}, sb)

local divHolder = C("Frame", {Size = UDim2.new(0, 6, 1, -80), Position = UDim2.fromOffset(151, 68), BackgroundTransparency = 1, ZIndex = 12}, mf)
C("Frame", {Size = UDim2.new(0, 4, 1, 0), Position = UDim2.new(0, 1, 0, 0), BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0, ZIndex = 12}, divHolder)
C("Frame", {Size = UDim2.new(0, 2, 1, 0), Position = UDim2.new(0, 2, 0, 0), BackgroundColor3 = W, BorderSizePixel = 0, ZIndex = 13}, divHolder)

local ca = C("Frame", {Size = UDim2.new(1, -173, 1, -80), Position = UDim2.fromOffset(158, 68), BackgroundColor3 = Color3.fromRGB(15, 15, 18), BackgroundTransparency = 0.45, ClipsDescendants = true, ZIndex = 11}, mf)
C("UICorner", {CornerRadius = UDim.new(0, 16)}, ca)

local tabs = {}
local tabIconObjs = {}
local tabIcons = {creditos = "rbxassetid://108257502910949", principal = "rbxassetid://73672364355291", esp = "rbxassetid://109715023501388", teleporte = "rbxassetid://112583377525392"}
local tabNames = {"creditos", "principal", "esp", "teleporte"}

local tabIndicator = C("Frame", {Size = UDim2.new(0, 3, 0, 24), Position = UDim2.new(1, -6, 0, 14), BackgroundColor3 = W, BorderSizePixel = 0, ZIndex = 15}, sb)
C("UICorner", {CornerRadius = UDim.new(0, 3)}, tabIndicator)

for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton", {Size = UDim2.new(1, -20, 0, 32), Position = UDim2.fromOffset(10, 10 + (i - 1) * 38), BackgroundColor3 = isActive and TC or TAB_OFF, Text = "         " .. key, TextColor3 = isActive and DB or W, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 13, TextXAlignment = Enum.TextXAlignment.Left}, sb)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, btn)
    if tabIcons[key] then
        pcall(function()
            local sz = isActive and 28 or 19
            tabIconObjs[i] = C("ImageLabel", {Size = UDim2.fromOffset(sz, sz), Position = UDim2.fromOffset(17, 16), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = tabIcons[key], ImageColor3 = W, ScaleType = Enum.ScaleType.Fit, ZIndex = 14}, btn)
        end)
    end
    tabs[i] = btn
end

local pages = {}
for i = 1, 4 do
    pages[i] = C("Frame", {Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Visible = (i == 1), ZIndex = 12}, ca)
end

local function ChangeTab(index)
    T:Create(tabIndicator, TweenInfo.new(0.28, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(1, -6, 0, 14 + (index - 1) * 38)}):Play()
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or TAB_OFF, TextColor3 = active and DB or W}):Play()
        if tabIconObjs[i] then
            T:Create(tabIconObjs[i], TweenInfo.new(0.4, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out), {Size = UDim2.fromOffset(active and 28 or 19, active and 28 or 19)}):Play()
        end
        pages[i].Visible = active
    end
end

for i, btn in ipairs(tabs) do
    Conectar(btn.MouseButton1Click, function() ChangeTab(i) end)
end

-- HELPERS
local aS = nil
Conectar(U.InputChanged, function(i)
    if aS and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local sx = math.clamp((i.Position.X - aS.b.AbsolutePosition.X) / aS.b.AbsoluteSize.X, 0, 1)
        aS.f.Size = UDim2.new(sx, 0, 1, 0)
        local v = math.floor(aS.m + (aS.x - aS.m) * sx)
        aS.l.Text = aS.t .. ": " .. v
        aS.c(v)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then aS = nil end
end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size = UDim2.new(1, -10, 0, 45), Position = UDim2.fromOffset(5, y), BackgroundTransparency = 1, ZIndex = 12}, p)
    C("TextLabel", {Size = UDim2.new(1, -50, 0, 18), Position = UDim2.fromOffset(0, 2), BackgroundTransparency = 1, Text = tKey, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    C("TextLabel", {Size = UDim2.new(1, -50, 0, 14), Position = UDim2.fromOffset(0, 20), BackgroundTransparency = 1, Text = dKey, TextColor3 = Color3.fromRGB(150, 150, 150), Font = Enum.Font.GothamMedium, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    local s = C("TextButton", {Size = UDim2.fromOffset(40, 20), Position = UDim2.new(1, -45, .5, -10), BackgroundColor3 = Color3.fromRGB(60, 60, 60), Text = "", ZIndex = 13}, f)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, s)
    local c = C("Frame", {Size = UDim2.fromOffset(16, 16), Position = UDim2.new(0, 2, .5, -8), BackgroundColor3 = W, ZIndex = 14}, s)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3 = TC; c.Position = UDim2.new(1, -18, .5, -8) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o = not o
        T:Create(s, TweenInfo.new(.2), {BackgroundColor3 = o and TC or Color3.fromRGB(60, 60, 60)}):Play()
        T:Create(c, TweenInfo.new(.2), {Position = o and UDim2.new(1, -18, .5, -8) or UDim2.new(0, 2, .5, -8)}):Play()
        cb(o)
    end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size = UDim2.new(1, -10, 0, 50), Position = UDim2.fromOffset(5, y), BackgroundTransparency = 1, ZIndex = 12}, p)
    local l = C("TextLabel", {Size = UDim2.new(1, 0, 0, 15), BackgroundTransparency = 1, Text = tKey .. ": " .. df, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    local b = C("Frame", {Size = UDim2.new(1, 0, 0, 12), Position = UDim2.fromOffset(0, 25), BackgroundColor3 = Color3.fromRGB(60, 60, 60), ZIndex = 13}, f)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, b)
    local fl = C("Frame", {Size = UDim2.new((df - mn) / (mx - mn), 0, 1, 0), BackgroundColor3 = TC, ZIndex = 14}, b)
    C("UICorner", {CornerRadius = UDim.new(1, 0)}, fl)
    Conectar(b.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            aS = {b = b, f = fl, l = l, m = mn, x = mx, t = tKey, c = cb}
            local sx = math.clamp((i.Position.X - b.AbsolutePosition.X) / b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = tKey .. ": " .. v
            cb(v)
        end
    end)
end

print("[KRLL X] Abas e Helpers criados")
-- K R L L X - V18.21.1 (BLOCO 7/11)
-- ABA 1: CRÉDITOS
local p0 = C("ScrollingFrame", {Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, ZIndex = 12, ScrollBarThickness = 4, ScrollBarImageColor3 = TC, CanvasSize = UDim2.new(0, 0, 0, 430)}, pages[1])
local avBox = C("Frame", {Size = UDim2.fromOffset(85, 85), Position = UDim2.fromOffset(15, 15), BackgroundColor3 = W, ZIndex = 13}, p0)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, avBox)
C("ImageLabel", {Size = UDim2.new(1, -4, 1, -4), Position = UDim2.fromOffset(2, 2), BackgroundTransparency = 1, Image = AI, ZIndex = 14}, avBox)

local crdBox = C("Frame", {Size = UDim2.new(1, -120, 0, 85), Position = UDim2.fromOffset(110, 15), BackgroundColor3 = BOX_BG, BackgroundTransparency = 0.2, ZIndex = 13}, p0)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, crdBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, 12), BackgroundTransparency = 1, Text = "CREDITOS", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 14, ZIndex = 14}, crdBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, 36), BackgroundTransparency = 1, Text = "criador: YGOR", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, crdBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 20), Position = UDim2.fromOffset(0, 56), BackgroundTransparency = 1, Text = "ajudante: Vinicius", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, crdBox)
C("Frame", {Size = UDim2.new(1, -30, 0, 2), Position = UDim2.new(0.5, 0, 1, -10), AnchorPoint = Vector2.new(0.5, 0), BackgroundColor3 = W, BorderSizePixel = 0, ZIndex = 15}, crdBox)

local mapContainer = C("Frame", {Size = UDim2.new(1, -30, 0, 185), Position = UDim2.fromOffset(15, 110), BackgroundColor3 = BOX_BG, BackgroundTransparency = 0.2, ZIndex = 13}, p0)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, mapContainer)
local mapPhotoBox = C("Frame", {Size = UDim2.new(1, -20, 0, 145), Position = UDim2.fromOffset(10, 10), BackgroundTransparency = 1, ClipsDescendants = true, ZIndex = 14}, mapContainer)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, mapPhotoBox)
local mapImg = C("ImageLabel", {Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Crop, ZIndex = 15}, mapPhotoBox)
mapImg.Image = BANNER_ID

C("TextLabel", {Size = UDim2.new(1, -20, 0, 22), Position = UDim2.fromOffset(10, 155), BackgroundTransparency = 1, Text = mapName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 14}, mapContainer)
C("TextLabel", {Size = UDim2.new(1, -20, 0, 18), Position = UDim2.fromOffset(10, 175), BackgroundTransparency = 1, Text = "Capitulo: " .. CAPITULO_ATUAL .. " | Jogadores: " .. #P:GetPlayers(), TextColor3 = TC, Font = Enum.Font.GothamMedium, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, mapContainer)

local tmpBox = C("Frame", {Size = UDim2.new(1, -30, 0, 70), Position = UDim2.fromOffset(15, 305), BackgroundColor3 = BOX_BG, BackgroundTransparency = 0.2, ZIndex = 13}, p0)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, tmpBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 18), Position = UDim2.fromOffset(0, 6), BackgroundTransparency = 1, Text = "TEMPO DE CRIACAO", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 11, ZIndex = 14}, tmpBox)
C("TextLabel", {Size = UDim2.new(1, -16, 0, 38), Position = UDim2.fromOffset(8, 24), BackgroundTransparency = 1, Text = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 9, TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, tmpBox)

print("[KRLL X] Créditos criados")
-- K R L L X - V18.21.1 (BLOCO 8/11)
-- ABA 2: PRINCIPAL
local p1 = pages[2]
local sc1 = C("ScrollingFrame", {Size = UDim2.new(1, -10, 1, -10), Position = UDim2.fromOffset(5, 5), BackgroundTransparency = 1, ScrollBarThickness = 4, ScrollBarImageColor3 = TC, CanvasSize = UDim2.fromOffset(0, 350)}, p1)

local velocidadeAtual = 16
local loopVelocidade = nil
local velocidadeAtiva = false

local function iniciarLoopVelocidade()
    if loopVelocidade then task.cancel(loopVelocidade) end
    loopVelocidade = task.spawn(function()
        while rodando and velocidadeAtiva do
            local char = lp.Character
            if char then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum and hum.WalkSpeed ~= velocidadeAtual then hum.WalkSpeed = velocidadeAtual end
            end
            task.wait(0.3)
        end
    end)
end

Csl(sc1, "Velocidade", 10, 16, 150, 16, function(v)
    velocidadeAtual = v
    velocidadeAtiva = true
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = v end
    end
    iniciarLoopVelocidade()
end)

Csl(sc1, "Pulo", 65, 50, 150, 50, function(v)
    local char = lp.Character
    if char and char:FindFirstChild("Humanoid") then
        char.Humanoid.UseJumpPower = true
        char.Humanoid.JumpPower = v
    end
end)

local avisoAtivo = true
Ctg(sc1, "AVISO MONSTRO", "Avisa quando Mickey/Minnie esta perto", 120, function(v)
    avisoAtivo = v
    if not v then avisoProximidade.Visible = false end
end, true)

-- FULLBRIGHT COM RESTORE
local estadoOriginalLighting = nil

Ctg(sc1, "FULLBRIGHT", "Iluminacao total (restaura ao desligar)", 170, function(v)
    if v then
        if not estadoOriginalLighting then
            estadoOriginalLighting = {
                Brightness = Lighting.Brightness,
                ClockTime = Lighting.ClockTime,
                Ambient = Lighting.Ambient,
                OutdoorAmbient = Lighting.OutdoorAmbient,
                FogEnd = Lighting.FogEnd,
                FogStart = Lighting.FogStart,
                FogColor = Lighting.FogColor,
                GlobalShadows = Lighting.GlobalShadows,
            }
        end
        Lighting.Brightness = 3
        Lighting.ClockTime = 12
        Lighting.Ambient = Color3.fromRGB(255, 255, 255)
        Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)
        Lighting.FogEnd = 10000
        Lighting.FogStart = 0
        Lighting.FogColor = Color3.fromRGB(255, 255, 255)
        Lighting.GlobalShadows = false
    else
        if estadoOriginalLighting then
            Lighting.Brightness = estadoOriginalLighting.Brightness
            Lighting.ClockTime = estadoOriginalLighting.ClockTime
            Lighting.Ambient = estadoOriginalLighting.Ambient
            Lighting.OutdoorAmbient = estadoOriginalLighting.OutdoorAmbient
            Lighting.FogEnd = estadoOriginalLighting.FogEnd
            Lighting.FogStart = estadoOriginalLighting.FogStart
            Lighting.FogColor = estadoOriginalLighting.FogColor
            Lighting.GlobalShadows = estadoOriginalLighting.GlobalShadows
            estadoOriginalLighting = nil
        end
    end
end, false)

-- ANTI-LAG COM RESTORE
local estadoOriginalEfeitos = nil

Ctg(sc1, "ANTI-LAG", "Remove particulas e efeitos (restaura ao desligar)", 220, function(v)
    if v then
        if not estadoOriginalEfeitos then
            estadoOriginalEfeitos = {GlobalShadows = Lighting.GlobalShadows, particles = {}, lights = {}}
            for _, obj in ipairs(workspace:GetDescendants()) do
                if obj:IsA("ParticleEmitter") then
                    estadoOriginalEfeitos.particles[obj] = obj.Enabled
                elseif obj:IsA("SpotLight") or obj:IsA("PointLight") or obj:IsA("SurfaceLight") then
                    estadoOriginalEfeitos.lights[obj] = obj.Enabled
                end
            end
        end
        for obj, _ in pairs(estadoOriginalEfeitos.particles) do
            if obj and obj.Parent then obj.Enabled = false end
        end
        for obj, _ in pairs(estadoOriginalEfeitos.lights) do
            if obj and obj.Parent then obj.Enabled = false end
        end
        Lighting.GlobalShadows = false
    else
        if estadoOriginalEfeitos then
            Lighting.GlobalShadows = estadoOriginalEfeitos.GlobalShadows
            for obj, estado in pairs(estadoOriginalEfeitos.particles) do
                if obj and obj.Parent then obj.Enabled = estado end
            end
            for obj, estado in pairs(estadoOriginalEfeitos.lights) do
                if obj and obj.Parent then obj.Enabled = estado end
            end
            estadoOriginalEfeitos = nil
        end
    end
end, false)

print("[KRLL X] Aba Principal criada")
-- K R L L X - V18.21.1 (BLOCO 9/11)
-- ABA 3: ESP
local p2 = pages[3]
local sc2 = C("ScrollingFrame", {Size = UDim2.new(1, -10, 1, -10), Position = UDim2.fromOffset(5, 5), BackgroundTransparency = 1, ScrollBarThickness = 0, CanvasSize = UDim2.fromOffset(0, 250)}, p2)

local espMonstroEnabled = false
local espPlayerEnabled = false

local espGui = Instance.new("ScreenGui")
espGui.Name = "KRLLX_ESP_" .. math.random(1000, 9999)
espGui.ResetOnSpawn = false
espGui.IgnoreGuiInset = true
espGui.DisplayOrder = 8
espGui.Parent = pg

local alvosMonstros = {}
local alvosPlayers = {}

local function criarLabelESP(cor, tam)
    local label = Instance.new("TextLabel")
    label.BackgroundTransparency = 1
    label.TextStrokeTransparency = 0.3
    label.TextStrokeColor3 = Color3.new(0, 0, 0)
    label.Font = Enum.Font.GothamBold
    label.TextSize = tam or 14
    label.TextColor3 = cor
    label.Size = UDim2.fromOffset(180, 20)
    label.AnchorPoint = Vector2.new(0.5, 0.5)
    label.Visible = false
    label.ZIndex = 110
    label.Parent = espGui
    return label
end

local function scanMonstrosESP()
    for _, nome in ipairs({"Mickey", "Minnie"}) do
        local m = workspace:FindFirstChild(nome)
        if m and m:IsA("Model") and m.Parent == workspace and not alvosMonstros[m] then
            local cor = (nome == "Minnie") and Color3.fromRGB(255, 100, 150) or Color3.fromRGB(255, 80, 80)
            alvosMonstros[m] = {label = criarLabelESP(cor, 15), visivel = true}
        end
    end
end

local function scanPlayersESP()
    for _, player in ipairs(P:GetPlayers()) do
        if player ~= lp and player.Character and not alvosPlayers[player] then
            alvosPlayers[player] = {label = criarLabelESP(Color3.fromRGB(100, 200, 255), 14)}
        end
    end
end

local function limparAlvosMonstros()
    for _, d in pairs(alvosMonstros) do
        if d.label then pcall(function() d.label:Destroy() end) end
    end
    alvosMonstros = {}
end

local function limparAlvosPlayers()
    for _, d in pairs(alvosPlayers) do
        if d.label then pcall(function() d.label:Destroy() end) end
    end
    alvosPlayers = {}
end

P.PlayerRemoving:Connect(function(player)
    if alvosPlayers[player] then
        if alvosPlayers[player].label then pcall(function() alvosPlayers[player].label:Destroy() end) end
        alvosPlayers[player] = nil
    end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    local myChar = lp.Character
    local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    local myPos = myHRP.Position

    for model, dados in pairs(alvosMonstros) do
        if not model.Parent then
            pcall(function() dados.label:Destroy() end)
            alvosMonstros[model] = nil
        else
            local pos = getPos(model)
            if pos then
                dados.visivel = pos.Y >= -20
                if espMonstroEnabled and dados.visivel then
                    local screenPos, onScreen = Camera:WorldToScreenPoint(pos)
                    if onScreen then
                        dados.label.Text = model.Name .. " [" .. math.floor((myPos - pos).Magnitude) .. "m]"
                        dados.label.Position = UDim2.fromOffset(screenPos.X, screenPos.Y)
                        dados.label.Visible = true
                    else
                        dados.label.Visible = false
                    end
                else
                    dados.label.Visible = false
                end
            else
                dados.label.Visible = false
            end
        end
    end

    for player, dados in pairs(alvosPlayers) do
        local char = player.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if hrp and espPlayerEnabled then
            local screenPos, onScreen = Camera:WorldToScreenPoint(hrp.Position)
            if onScreen then
                dados.label.Text = player.Name .. " [" .. math.floor((myPos - hrp.Position).Magnitude) .. "m]"
                dados.label.Position = UDim2.fromOffset(screenPos.X, screenPos.Y)
                dados.label.Visible = true
            else
                dados.label.Visible = false
            end
        else
            dados.label.Visible = false
        end
    end

    if avisoAtivo then
        local menor = math.huge
        for model, dados in pairs(alvosMonstros) do
            if dados.visivel and model.Parent then
                local pos = getPos(model)
                if pos then
                    local d = (myPos - pos).Magnitude
                    if d < menor then menor = d end
                end
            end
        end
        if menor < 50 then
            avisoTexto.Text = "⚠ ELE ESTA PERTO: " .. math.floor(menor) .. " studs"
            avisoProximidade.Visible = true
        else
            avisoProximidade.Visible = false
        end
    end
end)

Ctg(sc2, "ESP MICKEY/MINNIE", "Marca os ratos (some se cair)", 10, function(v) espMonstroEnabled = v; if v then scanMonstrosESP() else limparAlvosMonstros() end end, false)
Ctg(sc2, "ESP PLAYERS", "Marca jogadores", 60, function(v) espPlayerEnabled = v; if v then scanPlayersESP() else limparAlvosPlayers() end end, false)

task.spawn(function()
    task.wait(2)
    if rodando then
        scanMonstrosESP()
        scanPlayersESP()
    end
end)

print("[KRLL X] ESP criado")
-- K R L L X - V18.21.1 (BLOCO 10/11)
-- ABA 4: TELEPORTE (Portão só no Capítulo 2)
local p3 = pages[4]
-- ✅ CanvasSize aumentado para 550
local sc3 = C("ScrollingFrame", {Size = UDim2.new(1, -10, 1, -10), Position = UDim2.fromOffset(5, 5), BackgroundTransparency = 1, ScrollBarThickness = 4, ScrollBarImageColor3 = TC, CanvasSize = UDim2.fromOffset(0, 550)}, p3)

C("TextLabel", {Size = UDim2.new(1, -20, 0, 20), Position = UDim2.fromOffset(10, 5), BackgroundTransparency = 1, Text = "PAINÉIS FIXOS NA TELA", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, sc3)

local tpPortaoGui, tpPortaoFrame = nil, nil
local tpVasculharGui, tpVasculharFrame = nil, nil
local tpItemGui, tpItemFrame = nil, nil
local tpTradicionalGui, tpTradicionalFrame = nil, nil

local temPortao = (CAPITULO_ATUAL == 2)
print("[KRLL X] Capítulo " .. CAPITULO_ATUAL .. " - Portão disponível: " .. tostring(temPortao))

local paineisAtivos = {portao = false, vasculhar = false, itens = false, tradicional = false}

local function criarPainelPortao()
    local gui = Instance.new("ScreenGui")
    gui.Name = "KRLLX_PORTAO_" .. math.random(1000, 9999)
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 7
    gui.Parent = pg
    local frame = C("Frame", {Size = UDim2.fromOffset(180, 50), Position = UDim2.fromOffset(10, 10), BackgroundColor3 = TC, BackgroundTransparency = 0.15, ZIndex = 110}, gui)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, frame)
    local btn = C("TextButton", {Size = UDim2.new(1, -10, 1, -10), Position = UDim2.fromOffset(5, 5), BackgroundColor3 = Color3.fromRGB(100, 220, 255), Text = "TP PORTÃO", TextColor3 = DB, Font = Enum.Font.GothamBlack, TextSize = 13, ZIndex = 111}, frame)
    C("UICorner", {CornerRadius = UDim.new(0, 6)}, btn)
    Conectar(btn.MouseButton1Click, function()
        local char = lp.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char.HumanoidRootPart.CFrame = CFrame.new(49.206321716308594, 62.699989318847656, 38.452110290527344)
        end
    end)
    tpPortaoGui = gui
    tpPortaoFrame = frame
end

local function criarPainelVasculhar()
    local gui = Instance.new("ScreenGui")
    gui.Name = "KRLLX_VASC_" .. math.random(1000, 9999)
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 7
    gui.Parent = pg
    local frame = C("Frame", {Size = UDim2.fromOffset(180, 100), Position = UDim2.fromOffset(10, 70), BackgroundColor3 = Color3.fromRGB(255, 200, 50), BackgroundTransparency = 0.15, ZIndex = 110}, gui)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, frame)
    local btn = C("TextButton", {Size = UDim2.new(1, -10, 0, 36), Position = UDim2.fromOffset(5, 5), BackgroundColor3 = Color3.fromRGB(255, 220, 100), Text = "VASCULHAR PROXIMO", TextColor3 = DB, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 111}, frame)
    C("UICorner", {CornerRadius = UDim.new(0, 6)}, btn)
    local status = C("TextLabel", {Size = UDim2.new(1, -10, 0, 18), Position = UDim2.fromOffset(5, 45), BackgroundTransparency = 1, Text = "Buscando...", TextColor3 = Color3.fromRGB(100, 100, 100), Font = Enum.Font.GothamBold, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 111}, frame)
    Conectar(btn.MouseButton1Click, function()
        local alvo, dist = teleportarProximo(cacheSearch, 300)
        if alvo then
            status.Text = "✓ " .. alvo.obj.Name .. " (" .. math.floor(dist) .. "m)"
            status.TextColor3 = Color3.fromRGB(50, 150, 50)
        else
            status.Text = "✗ Nenhum proximo (300m)"
            status.TextColor3 = Color3.fromRGB(200, 50, 50)
        end
    end)
    tpVasculharGui = gui
    tpVasculharFrame = frame
end

local function criarPainelItens()
    local gui = Instance.new("ScreenGui")
    gui.Name = "KRLLX_ITEM_" .. math.random(1000, 9999)
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 7
    gui.Parent = pg
    local frame = C("Frame", {Size = UDim2.fromOffset(180, 100), Position = UDim2.fromOffset(10, 180), BackgroundColor3 = Color3.fromRGB(150, 255, 150), BackgroundTransparency = 0.15, ZIndex = 110}, gui)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, frame)
    local btn = C("TextButton", {Size = UDim2.new(1, -10, 0, 36), Position = UDim2.fromOffset(5, 5), BackgroundColor3 = Color3.fromRGB(180, 255, 180), Text = "PEGAR ITEM PROXIMO", TextColor3 = DB, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 111}, frame)
    C("UICorner", {CornerRadius = UDim.new(0, 6)}, btn)
    local status = C("TextLabel", {Size = UDim2.new(1, -10, 0, 18), Position = UDim2.fromOffset(5, 45), BackgroundTransparency = 1, Text = "Buscando...", TextColor3 = Color3.fromRGB(100, 100, 100), Font = Enum.Font.GothamBold, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 111}, frame)
    Conectar(btn.MouseButton1Click, function()
        local alvo, dist = teleportarProximo(cacheItens, 500)
        if alvo then
            status.Text = "✓ " .. alvo.obj.Name .. " (" .. math.floor(dist) .. "m)"
            status.TextColor3 = Color3.fromRGB(50, 150, 50)
        else
            status.Text = "✗ Nenhum item proximo (500m)"
            status.TextColor3 = Color3.fromRGB(200, 50, 50)
        end
    end)
    tpItemGui = gui
    tpItemFrame = frame
end

print("[KRLL X] Funções de painéis criadas")
-- K R L L X - V18.21.1 (BLOCO 11/11)
local function criarPainelTradicional()
    local gui = Instance.new("ScreenGui")
    gui.Name = "KRLLX_TRAD_" .. math.random(1000, 9999)
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 7
    gui.Parent = pg
    local frame = C("Frame", {Size = UDim2.fromOffset(180, 130), Position = UDim2.fromOffset(10, 290), BackgroundColor3 = Color3.fromRGB(180, 180, 180), BackgroundTransparency = 0.15, ZIndex = 110}, gui)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, frame)
    local btnSalvar = C("TextButton", {Size = UDim2.new(1, -10, 0, 32), Position = UDim2.fromOffset(5, 5), BackgroundColor3 = Color3.fromRGB(200, 200, 200), Text = "Salvar (F5)", TextColor3 = DB, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 111}, frame)
    C("UICorner", {CornerRadius = UDim.new(0, 6)}, btnSalvar)
    local btnTP = C("TextButton", {Size = UDim2.new(1, -10, 0, 32), Position = UDim2.fromOffset(5, 41), BackgroundColor3 = Color3.fromRGB(200, 200, 200), Text = "Teleportar (F6)", TextColor3 = DB, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 111}, frame)
    C("UICorner", {CornerRadius = UDim.new(0, 6)}, btnTP)
    local status = C("TextLabel", {Size = UDim2.new(1, -10, 0, 18), Position = UDim2.fromOffset(5, 77), BackgroundTransparency = 1, Text = "Salve uma posicao primeiro", TextColor3 = Color3.fromRGB(100, 100, 100), Font = Enum.Font.GothamBold, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 111}, frame)
    local savedPos = nil
    Conectar(btnSalvar.MouseButton1Click, function()
        local char = lp.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            savedPos = char.HumanoidRootPart.CFrame
            status.Text = "✓ Posicao salva!"
            status.TextColor3 = Color3.fromRGB(50, 150, 50)
        end
    end)
    Conectar(btnTP.MouseButton1Click, function()
        if savedPos then
            local char = lp.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                char.HumanoidRootPart.CFrame = savedPos
                status.Text = "✓ Teleportado!"
                status.TextColor3 = Color3.fromRGB(50, 100, 200)
            end
        else
            status.Text = "✗ Salve uma posicao primeiro"
            status.TextColor3 = Color3.fromRGB(200, 50, 50)
        end
    end)
    Conectar(U.InputBegan, function(input)
        if not rodando then return end
        if input.KeyCode == Enum.KeyCode.F5 then
            local char = lp.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                savedPos = char.HumanoidRootPart.CFrame
                status.Text = "✓ Posicao salva (F5)"
                status.TextColor3 = Color3.fromRGB(50, 150, 50)
            end
        elseif input.KeyCode == Enum.KeyCode.F6 then
            if savedPos then
                local char = lp.Character
                if char and char:FindFirstChild("HumanoidRootPart") then
                    char.HumanoidRootPart.CFrame = savedPos
                    status.Text = "✓ Teleportado (F6)"
                    status.TextColor3 = Color3.fromRGB(50, 100, 200)
                end
            end
        end
    end)
    tpTradicionalGui = gui
    tpTradicionalFrame = frame
end

local function recriarPaineisSeNecessario()
    if paineisAtivos.portao and not tpPortaoFrame then criarPainelPortao() end
    if paineisAtivos.vasculhar and not tpVasculharFrame then criarPainelVasculhar() end
    if paineisAtivos.itens and not tpItemFrame then criarPainelItens() end
    if paineisAtivos.tradicional and not tpTradicionalFrame then criarPainelTradicional() end
end

lp.CharacterAdded:Connect(function()
    task.wait(1)
    if rodando then recriarPaineisSeNecessario() end
end)

-- ✅ TOGGLES DINÂMICOS (Portão só no Cap 2)
local yAtual = 28

if temPortao then
    Ctg(sc3, "TP PORTÃO", "Painel fixo azul (canto superior)", yAtual, function(v)
        paineisAtivos.portao = v
        if v then recriarPaineisSeNecessario(); if tpPortaoFrame then tpPortaoFrame.Visible = true end
        else if tpPortaoFrame then tpPortaoFrame.Visible = false end end
    end, false)
    yAtual = yAtual + 55
end

Ctg(sc3, "TP VASCULHAR", "Painel fixo amarelo", yAtual, function(v)
    paineisAtivos.vasculhar = v
    if v then recriarPaineisSeNecessario(); if tpVasculharFrame then tpVasculharFrame.Visible = true end
    else if tpVasculharFrame then tpVasculharFrame.Visible = false end end
end, false)
yAtual = yAtual + 55

Ctg(sc3, "TP ITENS", "Painel fixo verde", yAtual, function(v)
    paineisAtivos.itens = v
    if v then recriarPaineisSeNecessario(); if tpItemFrame then tpItemFrame.Visible = true end
    else if tpItemFrame then tpItemFrame.Visible = false end end
end, false)
yAtual = yAtual + 55

Ctg(sc3, "TP TRADICIONAL", "Painel fixo cinza (F5/F6)", yAtual, function(v)
    paineisAtivos.tradicional = v
    if v then recriarPaineisSeNecessario(); if tpTradicionalFrame then tpTradicionalFrame.Visible = true end
    else if tpTradicionalFrame then tpTradicionalFrame.Visible = false end end
end, false)

-- ✅ BOTÃO RE-ESCANEAR com espaçamento correto
local btnReScan = C("TextButton", {Size = UDim2.new(1, -20, 0, 30), Position = UDim2.fromOffset(10, yAtual + 30), BackgroundColor3 = Color3.fromRGB(60, 60, 60), Text = "RE-ESCANEAR", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 11, ZIndex = 12}, sc3)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, btnReScan)
Conectar(btnReScan.MouseButton1Click, function()
    fazerScanCompleto()
    btnReScan.Text = "✓ " .. #cacheSearch .. " vasculhar | " .. #cacheItens .. " itens"
    task.delay(2, function() if btnReScan and btnReScan.Parent then btnReScan.Text = "RE-ESCANEAR" end end)
end)

print("[KRLL X] Teleporte criado (Portão: " .. tostring(temPortao) .. ")")

-- LÓGICA GERAL
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {BackgroundTransparency = 1, Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)}):Play()
        task.delay(0.35, function() if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end end)
        mf.Visible = true
        mf.Position = UDim2.new(0.5, -260, 1.2, 0)
        mf.BackgroundTransparency = 0.25
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -260, 0.5, -155)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -260, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            if mb and mb.Parent then
                mb.Visible = true
                mb.BackgroundTransparency = 1
                mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
                T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = savedMbPos, BackgroundTransparency = 0.4}):Play()
            end
        end)
    end
end

Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR
local dr, ds2, dp = false, nil, nil
Conectar(tb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = i.Position
        if pos.X > mBtn.AbsolutePosition.X then return end
        dr = true; ds2 = i.Position; dp = Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
    end
end)
Conectar(U.InputChanged, function(i)
    if dr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local newX = dp.X + (i.Position.X - ds2.X)
        local newY = dp.Y + (i.Position.Y - ds2.Y)
        local sizeX, sizeY = mf.AbsoluteSize.X, mf.AbsoluteSize.Y
        newX = math.clamp(newX, 0, math.max(0, vps.X - sizeX))
        newY = math.clamp(newY, 0, math.max(0, vps.Y - sizeY))
        mf.Position = UDim2.fromOffset(newX, newY)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dr = false end
end)

-- FECHAR
local cG2 = C("Frame", {Size = UDim2.fromOffset(300, 180), Position = UDim2.new(.5, -150, .5, -90), BackgroundColor3 = DB, BackgroundTransparency = 0.1, Visible = false, ZIndex = 10000}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 16)}, cG2)
C("UIStroke", {Color = TC, Thickness = 1.5}, cG2)
C("TextLabel", {Size = UDim2.new(1, -20, 0, 60), Position = UDim2.fromOffset(10, 10), BackgroundTransparency = 1, Text = "FECHAR O K R L L X?", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 15, TextWrapped = true, ZIndex = 10001, TextXAlignment = Enum.TextXAlignment.Center}, cG2)
local yB = C("TextButton", {Size = UDim2.fromOffset(110, 35), Position = UDim2.new(0, 20, 1, -50), BackgroundTransparency = 1, Text = "SIM", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 16, ZIndex = 10001}, cG2)
local nB = C("TextButton", {Size = UDim2.fromOffset(110, 35), Position = UDim2.new(1, -130, 1, -50), BackgroundTransparency = 1, Text = "NAO", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 16, ZIndex = 10001}, cG2)

Conectar(cBtn.MouseButton1Click, function()
    cG2.Visible = true
    cG2.Position = UDim2.new(0.5, -150, 1.2, 0)
    T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -150, 0.5, -90)}):Play()
end)
Conectar(nB.MouseButton1Click, function()
    local cT = T:Create(cG2, TweenInfo.new(0.2), {Position = UDim2.new(0.5, -150, 1.2, 0)})
    cT:Play()
    cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible = false end end)
end)
Conectar(yB.MouseButton1Click, function()
    if estadoOriginalLighting then
        Lighting.Brightness = estadoOriginalLighting.Brightness
        Lighting.ClockTime = estadoOriginalLighting.ClockTime
        Lighting.Ambient = estadoOriginalLighting.Ambient
        Lighting.OutdoorAmbient = estadoOriginalLighting.OutdoorAmbient
        Lighting.FogEnd = estadoOriginalLighting.FogEnd
        Lighting.FogStart = estadoOriginalLighting.FogStart
        Lighting.FogColor = estadoOriginalLighting.FogColor
        Lighting.GlobalShadows = estadoOriginalLighting.GlobalShadows
    end
    if estadoOriginalEfeitos then
        Lighting.GlobalShadows = estadoOriginalEfeitos.GlobalShadows
        for obj, estado in pairs(estadoOriginalEfeitos.particles) do
            if obj and obj.Parent then obj.Enabled = estado end
        end
        for obj, estado in pairs(estadoOriginalEfeitos.lights) do
            if obj and obj.Parent then obj.Enabled = estado end
        end
    end
    limparAlvosMonstros()
    limparAlvosPlayers()
    if espGui then pcall(function() espGui:Destroy() end) end
    if tpPortaoGui then tpPortaoGui:Destroy() end
    if tpVasculharGui then tpVasculharGui:Destroy() end
    if tpItemGui then tpItemGui:Destroy() end
    if tpTradicionalGui then tpTradicionalGui:Destroy() end
    LimparConexoes()
    if sg and sg.Parent then sg:Destroy() end
end)

print("[KRLL X] Interface completa!")

-- SPLASH ANIMADO
task.delay(25, function() pcall(function() if ig and ig.Parent then ig:Destroy() end end) end)

task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency = 0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
        task.wait(2.0)

        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
                task.wait(1.5)
            end
        end)

        T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)}):Play()
        task.wait(1.2)

        T:Create(splashShine, TweenInfo.new(0.9, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Offset = Vector2.new(1, 0)}):Play()
        T:Create(tvStroke, TweenInfo.new(0.3, Enum.EasingStyle.Sine), {Transparency = 0, Thickness = 5}):Play()
        T:Create(tvTitle, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize = 105}):Play()

        task.delay(0.35, function()
            if tvStroke and tvStroke.Parent then T:Create(tvStroke, TweenInfo.new(0.8, Enum.EasingStyle.Sine), {Transparency = 1, Thickness = 2}):Play() end
            if tvTitle and tvTitle.Parent then T:Create(tvTitle, TweenInfo.new(0.5, Enum.EasingStyle.Sine), {TextSize = 95}):Play() end
        end)

        task.wait(1.1)

        T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.25, 0, 0.5, 0)}):Play()
        task.wait(1.0)

        pcall(function()
            local pokeImg = C("ImageLabel", {Size = UDim2.fromOffset(360, 360), Position = UDim2.new(0.85, 0, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.85, 0, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.85, 0, 1.5, 0)}):Play()
            task.wait(1)
            if pokeImg and pokeImg.Parent then pokeImg:Destroy() end
        end)

        T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)}):Play()
        task.wait(1.0)

        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency = 1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency = 1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency = 1}):Play()
        T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, 0, -0.5, 0)}):Play()
        task.wait(1.2)
        if ig and ig.Parent then ig:Destroy() end
    end)

    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if mf and mf.Parent and not mf.Visible then TUI() end
end)

print("[KRLL X] Script carregado com sucesso!")
