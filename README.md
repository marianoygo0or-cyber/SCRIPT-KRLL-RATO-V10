 -- K R L L X - V18.08 (BLOCO 1/5)
local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

local Conexoes = {}
local rodando = true

local function Conectar(evento, funcao)
    local conn = evento:Connect(funcao)
    table.insert(Conexoes, conn)
    return conn
end

local function LimparConexoes()
    rodando = false
    for _, conn in ipairs(Conexoes) do
        pcall(function()
            if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end
        end)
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

local TC = Color3.fromRGB(58, 190, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local PANEL_GRAY = Color3.fromRGB(30, 30, 34)
local TAB_OFF = Color3.fromRGB(42, 42, 48)
local BOX_BG = Color3.fromRGB(45, 45, 50)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 10)

local exName = "Mobile"
pcall(function()
    local executor = identifyexecutor()
    if type(executor) == "string" and executor ~= "" then exName = executor end
end)

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end

local pcallSuccess, gameInfo = pcall(function()
    return MarketplaceService:GetProductInfo(gameId)
end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then
    mapName = gameInfo.Name
end

local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local Lang = "pt"
local LangFile = "KRLLX_LANG.txt"
pcall(function() if isfile and isfile(LangFile) then Lang = readfile(LangFile) end end)

local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", teleporte = "TELEPORTE", config = "CONFIG",
        vel = "Velocidade", pulo = "Pulo", inf_jump = "PULO INFINITO", inf_jump_d = "Pula no ar infinitamente",
        fly = "FLY", fly_d = "Voe livremente pelo mapa",
        fullbright = "FULLBRIGHT", fullbright_d = "Iluminacao total",
        esp_rato = "ESP RATO", esp_rato_d = "Marca o monstro (seguro)",
        esp_player = "ESP PLAYERS", esp_player_d = "Marca jogadores (seguro)",
        ativar_tp = "ATIVAR BOTOES TP", tp_desc = "Ative para mostrar botoes de teleporte (F5/F6).",
        btn_salvar = "Salvar Posicao", btn_tp = "Teleportar",
        tp_salvo = "Posicao salva!", tp_tp = "Teleportado!", tp_erro = "Salve uma posicao primeiro",
        tp_salvo_f5 = "Posicao salva (F5)", tp_tp_f6 = "Teleportado (F6)",
        config_titulo = "CONFIGURACOES", config_idioma = "IDIOMA DO SCRIPT", config_idioma_desc = "Escolha o idioma da interface",
        config_info = "INFORMACOES", config_executor = "Executor", config_jogador = "Jogador", config_mapa = "Mapa",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando..."
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT", config = "CONFIG",
        vel = "Speed", pulo = "Jump", inf_jump = "INFINITE JUMP", inf_jump_d = "Jump infinitely in the air",
        fly = "FLY", fly_d = "Fly freely around the map",
        fullbright = "FULLBRIGHT", fullbright_d = "Full lighting",
        esp_rato = "RAT ESP", esp_rato_d = "Highlight monster (safe)",
        esp_player = "PLAYER ESP", esp_player_d = "Highlight players (safe)",
        ativar_tp = "ENABLE TP BUTTONS", tp_desc = "Enable to show teleport buttons (F5/F6).",
        btn_salvar = "Save Position", btn_tp = "Teleport",
        tp_salvo = "Position saved!", tp_tp = "Teleported!", tp_erro = "Save a position first",
        tp_salvo_f5 = "Position saved (F5)", tp_tp_f6 = "Teleported (F6)",
        config_titulo = "SETTINGS", config_idioma = "SCRIPT LANGUAGE", config_idioma_desc = "Choose the interface language",
        config_info = "INFORMATION", config_executor = "Executor", config_jogador = "Player", config_mapa = "Map",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading..."
    }
}

local uiTexts = {}
local function getT(key) return L_UI[Lang][key] or key end

local frames = 0
local lastTime = os.clock()

-- SPLASH SCREEN
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.new(0,0,0), BackgroundTransparency=1, ZIndex=10000}, sg)

local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(thickness * 0.4, 0.8),
        NumberSequenceKeypoint.new(thickness, 1),
        NumberSequenceKeypoint.new(1, 1)
    })
    g.Parent = f
    return f
end

local gTop = makeFullGlow(90, 0.04)
local gBot = makeFullGlow(270, 0.04)

