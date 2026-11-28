-- K R L L X V14.1 (RATO) — INTERFACE PREMIUM AZUL COM POKÉMON
print("🔵 [1/10] Iniciando script...")

-- ==========================================
-- SERVIÇOS
-- ==========================================
local P = game:GetService("Players")
local R = game:GetService("RunService")
local U = game:GetService("UserInputService")
local T = game:GetService("TweenService")
local L = game:GetService("Lighting")
local MS = game:GetService("MarketplaceService")

local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")

local Conexoes = {}
local rodando = true

local function Conectar(ev, fn)
    local c = ev:Connect(fn)
    table.insert(Conexoes, c)
    return c
end

local function Limpar()
    rodando = false
    for _, c in ipairs(Conexoes) do
        if c and typeof(c) == "RBXScriptConnection" then c:Disconnect() end
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    if pg:FindFirstChild("KRLLX_FloatingTP") then pg.KRLLX_FloatingTP:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"
sg.IgnoreGuiInset = true
sg.ResetOnSpawn = false
sg.DisplayOrder = 999
sg.Parent = pg

local function C(cl, pr, pa)
    local o = Instance.new(cl)
    for k, v in pairs(pr) do o[k] = v end
    o.Parent = pa
    return o
end

print("🔵 [2/10] Serviços OK")
-- ==========================================
-- CORES (AZUL MAIS CLARO) E ID DO POKÉMON
-- ==========================================
local TC = Color3.fromRGB(50, 170, 255) -- AZUL MAIS CLARO E BRILHANTE
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)

-- ID DO POKÉMON
local POKEMON_ID = "rbxassetid://109702610166327"

local elementosTema = {}

local function registrar(el, prop)
    if el then table.insert(elementosTema, {el = el, prop = prop}) end
end

local S = {Speed = 16, Jump = 50}
local op = false
local savedMbPos = UDim2.new(0.5, -200, 0, 50)
local currentTab = nil
local tabs = {}

local mapName = "RATO"
local gameId = game.PlaceId
local pcallSuccess, gameInfo = pcall(function() return MS:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name ~= "" then mapName = gameInfo.Name
elseif game.Name ~= "" then mapName = game.Name end

local AI = "rbxthumb://type=Avatar&id=" .. lp.UserId .. "&w=420&h=420"
-- ==========================================
-- SPLASH SCREEN COM POKÉMON
-- ==========================================
local splashFrame = C("Frame", {Size = UDim2.fromScale(1,1), BackgroundColor3 = Color3.new(0,0,0), BackgroundTransparency = 1, ZIndex = 10000, BorderSizePixel = 0}, sg)

local gTop = C("Frame", {Size = UDim2.fromScale(1,1), BackgroundColor3 = TC, BackgroundTransparency = 1, ZIndex = 10001, BorderSizePixel = 0}, splashFrame)
registrar(gTop, "BackgroundColor3")
local gTopGrad = Instance.new("UIGradient")
gTopGrad.Rotation = 90
gTopGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0,0), NumberSequenceKeypoint.new(0.04,0.8), NumberSequenceKeypoint.new(0.1,1), NumberSequenceKeypoint.new(1,1)})
gTopGrad.Parent = gTop

local gBot = C("Frame", {Size = UDim2.fromScale(1,1), BackgroundColor3 = TC, BackgroundTransparency = 1, ZIndex = 10001, BorderSizePixel = 0}, splashFrame)
registrar(gBot, "BackgroundColor3")
local gBotGrad = Instance.new("UIGradient")
gBotGrad.Rotation = 270
gBotGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0,0), NumberSequenceKeypoint.new(0.04,0.8), NumberSequenceKeypoint.new(0.1,1), NumberSequenceKeypoint.new(1,1)})
gBotGrad.Parent = gBot

local lc = C("Frame", {Size = UDim2.fromOffset(300,120), Position = UDim2.new(0.5,0,1.5,0), AnchorPoint = Vector2.new(0.5,0.5), BackgroundTransparency = 1, ZIndex = 10002}, splashFrame)
local tv = C("TextLabel", {Size = UDim2.new(1,0,0,75), BackgroundTransparency = 1, Text = "KRLL X", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 70, TextXAlignment = Enum.TextXAlignment.Center, TextTransparency = 0, ZIndex = 10003}, lc)
registrar(tv, "TextColor3")
local tv5 = C("TextLabel", {Size = UDim2.new(1,0,0,50), Position = UDim2.new(0,0,0,70), BackgroundTransparency = 1, Text = "V14.1 RATO", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 34, TextXAlignment = Enum.TextXAlignment.Center, TextTransparency = 0, ZIndex = 10003}, lc)