local lc = C("Frame", {Size=UDim2.fromOffset(450,170), Position=UDim2.new(0.5, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tvTitle = C("TextLabel", {Size=UDim2.new(1,0,0,105), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=95, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

local tvStroke = C("UIStroke", {Color=Color3.fromRGB(160, 235, 255), Thickness=2, Transparency=1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.42, TC),
    ColorSequenceKeypoint.new(0.50, Color3.fromRGB(230, 250, 255)),
    ColorSequenceKeypoint.new(0.58, TC),
    ColorSequenceKeypoint.new(1, TC)
})
splashShine.Offset = Vector2.new(-1, 0)
splashShine.Parent = tvTitle

C("TextLabel", {Size=UDim2.new(1,0,0,60), Position=UDim2.new(0,0,0,95), BackgroundTransparency=1, Text="V18.08", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=55, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

-- FPS + PLAYERS
local fpsBox = C("Frame", {Size=UDim2.fromOffset(115,50), Position=UDim2.new(1,-130,0,10), BackgroundColor3=DB, BackgroundTransparency=0.3, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, fpsBox)
local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nPLAYERS: --", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)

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
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames = 0; lastTime = os.clock()
    end
end)

-- BARRA HORIZONTAL
local mb = C("Frame", {Size=UDim2.fromOffset(350,16), Position=savedMbPos, BackgroundColor3=DB, BackgroundTransparency=0.4, Visible=false, ZIndex=999, ClipsDescendants=true}, sg)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mb)

local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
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

C("TextLabel", {Size=UDim2.fromOffset(50,16), Position=UDim2.fromOffset(15,0), BackgroundTransparency=1, Text="V18.08", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=1000}, mb)
C("TextLabel", {Size=UDim2.fromScale(1,1), BackgroundTransparency=1, Text="K R L L X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=1000}, mb)
local mp = C("TextButton", {Size=UDim2.fromOffset(40,16), Position=UDim2.new(1,-45,0,0), BackgroundTransparency=1, Text="≡", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=1001}, mb)

local dM, sM, oM = false, nil, nil
Conectar(mb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize
        if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end
        dM = true; sM = i.Position; oM = mb.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if dM and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - sM
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize; local scaleX, scaleY = oM.X.Scale, oM.Y.Scale
        local absX = (vps.X * scaleX) + oM.X.Offset + delta.X; local absY = (vps.Y * scaleY) + oM.Y.Offset + delta.Y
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
-- K R L L X - V18.08 (BLOCO 2/5)
-- PAINEL PRINCIPAL
local mf = C("Frame", {Size=UDim2.fromOffset(520,310), Position=UDim2.new(.5,-260,.5,-155), BackgroundColor3=PANEL_GRAY, BackgroundTransparency=0.25, Visible=false, ClipsDescendants=true, ZIndex=10}, sg)
C("UICorner", {CornerRadius=UDim.new(0,20)}, mf)

-- CABEÇALHO
local tb = C("Frame", {Size=UDim2.new(1,0,0,60), BackgroundTransparency=1, ZIndex=11}, mf)
C("Frame", {Size=UDim2.fromOffset(180, 2), Position=UDim2.new(0.5, 10, 0, 6), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, tb)

-- Pokémon flutuando suavemente
local panelPoke = nil
pcall(function()
    panelPoke = C("ImageLabel", {Size=UDim2.fromOffset(42,42), Position=UDim2.fromOffset(15,9), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=12}, tb)
end)

if panelPoke then
    task.spawn(function()
        local baseX, baseY = 15, 9
        local amplitude, speed = 3.2, 2.0
        local startT = os.clock()
        Conectar(R.RenderStepped, function()
            if not rodando or not panelPoke or not panelPoke.Parent then return end
            local offsetY = math.sin((os.clock() - startT) * speed) * amplitude
            panelPoke.Position = UDim2.fromOffset(baseX, baseY + offsetY)
        end)
    end)
end

-- Título com brilho animado
local panelTitle = C("TextLabel", {Size=UDim2.fromOffset(200,25), Position=UDim2.fromOffset(68,16), BackgroundTransparency=1, Text="K R L L X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=20, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, tb)
local titleGrad = Instance.new("UIGradient")
titleGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.45, Color3.fromRGB(180, 240, 255)),
    ColorSequenceKeypoint.new(0.55, W),
    ColorSequenceKeypoint.new(1, TC)
})
titleGrad.Offset = Vector2.new(-1, 0)
titleGrad.Parent = panelTitle

task.spawn(function()
    while rodando and panelTitle.Parent do
        titleGrad.Offset = Vector2.new(-1, 0)
        local tw = T:Create(titleGrad, TweenInfo.new(2.0, Enum.EasingStyle.Linear), {Offset = Vector2.new(1, 0)})
        tw:Play(); tw.Completed:Wait(); task.wait(1.5)
    end
end)

C("TextLabel", {Size=UDim2.fromOffset(200,14), Position=UDim2.fromOffset(68,38), BackgroundTransparency=1, Text="MAPA: "..mapName, TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=12}, tb)

local mBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-85,0,10), BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=30, ZIndex=12}, tb)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-40,0,10), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=26, ZIndex=12}, tb)

-- MENU LATERAL
local sb = C("Frame", {Size=UDim2.new(0,135,1,-80), Position=UDim2.fromOffset(15,68), BackgroundColor3=Color3.fromRGB(24,24,28), BackgroundTransparency=0.35, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, sb)

-- DIVISOR CENTRAL
local divHolder = C("Frame", {Size=UDim2.new(0, 6, 1, -80), Position=UDim2.fromOffset(151, 68), BackgroundTransparency=1, ZIndex=12}, mf)
C("Frame", {Size=UDim2.new(0, 4, 1, 0), Position=UDim2.new(0, 1, 0, 0), BackgroundColor3=Color3.new(0,0,0), BorderSizePixel=0, ZIndex=12}, divHolder)
C("Frame", {Size=UDim2.new(0, 2, 1, 0), Position=UDim2.new(0, 2, 0, 0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, divHolder)

-- ÁREA DE CONTEÚDO
local ca = C("Frame", {Size=UDim2.new(1,-173,1,-80), Position=UDim2.fromOffset(158,68), BackgroundColor3=Color3.fromRGB(15,15,18), BackgroundTransparency=0.45, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, ca)

-- ABAS + ÍCONES + INDICADOR
local tabs = {}
local tabIconObjs = {}
local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    teleporte = "rbxassetid://112583377525392",
    config = "rbxassetid://109756843849644"
}
local tabNames = {"creditos", "principal", "esp", "teleporte", "config"}

local tabIndicator = C("Frame", {Size=UDim2.new(0, 3, 0, 24), Position=UDim2.new(1, -6, 0, 14), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, sb)
C("UICorner", {CornerRadius=UDim.new(0, 3)}, tabIndicator)

for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton", {Size=UDim2.new(1,-20,0,32), Position=UDim2.fromOffset(10, 10 + (i-1)*38), BackgroundColor3=isActive and TC or TAB_OFF, Text="         "..getT(key), TextColor3=isActive and DB or W, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=13, TextXAlignment=Enum.TextXAlignment.Left}, sb)
    C("UICorner", {CornerRadius=UDim.new(0,8)}, btn)

    if tabIcons[key] then
        pcall(function()
            local sz = isActive and 28 or 19
            tabIconObjs[i] = C("ImageLabel", {Size=UDim2.fromOffset(sz, sz), Position=UDim2.fromOffset(17, 16), AnchorPoint=Vector2.new(0.5, 0.5), BackgroundTransparency=1, Image=tabIcons[key], ImageColor3=W, ScaleType=Enum.ScaleType.Fit, ZIndex=14}, btn)
        end)
    end

    tabs[i] = btn
    table.insert(uiTexts, {obj = btn, key = key, type = "Text"})
end

local pages = {}
for i = 1, 5 do
    pages[i] = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=(i==1), ZIndex=12}, ca)
end

local function ChangeTab(index)
    local targetY = 14 + (index - 1) * 38
    T:Create(tabIndicator, TweenInfo.new(0.28, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
        Position = UDim2.new(1, -6, 0, targetY)
    }):Play()

    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {
            BackgroundColor3 = active and TC or TAB_OFF,
            TextColor3 = active and DB or W
        }):Play()

        if tabIconObjs[i] then
            local sz = active and 28 or 19
            T:Create(tabIconObjs[i], TweenInfo.new(0.4, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out), {
                Size = UDim2.fromOffset(sz, sz)
            }):Play()
        end

        pages[i].Visible = active
    end
end

for i, btn in ipairs(tabs) do
    Conectar(btn.MouseButton1Click, function() ChangeTab(i) end)
end
-- K R L L X - V18.08 (BLOCO 3/5)
-- HELPERS
local aS = nil
Conectar(U.InputChanged, function(i)
    if aS and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local sx = math.clamp((i.Position.X - aS.b.AbsolutePosition.X) / aS.b.AbsoluteSize.X, 0, 1)
        aS.f.Size = UDim2.new(sx, 0, 1, 0)
        local v = math.floor(aS.m + (aS.x - aS.m) * sx)
        aS.l.Text = aS.t..": "..v
        aS.c(v)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then aS = nil end
end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,45), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local tObj = C("TextLabel", {Size=UDim2.new(1,-50,0,18), Position=UDim2.fromOffset(0,2), BackgroundTransparency=1, Text=getT(tKey), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local dObj = C("TextLabel", {Size=UDim2.new(1,-50,0,14), Position=UDim2.fromOffset(0,20), BackgroundTransparency=1, Text=getT(dKey), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    table.insert(uiTexts, {obj = tObj, key = tKey, type = "Text"})
    table.insert(uiTexts, {obj = dObj, key = dKey, type = "Text"})
    local s = C("TextButton", {Size=UDim2.fromOffset(40,20), Position=UDim2.new(1,-45,.5,-10), BackgroundColor3=Color3.fromRGB(60,60,60), Text="", ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(16,16), Position=UDim2.new(0,2,.5,-8), BackgroundColor3=W, ZIndex=14}, s)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3 = TC; c.Position = UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o = not o
        T:Create(s, TweenInfo.new(.2), {BackgroundColor3 = o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c, TweenInfo.new(.2), {Position = o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o)
    end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,50), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,15), BackgroundTransparency=1, Text=getT(tKey)..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    table.insert(uiTexts, {obj = l, key = tKey, type = "Slider", val = df})
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,25), BackgroundColor3=Color3.fromRGB(60,60,60), ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=TC, ZIndex=14}, b)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            aS = {b=b, f=fl, l=l, m=mn, x=mx, t=getT(tKey), c=cb, key=tKey}
            local sx = math.clamp((i.Position.X - b.AbsolutePosition.X) / b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = getT(tKey)..": "..v
            cb(v)
        end
    end)
end

-- ABA 1: CRÉDITOS
local p0 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0, 0, 0, 430)}, pages[1])

local avBox = C("Frame", {Size=UDim2.fromOffset(85,85), Position=UDim2.fromOffset(15,15), BackgroundColor3=W, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, avBox)
C("ImageLabel", {Size=UDim2.new(1,-4,1,-4), Position=UDim2.fromOffset(2,2), BackgroundTransparency=1, Image=AI, ZIndex=14}, avBox)

local crdBox = C("Frame", {Size=UDim2.new(1,-120,0,85), Position=UDim2.fromOffset(110,15), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, crdBox)

local crdTitle = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,12), BackgroundTransparency=1, Text=getT("creditos"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = crdTitle, key = "creditos", type = "Text"})
local criadorLabel = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,36), BackgroundTransparency=1, Text=getT("criador"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = criadorLabel, key = "criador", type = "Text"})
local ajudanteLabel = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,56), BackgroundTransparency=1, Text=getT("ajudante"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = ajudanteLabel, key = "ajudante", type = "Text"})

C("Frame", {Size=UDim2.new(1,-30,0,2), Position=UDim2.new(0.5,0,1,-10), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, crdBox)

local mapContainer = C("Frame", {Size=UDim2.new(1,-30,0,185), Position=UDim2.fromOffset(15,110), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mapContainer)

local mapPhotoBox = C("Frame", {Size=UDim2.new(1,-20,0,145), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=14}, mapContainer)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mapPhotoBox)

local loadingTxt = C("TextLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text=getT("loading"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, mapPhotoBox)
table.insert(uiTexts, {obj = loadingTxt, key = "loading", type = "Text"})

local mapImg = C("ImageLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScaleType=Enum.ScaleType.Crop, ZIndex=15}, mapPhotoBox)

task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then
        mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420"
    else
        mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420"
    end
    task.wait(1)
    if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function()
    if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)

C("TextLabel", {Size=UDim2.new(1,-20,0,22), Position=UDim2.fromOffset(10,155), BackgroundTransparency=1, Text=mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=14}, mapContainer)

local jogadoresLabel = C("TextLabel", {Size=UDim2.new(1,-20,0,18), Position=UDim2.fromOffset(10,175), BackgroundTransparency=1, Text=#P:GetPlayers().." "..getT("online"), TextColor3=TC, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, mapContainer)
table.insert(uiTexts, {obj = jogadoresLabel, key = "online", type = "Players"})

local tmpBox = C("Frame", {Size=UDim2.new(1,-30,0,70), Position=UDim2.fromOffset(15,305), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tmpBox)
local tmpTitle = C("TextLabel", {Size=UDim2.new(1,0,0,18), Position=UDim2.fromOffset(0,6), BackgroundTransparency=1, Text=getT("tempo"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=11, ZIndex=14}, tmpBox)
table.insert(uiTexts, {obj = tmpTitle, key = "tempo", type = "Text"})
local tmpDesc = C("TextLabel", {Size=UDim2.new(1,-16,0,38), Position=UDim2.fromOffset(8,24), BackgroundTransparency=1, Text=getT("desc"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=9, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, tmpBox)
table.insert(uiTexts, {obj = tmpDesc, key = "desc", type = "Text"})

-- ABA 2: PRINCIPAL
local p1 = pages[2]
local sc1 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p1)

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
                if hum and hum.WalkSpeed ~= velocidadeAtual then
                    hum.WalkSpeed = velocidadeAtual
                end
            end
            task.wait(0.3)
        end
    end)
end

Csl(sc1, "vel", 10, 16, 150, 16, function(v)
    velocidadeAtual = v
    velocidadeAtiva = true
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = v end
    end
    iniciarLoopVelocidade()
end)

Csl(sc1, "pulo", 65, 50, 150, 50, function(v)
    local char = lp.Character
    if char and char:FindFirstChild("Humanoid") then
        char.Humanoid.UseJumpPower = true
        char.Humanoid.JumpPower = v
    end
end)

local infJumpEnabled = false
Ctg(sc1, "inf_jump", "inf_jump_d", 120, function(v) infJumpEnabled = v end, false)
Conectar(U.JumpRequest, function()
    if infJumpEnabled and rodando then
        local char = lp.Character
        if char and char:FindFirstChild("Humanoid") then
            char.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

Ctg(sc1, "fly", "fly_d", 170, function(v)
    if v then
        pcall(function()
            loadstring(game:HttpGet("https://luau.pro/storage/FLY-GUI.lua"))()
        end)
    end
end, false)

Ctg(sc1, "fullbright", "fullbright_d", 220, function(v)
    if v then
        Lighting.Brightness = 3; Lighting.ClockTime = 12
        Lighting.Ambient = Color3.fromRGB(255,255,255)
        Lighting.OutdoorAmbient = Color3.fromRGB(255,255,255)
    else
        Lighting.Brightness = 1; Lighting.ClockTime = 14
        Lighting.Ambient = Color3.fromRGB(70,70,70)
        Lighting.OutdoorAmbient = Color3.fromRGB(128,128,128)
    end
end, false)
-- K R L L X - V18.08 (BLOCO 4/5)
-- ABA 3: ESP
local p2 = pages[3]
local sc2 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=0, CanvasSize=UDim2.fromOffset(0,150)}, p2)

local espRatoEnabled = false
local espPlayerEnabled = false

local espGui = Instance.new("ScreenGui")
espGui.Name = "KRLLX_ESP_" .. math.random(1000, 9999)
espGui.ResetOnSpawn = true
espGui.IgnoreGuiInset = true
espGui.DisplayOrder = 8
espGui.Parent = pg

local alvosESP = {}
local conexoesESP = {}

local function criarLabelESP(cor)
    local label = Instance.new("TextLabel")
    label.BackgroundTransparency = 1
    label.TextStrokeTransparency = 0.3
    label.TextStrokeColor3 = Color3.new(0, 0, 0)
    label.Font = Enum.Font.GothamBold
    label.TextSize = 14
    label.TextColor3 = cor
    label.Size = UDim2.fromOffset(150, 20)
    label.AnchorPoint = Vector2.new(0.5, 0.5)
    label.Visible = false
    label.ZIndex = 110
    label.Parent = espGui
    return label
end

local function isRato(obj)
    if not obj:IsA("Model") then return false end
    local name = string.lower(obj.Name)
    return string.find(name, "rato") or string.find(name, "mickey")
end

local function adicionarAlvoRato(model)
    if alvosESP[model] then return end
    local hrp = model:FindFirstChild("HumanoidRootPart") or model:FindFirstChild("Head") or model.PrimaryPart
    if not hrp then return end
    alvosESP[model] = {tipo = "rato", hrp = hrp, label = criarLabelESP(Color3.fromRGB(255, 80, 80))}
end

local function adicionarAlvoPlayer(player)
    if player == lp then return end
    if alvosESP[player] then return end
    local char = player.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    alvosESP[player] = {tipo = "player", hrp = hrp, label = criarLabelESP(Color3.fromRGB(100, 200, 255))}
end

local function removerAlvoESP(alvo)
    if alvosESP[alvo] then
        local dados = alvosESP[alvo]
        if dados.label then pcall(function() dados.label:Destroy() end) end
        if dados.tipo == "player" and conexoesESP[alvo] then
            pcall(function() conexoesESP[alvo]:Disconnect() end)
            conexoesESP[alvo] = nil
        end
        alvosESP[alvo] = nil
    end
end

local function limparTodosAlvos()
    for alvo, _ in pairs(alvosESP) do removerAlvoESP(alvo) end
end

local function scanRatos()
    for _, obj in ipairs(workspace:GetDescendants()) do
        if isRato(obj) and not P:GetPlayerFromCharacter(obj) then adicionarAlvoRato(obj) end
    end
end

local function scanPlayers()
    for _, player in ipairs(P:GetPlayers()) do
        if player ~= lp and player.Character then adicionarAlvoPlayer(player) end
    end
end

workspace.DescendantAdded:Connect(function(obj)
    if not rodando then return end
    if espRatoEnabled and isRato(obj) and not P:GetPlayerFromCharacter(obj) then adicionarAlvoRato(obj) end
end)

workspace.DescendantRemoving:Connect(function(obj)
    if alvosESP[obj] then removerAlvoESP(obj) end
end)

P.PlayerAdded:Connect(function(player)
    if not rodando then return end
    local conn = player.CharacterAdded:Connect(function(char)
        if espPlayerEnabled and player ~= lp then
            task.wait(0.5)
            local hrp = char:FindFirstChild("HumanoidRootPart")
            if hrp then
                if alvosESP[player] then alvosESP[player].hrp = hrp else adicionarAlvoPlayer(player) end
            end
        end
    end)
    table.insert(conexoesESP, conn)
    if espPlayerEnabled then
        task.wait(0.5)
        if player.Character then adicionarAlvoPlayer(player) end
    end
end)

P.PlayerRemoving:Connect(function(player) removerAlvoESP(player) end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    local myChar = lp.Character
    local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end

    for alvo, dados in pairs(alvosESP) do
        if not dados.hrp or not dados.hrp.Parent then removerAlvoESP(alvo) end
    end

    for alvo, dados in pairs(alvosESP) do
        local mostrar = false
        if dados.tipo == "rato" and espRatoEnabled then mostrar = true
        elseif dados.tipo == "player" and espPlayerEnabled then mostrar = true
        end

        if mostrar and dados.hrp and dados.hrp.Parent and dados.label then
            local screenPos, onScreen = Camera:WorldToScreenPoint(dados.hrp.Position)
            if onScreen then
                local distancia = math.floor((myHRP.Position - dados.hrp.Position).Magnitude)
                local nomeAlvo = dados.tipo == "rato" and "RATO" or alvo.Name
                dados.label.Text = nomeAlvo .. " [" .. distancia .. "m]"
                dados.label.Position = UDim2.fromOffset(screenPos.X, screenPos.Y)
                dados.label.Visible = true
            else
                dados.label.Visible = false
            end
        else
            if dados.label then dados.label.Visible = false end
        end
    end
end)

Ctg(sc2, "esp_rato", "esp_rato_d", 10, function(v) espRatoEnabled = v; if v then scanRatos() end end, false)
Ctg(sc2, "esp_player", "esp_player_d", 60, function(v) espPlayerEnabled = v; if v then scanPlayers() end end, false)

task.spawn(function()
    task.wait(2)
    if rodando then
        if espRatoEnabled then scanRatos() end
        if espPlayerEnabled then scanPlayers() end
    end
end)

-- ABA 4: TELEPORTE
local p3 = pages[4]
local sc3 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=0, CanvasSize=UDim2.fromOffset(0,200)}, p3)

local savedPos = nil
local tpButtonsFrame = nil
local tpStatus = nil

local tpDesc = C("TextLabel", {Size=UDim2.new(1,-20,0,30), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text=getT("tp_desc"), TextColor3=Color3.fromRGB(180,180,180), Font=Enum.Font.GothamMedium, TextSize=10, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, sc3)
table.insert(uiTexts, {obj = tpDesc, key = "tp_desc", type = "Text"})

tpStatus = C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,45), BackgroundTransparency=1, Text=getT("tp_erro"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, sc3)

local function criarBotoesTP()
    if tpButtonsFrame then return end
    local tpGui = Instance.new("ScreenGui")
    tpGui.Name = "KRLLX_TP_" .. math.random(1000, 9999)
    tpGui.ResetOnSpawn = true
    tpGui.IgnoreGuiInset = true
    tpGui.DisplayOrder = 7
    tpGui.Parent = pg

    tpButtonsFrame = C("Frame", {Size=UDim2.fromOffset(180,85), Position=UDim2.fromOffset(10,70), BackgroundColor3=Color3.fromRGB(180,180,180), BackgroundTransparency=0.15, ZIndex=110}, tpGui)
    local btnSalvar = C("TextButton", {Size=UDim2.new(1,-4,0,40), Position=UDim2.fromOffset(2,2), BackgroundColor3=Color3.fromRGB(200,200,200), Text=getT("btn_salvar"), TextColor3=Color3.fromRGB(30,30,30), Font=Enum.Font.GothamBold, TextSize=13, ZIndex=111}, tpButtonsFrame)
    local btnTP = C("TextButton", {Size=UDim2.new(1,-4,0,40), Position=UDim2.fromOffset(2,43), BackgroundColor3=Color3.fromRGB(200,200,200), Text=getT("btn_tp"), TextColor3=Color3.fromRGB(30,30,30), Font=Enum.Font.GothamBold, TextSize=13, ZIndex=111}, tpButtonsFrame)
    Conectar(btnSalvar.MouseButton1Click, function()
        local char = lp.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            savedPos = char.HumanoidRootPart.CFrame
            if tpStatus then tpStatus.Text = getT("tp_salvo"); tpStatus.TextColor3 = Color3.fromRGB(100,255,100) end
        end
    end)
    Conectar(btnTP.MouseButton1Click, function()
        if savedPos then
            local char = lp.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                char.HumanoidRootPart.CFrame = savedPos
                if tpStatus then tpStatus.Text = getT("tp_tp"); tpStatus.TextColor3 = TC end
            end
        else
            if tpStatus then tpStatus.Text = getT("tp_erro"); tpStatus.TextColor3 = Color3.fromRGB(255,100,100) end
        end
    end)
end

Ctg(sc3, "ativar_tp", "", 80, function(v)
    if v then
        criarBotoesTP()
        if tpButtonsFrame then tpButtonsFrame.Visible = true end
    else
        if tpButtonsFrame then tpButtonsFrame.Visible = false end
    end
end, false)

Conectar(U.InputBegan, function(input)
    if not rodando then return end
    if input.KeyCode == Enum.KeyCode.F5 then
        local char = lp.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            savedPos = char.HumanoidRootPart.CFrame
            if tpStatus then tpStatus.Text = getT("tp_salvo_f5"); tpStatus.TextColor3 = Color3.fromRGB(100,255,100) end
        end
    elseif input.KeyCode == Enum.KeyCode.F6 then
        if savedPos then
            local char = lp.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                char.HumanoidRootPart.CFrame = savedPos
                if tpStatus then tpStatus.Text = getT("tp_tp_f6"); tpStatus.TextColor3 = TC end
            end
        end
    end
end)
-- K R L L X - V18.08 (BLOCO 5/5)
-- ABA 5: CONFIG
local p4 = pages[5]
local sc4 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p4)

local configTitle = C("TextLabel", {Size=UDim2.new(1,-10,0,25), Position=UDim2.fromOffset(5,10), BackgroundTransparency=1, Text=getT("config_titulo"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, sc4)
table.insert(uiTexts, {obj = configTitle, key = "config_titulo", type = "Text"})
C("Frame", {Size=UDim2.new(1,-10,0,2), Position=UDim2.fromOffset(5,40), BackgroundColor3=TC, BackgroundTransparency=0.5, ZIndex=12}, sc4)

local langBox = C("Frame", {Size=UDim2.new(1,-10,0,90), Position=UDim2.fromOffset(5,55), BackgroundColor3=Color3.fromRGB(40,40,40), BackgroundTransparency=0.3, ZIndex=12}, sc4)
C("UICorner", {CornerRadius=UDim.new(0,10)}, langBox)
C("UIStroke", {Color=TC, Thickness=1, Transparency=0.6}, langBox)

local langTitle = C("TextLabel", {Size=UDim2.new(1,-10,0,20), Position=UDim2.fromOffset(5,8), BackgroundTransparency=1, Text=getT("config_idioma"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, langBox)
table.insert(uiTexts, {obj = langTitle, key = "config_idioma", type = "Text"})
local langDesc = C("TextLabel", {Size=UDim2.new(1,-10,0,15), Position=UDim2.fromOffset(5,30), BackgroundTransparency=1, Text=getT("config_idioma_desc"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, langBox)
table.insert(uiTexts, {obj = langDesc, key = "config_idioma_desc", type = "Text"})

local langBtnPT = C("TextButton", {Size=UDim2.new(0.5,-5,0,30), Position=UDim2.fromOffset(5,52), BackgroundColor3=(Lang=="pt" and TC or Color3.fromRGB(60,60,60)), Text="PT", TextColor3=(Lang=="pt" and DB or W), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=13}, langBox)
C("UICorner", {CornerRadius=UDim.new(0,6)}, langBtnPT)
local langBtnEN = C("TextButton", {Size=UDim2.new(0.5,-5,0,30), Position=UDim2.fromOffset(5+((325-10)/2)+5,52), BackgroundColor3=(Lang=="en" and TC or Color3.fromRGB(60,60,60)), Text="EN", TextColor3=(Lang=="en" and DB or W), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=13}, langBox)
C("UICorner", {CornerRadius=UDim.new(0,6)}, langBtnEN)

local infoBox = C("Frame", {Size=UDim2.new(1,-10,0,100), Position=UDim2.fromOffset(5,160), BackgroundColor3=Color3.fromRGB(40,40,40), BackgroundTransparency=0.3, ZIndex=12}, sc4)
C("UICorner", {CornerRadius=UDim.new(0,10)}, infoBox)
C("UIStroke", {Color=TC, Thickness=1, Transparency=0.6}, infoBox)
local infoTitle = C("TextLabel", {Size=UDim2.new(1,-10,0,18), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, Text=getT("config_info"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, infoBox)
table.insert(uiTexts, {obj = infoTitle, key = "config_info", type = "Text"})
local executorLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,15), Position=UDim2.fromOffset(5,25), BackgroundTransparency=1, Text=getT("config_executor")..": "..exName, TextColor3=W, Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, infoBox)
table.insert(uiTexts, {obj = executorLabel, key = "config_executor", type = "Text", prefix = true})
local jogadorLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,15), Position=UDim2.fromOffset(5,42), BackgroundTransparency=1, Text=getT("config_jogador")..": "..lp.Name, TextColor3=W, Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, infoBox)
table.insert(uiTexts, {obj = jogadorLabel, key = "config_jogador", type = "Text", prefix = true})
local mapaLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,15), Position=UDim2.fromOffset(5,59), BackgroundTransparency=1, Text=getT("config_mapa")..": "..mapName, TextColor3=W, Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=13}, infoBox)
table.insert(uiTexts, {obj = mapaLabel, key = "config_mapa", type = "Text", prefix = true})

local function atualizarIdiomaUI()
    langBtnPT.BackgroundColor3 = (Lang=="pt" and TC or Color3.fromRGB(60,60,60))
    langBtnPT.TextColor3 = (Lang=="pt" and DB or W)
    langBtnEN.BackgroundColor3 = (Lang=="en" and TC or Color3.fromRGB(60,60,60))
    langBtnEN.TextColor3 = (Lang=="en" and DB or W)
    if writefile then pcall(function() writefile(LangFile, Lang) end) end
    for _, item in ipairs(uiTexts) do
        if item.obj and item.obj.Parent then
            if item.type == "Text" then
                if item.prefix then
                    item.obj.Text = getT(item.key) .. ": " .. (item.key == "config_executor" and exName or (item.key == "config_jogador" and lp.Name) or mapName)
                else
                    item.obj.Text = getT(item.key)
                end
            elseif item.type == "Slider" then
                item.obj.Text = getT(item.key) .. ": " .. item.val
            elseif item.type == "Players" then
                item.obj.Text = #P:GetPlayers() .. " " .. getT("online")
            end
        end
    end
    for i, key in ipairs(tabNames) do tabs[i].Text = "         "..getT(key) end
    fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
    if tpButtonsFrame then
        for _, child in ipairs(tpButtonsFrame:GetChildren()) do
            if child:IsA("TextButton") then
                if child.Text == "Salvar Posicao" or child.Text == "Save Position" then child.Text = getT("btn_salvar")
                elseif child.Text == "Teleportar" or child.Text == "Teleport" then child.Text = getT("btn_tp") end
            end
        end
    end
end
Conectar(langBtnPT.MouseButton1Click, function() Lang = "pt"; atualizarIdiomaUI() end)
Conectar(langBtnEN.MouseButton1Click, function() Lang = "en"; atualizarIdiomaUI() end)

-- LÓGICA GERAL
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {
            BackgroundTransparency = 1,
            Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
        }):Play()
        task.delay(0.35, function()
            if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end
        end)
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
                T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
                    Position = savedMbPos, BackgroundTransparency = 0.4
                }):Play()
            end
        end)
    end