-- IMAGEM DO POKÉMON (COMEÇA NA DIREITA, X = 0.75)
local pokemonImg = C("ImageLabel", {
    Size = UDim2.fromOffset(300, 300),
    Position = UDim2.new(0.75, 0, 1.5, 0), -- DIREITA DA TELA
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundTransparency = 1,
    Image = POKEMON_ID,
    ImageTransparency = 0,
    ScaleType = Enum.ScaleType.Fit,
    ZIndex = 10004
}, splashFrame)
-- ==========================================
-- FPS BOX
-- ==========================================
local fpsBox = C("Frame", {Size = UDim2.fromOffset(115,50), Position = UDim2.new(1,-130,0,10), BackgroundColor3 = DB, BackgroundTransparency = 0.3, ZIndex = 10000}, sg)
C("UICorner", {CornerRadius = UDim.new(0,10)}, fpsBox)
local fpsStroke = C("UIStroke", {Color = TC, Thickness = 1, Transparency = 0.5}, fpsBox)
registrar(fpsStroke, "Color")
local fpsLabel = C("TextLabel", {Size = UDim2.new(1,-10,1,0), Position = UDim2.fromOffset(10,0), BackgroundTransparency = 1, Text = "FPS: --\nJOGADORES: --", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 10001}, fpsBox)
registrar(fpsLabel, "TextColor3")

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - fpsStart
        fpsBox.Position = UDim2.new(fpsOrig.X.Scale, fpsOrig.X.Offset + d.X, fpsOrig.Y.Scale, fpsOrig.Y.Offset + d.Y)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then fpsDrag = false end
end)

local frames = 0; local lastTime = os.clock()
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames = frames + 1
    if os.clock() - lastTime >= 1 then
        fpsLabel.Text = "FPS: " .. frames .. "\nJOGADORES: " .. #P:GetPlayers()
        frames = 0; lastTime = os.clock()
    end
end)

-- ==========================================
-- MENU BAR
-- ==========================================
local mb = C("Frame", {Size = UDim2.fromOffset(400,24), Position = savedMbPos, BackgroundColor3 = DB, BackgroundTransparency = 0.4, Visible = false, ZIndex = 999, ClipsDescendants = true}, sg)
C("UICorner", {CornerRadius = UDim.new(0,12)}, mb)

local shine = C("Frame", {Size = UDim2.new(0,40,1,0), Position = UDim2.new(-1,0,0,0), BackgroundColor3 = Color3.fromRGB(220,240,255), BackgroundTransparency = 0.5, ZIndex = 998}, mb)
local shGrad = Instance.new("UIGradient")
shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0,1), NumberSequenceKeypoint.new(0.5,0), NumberSequenceKeypoint.new(1,1)})
shGrad.Parent = shine

task.spawn(function()
    while rodando and mb.Parent do
        shine.Position = UDim2.new(-1,0,0,0)
        local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5,0,0,0)})
        tw:Play(); tw.Completed:Wait(); task.wait(2.5)
    end
end)

local mv = C("TextLabel", {Size = UDim2.fromOffset(40,24), Position = UDim2.fromOffset(12,0), BackgroundTransparency = 1, Text = "V14.1", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Center, ZIndex = 1000}, mb)
local mbl = C("TextLabel", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Text = "K R L L X", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 14, TextYAlignment = Enum.TextYAlignment.Center, ZIndex = 1000}, mb)
registrar(mbl, "TextColor3")
local mp = C("TextButton", {Size = UDim2.fromOffset(40,24), Position = UDim2.new(1,-42,0,0), BackgroundTransparency = 1, Text = "≡", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 18, AutoButtonColor = false, ZIndex = 1001}, mb)
registrar(mp, "TextColor3")

local dM, sM, oM, isDr = false, nil, nil, false
local mpTap = false; local mpTapPos = nil
Conectar(mb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local m = i.Position
        local mpP = mp.AbsolutePosition; local mpS = mp.AbsoluteSize
        if m.X >= mpP.X - 20 and m.X <= mpP.X + mpS.X + 20 and m.Y >= mpP.Y - 12 and m.Y <= mpP.Y + mpS.Y + 12 then
            mpTap = true; mpTapPos = i.Position; return
        end
        dM = true; isDr = false; sM = i.Position; oM = mb.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if mpTap and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        if (i.Position - mpTapPos).Magnitude > 10 then
            mpTap = false; dM = true; isDr = false; sM = i.Position; oM = mb.Position
        end
    end
    if dM and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - sM
        if d.Magnitude > 5 then isDr = true end
        mb.Position = UDim2.new(oM.X.Scale, oM.X.Offset + d.X, oM.Y.Scale, oM.Y.Offset + d.Y)
        savedMbPos = mb.Position
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        if mpTap then mpTap = false; if not isDr then TUI() end end
        dM = false
    end
end)
-- ==========================================
-- JANELA PRINCIPAL
-- ==========================================
local mf = C("Frame", {Size = UDim2.fromOffset(500,280), Position = UDim2.new(0.5,-250,0.5,-140), BackgroundColor3 = DB, BackgroundTransparency = 0.35, Visible = false, ClipsDescendants = true, ZIndex = 10}, sg)
C("UICorner", {CornerRadius = UDim.new(0,20)}, mf)

local tb = C("Frame", {Size = UDim2.new(1,0,0,50), BackgroundTransparency = 1, ZIndex = 11}, mf)

-- MINI POKÉMON NO PAINEL
local pokeIcon = C("ImageLabel", {
    Size = UDim2.fromOffset(36, 36),
    Position = UDim2.fromOffset(15, 7),
    BackgroundTransparency = 1,
    Image = POKEMON_ID,
    ImageTransparency = 0,
    ScaleType = Enum.ScaleType.Fit,
    ZIndex = 12
}, tb)

local tbTitle = C("TextLabel", {
    Size = UDim2.fromOffset(150, 20),
    Position = UDim2.fromOffset(58, 16),
    BackgroundTransparency = 1,
    Text = "K R L L X",
    TextColor3 = TC,
    Font = Enum.Font.GothamBlack,
    TextSize = 18,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 12
}, tb)
registrar(tbTitle, "TextColor3")