end

Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR PAINEL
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

-- CONFIRMAÇÃO DE FECHAMENTO
local cG2 = C("Frame", {Size=UDim2.fromOffset(300,180), Position=UDim2.new(.5,-150,.5,-90), BackgroundColor3=DB, BackgroundTransparency=0.1, Visible=false, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,16)}, cG2)
C("UIStroke", {Color=TC, Thickness=1.5}, cG2)

local fecharTitle = C("TextLabel", {Size=UDim2.new(1,-20,0,60), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text=getT("fechar_titulo"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=15, TextWrapped=true, ZIndex=10001, TextXAlignment=Enum.TextXAlignment.Center}, cG2)
table.insert(uiTexts, {obj = fecharTitle, key = "fechar_titulo", type = "Text"})
local yB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(0,20,1,-50), BackgroundTransparency=1, Text=getT("sim"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
table.insert(uiTexts, {obj = yB, key = "sim", type = "Text"})
local nB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(1,-130,1,-50), BackgroundTransparency=1, Text=getT("nao"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
table.insert(uiTexts, {obj = nB, key = "nao", type = "Text"})

Conectar(cBtn.MouseButton1Click, function()
    cG2.Visible = true
    cG2.Position = UDim2.new(0.5, -150, 1.2, 0)
    T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play()
end)
Conectar(nB.MouseButton1Click, function()
    local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)})
    cT:Play()
    cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible = false end end)