C("TextLabel", {Size = UDim2.fromOffset(250,15), Position = UDim2.fromOffset(20, 42), BackgroundTransparency = 1, Text = "MAPA: " .. mapName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 12}, tb)
local mBtn = C("TextButton", {Size = UDim2.fromOffset(34,34), Position = UDim2.new(1,-76,0,8), BackgroundTransparency = 1, Text = "-", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 24, AutoButtonColor = false, ZIndex = 12}, tb)
local cBtn = C("TextButton", {Size = UDim2.fromOffset(34,34), Position = UDim2.new(1,-40,0,8), BackgroundTransparency = 1, Text = "X", TextColor3 = TC, Font = Enum.Font.GothamBold, TextSize = 20, AutoButtonColor = false, ZIndex = 12}, tb)
registrar(cBtn, "TextColor3")
local sb = C("Frame", {Size = UDim2.new(0,130,1,-75), Position = UDim2.fromOffset(15,60), BackgroundColor3 = DB, BackgroundTransparency = 0.5, ZIndex = 11}, mf)
C("UICorner", {CornerRadius = UDim.new(0,16)}, sb)
local ca = C("Frame", {Size = UDim2.new(1,-165,1,-75), Position = UDim2.fromOffset(150,60), BackgroundColor3 = Color3.fromRGB(15,15,15), BackgroundTransparency = 0.6, ClipsDescendants = true, ZIndex = 11}, mf)
C("UICorner", {CornerRadius = UDim.new(0,16)}, ca)

-- ==========================================
-- FUNÇÃO TUI
-- ==========================================
function TUI()
    op = not op
    if op then
        mb.Visible = false
        mf.Visible = true
        mf.Position = UDim2.new(0.5,-250,1.2,0)
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5,-250,0.5,-140)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5,-250,1.2,0)})
        cT:Play()
        cT.Completed:Connect(function()
            mf.Visible = false
            mb.Visible = true
            mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.05, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = savedMbPos}):Play()
        end)
    end
end
-- ==========================================
-- ABAS
-- ==========================================
local pages = {}
local tabNames = {"CRÉDITOS", "PRINCIPAL", "ESP", "TELEPORTE", "CONFIG"}

for i, name in ipairs(tabNames) do
    local tab = C("TextButton", {Size = UDim2.new(1,-20,0,28), Position = UDim2.fromOffset(10,(i-1)*32+10), BackgroundColor3 = (i==1) and TC or Color3.fromRGB(50,50,50), BackgroundTransparency = (i==1) and 0 or 0.4, Text = name, TextColor3 = (i==1) and DB or W, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 13}, sb)
    C("UICorner", {CornerRadius = UDim.new(0,8)}, tab)
    table.insert(tabs, tab)
    local page = C("ScrollingFrame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Visible = (i==1), ZIndex = 12, ScrollBarThickness = 4, ScrollBarImageColor3 = TC, CanvasSize = UDim2.fromOffset(0,500)}, ca)
    registrar(page, "ScrollBarImageColor3")
    table.insert(pages, page)
end

local function SetT(t)
    currentTab = t
    for _, v in ipairs(tabs) do
        local a = (v == t)
        v.BackgroundColor3 = a and TC or Color3.fromRGB(50,50,50)
        v.BackgroundTransparency = a and 0 or 0.4
        v.TextColor3 = a and DB or W
    end
end

for i, tab in ipairs(tabs) do
    tab.MouseButton1Click:Connect(function()
        SetT(tab)
        for j, p in ipairs(pages) do p.Visible = (j == i) end
    end)
end
currentTab = tabs[1]

-- ==========================================
-- HELPERS
-- ==========================================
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

local function Ctg(p, t, d, y, cb, defOn)
    local f = C("Frame", {Size = UDim2.new(1,-10,0,38), Position = UDim2.fromOffset(5,y), BackgroundTransparency = 1, ZIndex = 12}, p)
    C("TextLabel", {Size = UDim2.new(1,-40,0,18), BackgroundTransparency = 1, Text = t, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 12}, f)
    C("TextLabel", {Size = UDim2.new(1,-40,0,15), Position = UDim2.fromOffset(0,16), BackgroundTransparency = 1, Text = d, TextColor3 = Color3.fromRGB(150,150,150), Font = Enum.Font.GothamMedium, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 12}, f)
    local s = C("TextButton", {Size = UDim2.fromOffset(34,16), Position = UDim2.new(1,-34,0.5,-8), BackgroundColor3 = Color3.fromRGB(60,60,60), BackgroundTransparency = 0.2, Text = "", ZIndex = 13}, f)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, s)
    local c = C("Frame", {Size = UDim2.fromOffset(12,12), Position = UDim2.new(0,2,0.5,-6), BackgroundColor3 = W, ZIndex = 14}, s)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3 = TC; c.Position = UDim2.new(1,-14,0.5,-6) end
    cb(o)
    s.MouseButton1Click:Connect(function()
        o = not o
        T:Create(s, TweenInfo.new(0.2, Enum.EasingStyle.Quart), {BackgroundColor3 = o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c, TweenInfo.new(0.2, Enum.EasingStyle.Quart), {Position = o and UDim2.new(1,-14,0.5,-6) or UDim2.new(0,2,0.5,-6)}):Play()
        cb(o)
    end)
end

local function Csl(p, t, y, mn, mx, df, cb)
    local f = C("Frame", {Size = UDim2.new(1,-10,0,42), Position = UDim2.fromOffset(5,y), BackgroundTransparency = 1, ZIndex = 12}, p)
    local l = C("TextLabel", {Size = UDim2.new(1,0,0,15), BackgroundTransparency = 1, Text = t..": "..df, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    local b = C("Frame", {Size = UDim2.new(1,0,0,12), Position = UDim2.fromOffset(0,22), BackgroundColor3 = Color3.fromRGB(60,60,60), BackgroundTransparency = 0.2, ZIndex = 13}, f)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, b)
    local fl = C("Frame", {Size = UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3 = TC, ZIndex = 14}, b)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, fl)
    registrar(fl, "BackgroundColor3")
    b.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            aS = {b = b, f = fl, l = l, m = mn, x = mx, t = t, c = cb}
            local sx = math.clamp((i.Position.X - b.AbsolutePosition.X) / b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = t .. ": " .. v
            cb(v)
        end
    end)
end
-- ==========================================
-- ABA 0: CRÉDITOS
-- ==========================================
local avBox = C("Frame", {Size = UDim2.fromOffset(80,80), Position = UDim2.fromOffset(15,15), BackgroundColor3 = W, ZIndex = 13}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0,10)}, avBox)
C("ImageLabel", {Size = UDim2.new(1,-4,1,-4), Position = UDim2.fromOffset(2,2), BackgroundTransparency = 1, Image = AI, ZIndex = 14}, avBox)
local crdBox = C("Frame", {Size = UDim2.new(1,-115,0,80), Position = UDim2.fromOffset(105,15), BackgroundColor3 = Color3.fromRGB(50,50,50), BackgroundTransparency = 0.2, ZIndex = 13}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0,10)}, crdBox)
local crdTitle = C("TextLabel", {Size = UDim2.new(1,0,0,20), Position = UDim2.fromOffset(0,8), BackgroundTransparency = 1, Text = "CRÉDITOS", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 14, ZIndex = 14}, crdBox)
registrar(crdTitle, "TextColor3")
C("TextLabel", {Size = UDim2.new(1,0,0,20), Position = UDim2.fromOffset(0,32), BackgroundTransparency = 1, Text = "criador: YGOR", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, crdBox)
C("TextLabel", {Size = UDim2.new(1,0,0,20), Position = UDim2.fromOffset(0,52), BackgroundTransparency = 1, Text = "ajudante: Vinícius", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 14}, crdBox)

local mapContainer = C("Frame", {Size = UDim2.new(1,-30,0,195), Position = UDim2.fromOffset(15,105), BackgroundColor3 = Color3.fromRGB(50,50,50), BackgroundTransparency = 0.2, ZIndex = 13}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0,10)}, mapContainer)
local mapPhotoBox = C("Frame", {Size = UDim2.new(1,-20,0,130), Position = UDim2.fromOffset(10,10), BackgroundTransparency = 1, ClipsDescendants = true, ZIndex = 14}, mapContainer)
C("UICorner", {CornerRadius = UDim.new(0,8)}, mapPhotoBox)
local mapImg = C("ImageLabel", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Crop, ZIndex = 15}, mapPhotoBox)
if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then
    mapImg.Image = "rbxthumb://type=Asset&id=" .. gameInfo.IconImageAssetId .. "&w=420&h=420"
else
    mapImg.Image = "rbxthumb://type=GameIcon&id=" .. gameId .. "&w=420&h=420"