end)
Conectar(yB.MouseButton1Click, function()
    limparTodosAlvos()
    if espGui then pcall(function() espGui:Destroy() end) end
    LimparConexoes()
    if sg and sg.Parent then sg:Destroy() end
end)

-- SEQUÊNCIA DE ANIMAÇÃO DA TELA DE CARREGAMENTO
task.delay(25, function()
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
end)

task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)

        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                task.wait(1.5)
            end
        end)

        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait()

        local twShine = T:Create(splashShine, TweenInfo.new(0.9, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Offset = Vector2.new(1, 0)})
        twShine:Play()

        local twGlowIn = T:Create(tvStroke, TweenInfo.new(0.3, Enum.EasingStyle.Sine), {Transparency = 0, Thickness = 5})
        twGlowIn:Play()

        local twScaleUp = T:Create(tvTitle, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize = 105})
        twScaleUp:Play()

        task.delay(0.35, function()
            if tvStroke and tvStroke.Parent then
                T:Create(tvStroke, TweenInfo.new(0.8, Enum.EasingStyle.Sine), {Transparency = 1, Thickness = 2}):Play()
            end
            if tvTitle and tvTitle.Parent then
                T:Create(tvTitle, TweenInfo.new(0.5, Enum.EasingStyle.Sine), {TextSize = 95}):Play()
            end
        end)

        task.wait(1.1)

        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)

        pcall(function()
            local pokeImg = C("ImageLabel", {Size=UDim2.fromOffset(360,360), Position=UDim2.new(0.85, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.85, 0, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.85, 0, 1.5, 0)}):Play()
            task.wait(1)
            if pokeImg and pokeImg.Parent then pokeImg:Destroy() end
        end)

        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)

        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(1.2)

        if ig and ig.Parent then ig:Destroy() end
    end)

    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if mf and mf.Parent and not mf.Visible then TUI() end
end)