end
C("TextLabel", {Size = UDim2.new(1,-20,0,25), Position = UDim2.fromOffset(10,145), BackgroundTransparency = 1, Text = mapName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 14}, mapContainer)
local jogadoresLabel = C("TextLabel", {Size = UDim2.new(1,-20,0,20), Position = UDim2.fromOffset(10,165), BackgroundTransparency = 1, Text = #P:GetPlayers() .. " Jogadores online", TextColor3 = TC, Font = Enum.Font.GothamMedium, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, mapContainer)
registrar(jogadoresLabel, "TextColor3")
Conectar(P.PlayerAdded, function() jogadoresLabel.Text = #P:GetPlayers() .. " Jogadores online" end)
Conectar(P.PlayerRemoving, function() jogadoresLabel.Text = #P:GetPlayers() .. " Jogadores online" end)

local infoB = C("Frame", {Size = UDim2.fromOffset(80,100), Position = UDim2.fromOffset(15,310), BackgroundColor3 = Color3.fromRGB(50,50,50), BackgroundTransparency = 0.2, ZIndex = 13}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0,10)}, infoB)
C("TextLabel", {Size = UDim2.new(1,-8,0,20), Position = UDim2.fromOffset(4,8), BackgroundTransparency = 1, Text = "Nome: " .. lp.Name, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextWrapped = true, ZIndex = 14}, infoB)
C("TextLabel", {Size = UDim2.new(1,-8,0,20), Position = UDim2.fromOffset(4,40), BackgroundTransparency = 1, Text = "Mapa: " .. mapName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextWrapped = true, ZIndex = 14}, infoB)
C("TextLabel", {Size = UDim2.new(1,-8,0,20), Position = UDim2.fromOffset(4,70), BackgroundTransparency = 1, Text = "Exec: Arceus X Neo", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextWrapped = true, ZIndex = 14}, infoB)

local tmpBox = C("Frame", {Size = UDim2.new(1,-115,0,100), Position = UDim2.fromOffset(105,310), BackgroundColor3 = Color3.fromRGB(50,50,50), BackgroundTransparency = 0.2, ZIndex = 13}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0,10)}, tmpBox)
local tmpTitle = C("TextLabel", {Size = UDim2.new(1,0,0,20), Position = UDim2.fromOffset(0,15), BackgroundTransparency = 1, Text = "TEMPO DE CRIAÇÃO", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, ZIndex = 14}, tmpBox)
registrar(tmpTitle, "TextColor3")
C("TextLabel", {Size = UDim2.new(1,-10,0,40), Position = UDim2.fromOffset(5,40), BackgroundTransparency = 1, Text = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicação.", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextWrapped = true, ZIndex = 14}, tmpBox)

-- ==========================================
-- ABA 1: PRINCIPAL
-- ==========================================
Csl(pages[2], "Velocidade", 0, 16, 150, 16, function(v)
    S.Speed = v
    local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if h then h.WalkSpeed = v end
end)
Csl(pages[2], "Pulo", 50, 50, 150, 50, function(v)
    S.Jump = v
    local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if h then h.UseJumpPower = true; h.JumpPower = v end
end)

local oldLight = nil
Ctg(pages[2], "FULLBRIGHT", "Iluminação total no mapa", 110, function(v)
    if v then
        if not oldLight then
            oldLight = {Brightness = L.Brightness, ClockTime = L.ClockTime, Ambient = L.Ambient, OutdoorAmbient = L.OutdoorAmbient}
        end
        L.Brightness = 3; L.ClockTime = 12
        L.Ambient = Color3.fromRGB(255,255,255); L.OutdoorAmbient = Color3.fromRGB(255,255,255)
    elseif oldLight then
        L.Brightness = oldLight.Brightness; L.ClockTime = oldLight.ClockTime
        L.Ambient = oldLight.Ambient; L.OutdoorAmbient = oldLight.OutdoorAmbient
        oldLight = nil
    end
end)

local noclipEnabled = false; local noclipConn = nil
Ctg(pages[2], "NOCLIP", "Atravessar paredes", 160, function(v)
    noclipEnabled = v
    if v then
        if not noclipConn then
            noclipConn = R.Stepped:Connect(function()
                if not noclipEnabled or not rodando then return end
                local c = lp.Character
                if c then
                    for _, p in ipairs(c:GetDescendants()) do
                        if p:IsA("BasePart") and p.Name ~= "HumanoidRootPart" then 
                            p.CanCollide = false 
                        end
                    end
                end
            end)
        end
    else
        if noclipConn then 
            noclipConn:Disconnect()
            noclipConn = nil 
        end
        local c = lp.Character
        if c then
            for _, p in ipairs(c:GetDescendants()) do
                if p:IsA("BasePart") then 
                    p.CanCollide = true 
                end
            end
        end
    end
end)

Conectar(R.Heartbeat, function()
    if not rodando then return end
    local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if h and h.Health > 0 then
        h.WalkSpeed = S.Speed; h.UseJumpPower = true; h.JumpPower = S.Jump
    end
end)
-- ==========================================
-- ABA 2: ESP MICKEY
-- ==========================================
local espEnabled = false; local espObjects = {}; local espLoop = false

local function clearESP()
    for _, it in ipairs(espObjects) do
        pcall(function()
            if it.highlight then it.highlight:Destroy() end
            if it.billboard then it.billboard:Destroy() end
            if it.light then it.light:Destroy() end
        end)
    end
    espObjects = {}
end

local function createESP(obj, part)
    if not obj or not obj.Parent or not part then return end
    
    local h = Instance.new("Highlight")
    h.Name = "KRLLX_MickeyHL"
    h.Adornee = obj
    h.FillColor = Color3.fromRGB(255, 0, 0)
    h.OutlineColor = Color3.fromRGB(255, 255, 255)
    h.FillTransparency = 0.3
    h.OutlineTransparency = 0
    h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    h.Parent = obj
    
    local b = Instance.new("BillboardGui")
    b.Name = "KRLLX_MickeyBB"
    b.Adornee = part
    b.Size = UDim2.fromOffset(140, 50)
    b.StudsOffset = Vector3.new(0, 5, 0)
    b.AlwaysOnTop = true
    b.Parent = part
    
    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1, 0, 1, 0)
    t.BackgroundTransparency = 1
    t.RichText = true
    t.TextStrokeTransparency = 0
    t.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    t.Font = Enum.Font.GothamBlack
    t.TextSize = 18
    t.Text = "<font color='rgb(255,0,0)'>MICKEY</font>\n<font color='rgb(255,255,255)'>0 STUDS</font>"
    t.Parent = b
    
    local luz = Instance.new("PointLight")
    luz.Name = "KRLLX_MickeyLuz"
    luz.Color = Color3.fromRGB(255, 50, 50)
    luz.Brightness = 5
    luz.Range = 25
    luz.Shadows = true
    luz.Parent = part
    
    table.insert(espObjects, {obj = obj, highlight = h, billboard = b, text = t, part = part, light = luz})
    print("🎯 ESP: Mickey marcado!")
end

local function updateESP()
    if not espEnabled then return end
    for i = #espObjects, 1, -1 do
        local it = espObjects[i]
        if not it.obj or not it.obj.Parent or not it.part or not it.part.Parent then
            pcall(function()
                if it.highlight then it.highlight:Destroy() end
                if it.billboard then it.billboard:Destroy() end
                if it.light then it.light:Destroy() end
            end)
            table.remove(espObjects, i)
        end
    end
    
    local jaTemMickey = false
    for _, e in ipairs(espObjects) do
        if e.obj and e.obj.Parent and string.lower(e.obj.Name) == "mickey" then
            jaTemMickey = true
            break
        end
    end
    if jaTemMickey then return end
    
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Model") then
            local nome = string.lower(obj.Name)
            if nome == "mickey" then
                if P:GetPlayerFromCharacter(obj) then continue end
                local part = obj:FindFirstChildWhichIsA("BasePart")
                if part then
                    createESP(obj, part)
                    return
                end
            end
        end
    end
end

Ctg(pages[3], "ESP MICKEY", "Highlight + Luz", 10, function(v)
    espEnabled = v
    if v then
        if not espLoop then
            espLoop = true
            task.spawn(function()
                while espEnabled and rodando do 
                    pcall(updateESP)
                    task.wait(0.5)
                end
                espLoop = false
            end)
        end
    else 
        clearESP() 
    end
end)

-- ESP PLAYERS (VERDE)
local espPEnabled = false; local espPObjects = {}; local espPLoop = false
local function clearPESP()
    for _, it in ipairs(espPObjects) do
        pcall(function()
            if it.highlight then it.highlight:Destroy() end
            if it.billboard then it.billboard:Destroy() end
        end)
    end
    espPObjects = {}
end

Ctg(pages[3], "ESP PLAYERS", "Marca jogadores (verde)", 60, function(v)
    espPEnabled = v
    if v then
        if not espPLoop then
            espPLoop = true
            task.spawn(function()
                while espPEnabled and rodando do
                    for i = #espPObjects, 1, -1 do
                        local it = espPObjects[i]
                        if not it.player or not it.player.Parent or not it.char or not it.char.Parent then
                            pcall(function()
                                if it.highlight then it.highlight:Destroy() end
                                if it.billboard then it.billboard:Destroy() end
                            end)
                            table.remove(espPObjects, i)
                        end
                    end
                    for _, pl in ipairs(P:GetPlayers()) do
                        if pl ~= lp and pl.Character then
                            local ja = false
                            for _, e in ipairs(espPObjects) do if e.player == pl then ja = true; break end end
                            if not ja then
                                local hrp = pl.Character:FindFirstChild("HumanoidRootPart")
                                if hrp then
                                    local h = Instance.new("Highlight")
                                    h.Adornee = pl.Character; h.FillColor = Color3.fromRGB(0,255,0); h.OutlineColor = Color3.fromRGB(255,255,255); h.FillTransparency = 0.5; h.Parent = pl.Character
                                    local b = Instance.new("BillboardGui")
                                    b.Adornee = hrp; b.Size = UDim2.fromOffset(150,45); b.StudsOffset = Vector3.new(0,3,0); b.AlwaysOnTop = true; b.Parent = hrp
                                    local t = Instance.new("TextLabel")
                                    t.Size = UDim2.new(1,0,1,0); t.BackgroundTransparency = 1; t.RichText = true
                                    t.TextStrokeTransparency = 0; t.TextStrokeColor3 = Color3.fromRGB(0,0,0); t.Font = Enum.Font.GothamBlack; t.TextSize = 16; t.Parent = b
                                    table.insert(espPObjects, {player = pl, char = pl.Character, highlight = h, billboard = b, text = t, part = hrp})
                                end
                            end
                        end
                    end
                    task.wait(0.5)
                end
                espPLoop = false
            end)
        end
    else
        clearPESP()
    end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    local myHRP = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    if espEnabled then
        for _, it in ipairs(espObjects) do
            if it.part and it.part.Parent and it.text then
                local d = math.floor((myHRP.Position - it.part.Position).Magnitude)
                it.text.Text = string.format("<font color='rgb(255,0,0)'>MICKEY</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>", d)
            end
        end
    end
    if espPEnabled then
        for _, it in ipairs(espPObjects) do
            if it.part and it.part.Parent and it.text and it.player then
                local d = math.floor((myHRP.Position - it.part.Position).Magnitude)
                it.text.Text = string.format("<font color='rgb(0,255,0)'>%s</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>", it.player.Name, d)
            end
        end
    end
end)
-- ==========================================
-- ABA 3: TELEPORTE
-- ==========================================
local savedPos = nil
local floatingTPGui = Instance.new("ScreenGui")
floatingTPGui.Name = "KRLLX_FloatingTP"; floatingTPGui.ResetOnSpawn = false; floatingTPGui.Enabled = false; floatingTPGui.DisplayOrder = 1000
floatingTPGui.Parent = pg

local floatingFrame = Instance.new("Frame")
floatingFrame.Size = UDim2.fromOffset(150,130); floatingFrame.Position = UDim2.new(0,50,0.5,-50)
floatingFrame.BackgroundColor3 = DB; floatingFrame.BackgroundTransparency = 0.2; floatingFrame.BorderSizePixel = 0; floatingFrame.Active = true
floatingFrame.Parent = floatingTPGui
Instance.new("UICorner", floatingFrame).CornerRadius = UDim.new(0,10)

local btnSaveFloat = Instance.new("TextButton")
btnSaveFloat.Size = UDim2.new(1,-10,0,35); btnSaveFloat.Position = UDim2.fromOffset(5,5)
btnSaveFloat.BackgroundColor3 = Color3.fromRGB(50,150,255); btnSaveFloat.Text = "Salvar Posição"
btnSaveFloat.TextColor3 = W; btnSaveFloat.Font = Enum.Font.GothamBold; btnSaveFloat.TextSize = 12
btnSaveFloat.Parent = floatingFrame
Instance.new("UICorner", btnSaveFloat).CornerRadius = UDim.new(0,8)

local btnTPFloat = Instance.new("TextButton")
btnTPFloat.Size = UDim2.new(1,-10,0,35); btnTPFloat.Position = UDim2.fromOffset(5,50)
btnTPFloat.BackgroundColor3 = TC; btnTPFloat.Text = "Teleportar"
btnTPFloat.TextColor3 = DB; btnTPFloat.Font = Enum.Font.GothamBold; btnTPFloat.TextSize = 12
btnTPFloat.Parent = floatingFrame
Instance.new("UICorner", btnTPFloat).CornerRadius = UDim.new(0,8)
registrar(btnTPFloat, "BackgroundColor3")

local feedbackLabel = Instance.new("TextLabel")
feedbackLabel.Size = UDim2.new(1,-10,0,30); feedbackLabel.Position = UDim2.fromOffset(5,95)
feedbackLabel.BackgroundTransparency = 1; feedbackLabel.Text = ""
feedbackLabel.TextColor3 = Color3.fromRGB(100,255,100); feedbackLabel.Font = Enum.Font.GothamBold
feedbackLabel.TextSize = 12; feedbackLabel.TextTransparency = 1; feedbackLabel.Parent = floatingFrame

local feedbackTween = nil
local function showFeedback(text, color)
    if feedbackTween then feedbackTween:Cancel() end
    feedbackLabel.Text = text; feedbackLabel.TextColor3 = color; feedbackLabel.TextTransparency = 0
    feedbackTween = T:Create(feedbackLabel, TweenInfo.new(1.5, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {TextTransparency = 1})
    feedbackTween:Play()
end

local fdrag, fstart, forigin = false, nil, nil
Conectar(floatingFrame.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fdrag = true; fstart = i.Position; forigin = floatingFrame.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fdrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - fstart
        floatingFrame.Position = UDim2.new(forigin.X.Scale, forigin.X.Offset + d.X, forigin.Y.Scale, forigin.Y.Offset + d.Y)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then fdrag = false end
end)

btnSaveFloat.MouseButton1Click:Connect(function()
    local c = lp.Character
    if c and c:FindFirstChild("HumanoidRootPart") then
        savedPos = c.HumanoidRootPart.CFrame
        showFeedback("SALVO SUA POSIÇÃO", Color3.fromRGB(100,255,100))
    end
end)
btnTPFloat.MouseButton1Click:Connect(function()
    if savedPos then
        local c = lp.Character
        if c and c:FindFirstChild("HumanoidRootPart") then
            c.HumanoidRootPart.CFrame = savedPos
            showFeedback("TELEPORTADO", TC)
        end
    else
        showFeedback("SALVE UMA POSIÇÃO", Color3.fromRGB(255,100,100))
    end
end)

Ctg(pages[4], "INTERFACE FLUTUANTE", "Botões de TP fora do painel", 10, function(v)
    floatingTPGui.Enabled = v
end)

-- ==========================================
-- ABA 4: CONFIG
-- ==========================================
Csl(pages[5], "Transparência", 10, 0, 90, 35, function(v) mf.BackgroundTransparency = v / 100 end)
Ctg(pages[5], "MOSTRAR FPS", "Liga/desliga contador", 60, function(v) fpsBox.Visible = v end, true)

local infoContainer = C("Frame", {Size = UDim2.new(1,-10,0,100), Position = UDim2.fromOffset(5,110), BackgroundColor3 = Color3.fromRGB(50,50,50), BackgroundTransparency = 0.2, ZIndex = 12}, pages[5])
C("UICorner", {CornerRadius = UDim.new(0,10)}, infoContainer)
local infoTitle = C("TextLabel", {Size = UDim2.new(1,-10,0,20), Position = UDim2.fromOffset(5,5), BackgroundTransparency = 1, Text = "INFORMAÇÕES", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 13}, infoContainer)
registrar(infoTitle, "TextColor3")
C("TextLabel", {Size = UDim2.new(1,-10,0,15), Position = UDim2.fromOffset(5,30), BackgroundTransparency = 1, Text = "Versão: V14.1", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 13}, infoContainer)
C("TextLabel", {Size = UDim2.new(1,-10,0,15), Position = UDim2.fromOffset(5,50), BackgroundTransparency = 1, Text = "Executor: Arceus X Neo", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 13}, infoContainer)
C("TextLabel", {Size = UDim2.new(1,-10,0,15), Position = UDim2.fromOffset(5,70), BackgroundTransparency = 1, Text = "Cor: Azul Claro", TextColor3 = TC, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 13}, infoContainer)
registrar(infoContainer:GetChildren()[#infoContainer:GetChildren()], "TextColor3")
-- ==========================================
-- DRAG DA JANELA
-- ==========================================
local dr, ds2, dp = false, nil, nil
Conectar(tb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = i.Position
        local function emB(b)
            local bp = b.AbsolutePosition; local bs = b.AbsoluteSize
            return pos.X >= bp.X - 8 and pos.X <= bp.X + bs.X + 8 and pos.Y >= bp.Y - 8 and pos.Y <= bp.Y + bs.Y + 8
        end
        if emB(cBtn) or emB(mBtn) then return end
        dr = true; ds2 = i.Position; dp = mf.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if dr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - ds2
        mf.Position = UDim2.new(dp.X.Scale, dp.X.Offset + d.X, dp.Y.Scale, dp.Y.Offset + d.Y)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dr = false end
end)

-- ==========================================
-- CALLBACKS
-- ==========================================
Conectar(mp.MouseButton1Click, TUI)
Conectar(mBtn.MouseButton1Click, TUI)
Conectar(U.InputBegan, function(i, gpe)
    if gpe then return end
    if i.KeyCode == Enum.KeyCode.Insert then TUI() end
end)

local cG2 = C("Frame", {Size = UDim2.fromOffset(300,180), Position = UDim2.new(0.5,-150,0.5,-90), BackgroundColor3 = DB, BackgroundTransparency = 0.1, Visible = false, ZIndex = 10000}, sg)
C("UICorner", {CornerRadius = UDim.new(0,16)}, cG2)
local cG2Stroke = C("UIStroke", {Color = TC, Thickness = 1.5}, cG2)
registrar(cG2Stroke, "Color")
C("TextLabel", {Size = UDim2.new(1,-20,0,60), Position = UDim2.fromOffset(10,10), BackgroundTransparency = 1, Text = "FECHAR O K R L L X?", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 15, TextWrapped = true, ZIndex = 10001, TextXAlignment = Enum.TextXAlignment.Center}, cG2)
local yB = C("TextButton", {Size = UDim2.fromOffset(110,35), Position = UDim2.new(0,20,1,-50), BackgroundTransparency = 1, Text = "SIM", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 16, ZIndex = 10001}, cG2)
registrar(yB, "TextColor3")
local nB = C("TextButton", {Size = UDim2.fromOffset(110,35), Position = UDim2.new(1,-130,1,-50), BackgroundTransparency = 1, Text = "NÃO", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 16, ZIndex = 10001}, cG2)

Conectar(cBtn.MouseButton1Click, function()
    cG2.Visible = true
    cG2.Position = UDim2.new(0.5,-150,1.2,0)
    T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5,-150,0.5,-90)}):Play()
end)
Conectar(nB.MouseButton1Click, function()
    local cT = T:Create(cG2, TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5,-150,1.2,0)})
    cT:Play(); cT.Completed:Connect(function() cG2.Visible = false end)
end)

Conectar(yB.MouseButton1Click, function()
    Limpar()
    pcall(function()
        local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed = 16; h.UseJumpPower = true; h.JumpPower = 50 end
    end)
    pcall(function()
        if oldLight then
            L.Brightness = oldLight.Brightness; L.ClockTime = oldLight.ClockTime
            L.Ambient = oldLight.Ambient; L.OutdoorAmbient = oldLight.OutdoorAmbient
        end
    end)
    pcall(function() if noclipConn then noclipConn:Disconnect() end end)
    pcall(clearESP)
    pcall(clearPESP)
    pcall(function() if floatingTPGui then floatingTPGui:Destroy() end end)
    pcall(function() if feedbackTween then feedbackTween:Cancel() end end)
    pcall(function() sg:Destroy() end)
end)

-- ==========================================
-- SPLASH ANIMATION (POKÉMON NA DIREITA, LONGE DO KRLL)
-- ==========================================
task.spawn(function()
    local ok, err = pcall(function()
        -- 1. Brilhos LED aparecem
        T:Create(splashFrame, TweenInfo.new(1.0, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.3}):Play()
        task.wait(1.0)
        T:Create(gTop, TweenInfo.new(1.0, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.0, Enum.EasingStyle.Sine), {BackgroundTransparency = 0.2}):Play()
        task.wait(1.0)
        
        -- 2. Nome do script sobe para o centro
        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait(); task.wait(0.5)
        
        -- 3. Nome do script vai para a ESQUERDA (0.25)
        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)

        -- 4. POKÉMON sobe na DIREITA (0.75) - bem longe do KRLL
        local pokeUp = T:Create(pokemonImg, TweenInfo.new(1.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.75, 0, 0.5, 0)})
        pokeUp:Play(); pokeUp.Completed:Wait()
        
        task.wait(2.5) -- Fica alguns instantes no meio (lado direito)
        
        -- 5. Pokémon sobe e some pela parte de cima (lado direito)
        local pokeOut = T:Create(pokemonImg, TweenInfo.new(1.0, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Position = UDim2.new(0.75, 0, -0.5, 0)})
        pokeOut:Play(); pokeOut.Completed:Wait()
        task.wait(0.5)
        
        -- 6. Nome do script volta para o centro
        local tw3 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(0.8)
        
        -- 7. Tudo sobe e desaparece
        local fadeOut = 1.2
        T:Create(gTop, TweenInfo.new(fadeOut), {BackgroundTransparency = 1}):Play()
        T:Create(gBot, TweenInfo.new(fadeOut), {BackgroundTransparency = 1}):Play()
        T:Create(splashFrame, TweenInfo.new(fadeOut), {BackgroundTransparency = 1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(fadeOut, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(fadeOut)
        
        splashFrame:Destroy()
    end)
    
    if not ok then pcall(function() splashFrame:Destroy() end) end
    TUI()
    print("✅ K R L L X V14.1 AZUL CLARO COM POKÉMON PRONTO!")
end)
