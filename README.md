--[[
    ================================================================
     K R L L X  V14.6 (RATO) — SCRIPT UNIFICADO
    ----------------------------------------------------------------
    ✔ Cor Azul Claro (100, 200, 255)
    ✔ Splash Screen com Pokémon maior (sobe e desce do chão)
    ✔ Banner substituído pela imagem personalizada
    ✔ Menu consertado (Animação reta)
    ✔ NOVO ESP RATO com Highlight, aviso de segurança e loop otimizado
    ================================================================
]]

print("🟣 K R L L X V14.6 — Iniciando...")

-- ================================================================
-- SPLASH SCREEN
-- ================================================================
pcall(function()
    local P, T = game:GetService("Players"), game:GetService("TweenService")
    local lp = P.LocalPlayer
    local pg = lp:WaitForChild("PlayerGui")

    local splashActive = true
    local activeTweens = {}

    local function TrackTween(tw)
        table.insert(activeTweens, tw)
        return tw
    end
    local function CancelAllTweens()
        for _, tw in ipairs(activeTweens) do
            pcall(function() tw:Cancel() end)
        end
        activeTweens = {}
    end

    pcall(function()
        if pg:FindFirstChild("KRLLX_Splash") then pg.KRLLX_Splash:Destroy() end
        local h = gethui and gethui()
        if h and h:FindFirstChild("KRLLX_Splash") then h.KRLLX_Splash:Destroy() end
    end)

    local sg = Instance.new("ScreenGui")
    sg.Name = "KRLLX_Splash"
    sg.IgnoreGuiInset = true
    sg.ResetOnSpawn = false
    sg.DisplayOrder = 999

    local hui = nil
    pcall(function() hui = gethui() end)
    if hui and typeof(hui) == "Instance" then sg.Parent = hui else sg.Parent = pg end

    local function C(c, p, f)
        local o = Instance.new(c)
        for k, v in pairs(p) do o[k] = v end
        o.Parent = f
        return o
    end

    local TC = Color3.fromRGB(100, 200, 255)
    local W  = Color3.new(1, 1, 1)
    local POKEMON_ID = "rbxassetid://109702610166327"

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

    local lc = C("Frame", {Size=UDim2.fromOffset(300,120), Position=UDim2.new(0.5, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
    C("TextLabel", {Size=UDim2.new(1,0,0,75), BackgroundTransparency=1, Text="KRLL X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=70, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
    C("TextLabel", {Size=UDim2.new(1,0,0,50), Position=UDim2.new(0,0,0,70), BackgroundTransparency=1, Text="NOVO", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=45, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

    local poke = C("ImageLabel", {
        Size=UDim2.fromOffset(240, 240),
        Position=UDim2.new(0.75, 0, 1.5, 0),
        AnchorPoint=Vector2.new(0.5, 0.5),
        BackgroundTransparency=1,
        Image=POKEMON_ID,
        ScaleType=Enum.ScaleType.Fit,
        ZIndex=10004
    }, ig)

    task.spawn(function()
        local sucesso = pcall(function()
            TrackTween(T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3})):Play()
            task.wait(1.5)

            TrackTween(T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2})):Play()
            TrackTween(T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2})):Play()
            task.wait(2.0)

            task.spawn(function()
                while splashActive and ig.Parent do
                    TrackTween(T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6})):Play()
                    TrackTween(T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6})):Play()
                    task.wait(1.5)
                    if not splashActive then break end
                    TrackTween(T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2})):Play()
                    TrackTween(T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2})):Play()
                    task.wait(1.5)
                end
            end)

            local tw1 = TrackTween(T:Create(lc, TweenInfo.new(1, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)}))
            tw1:Play(); tw1.Completed:Wait()
            task.wait(1.0)

            local tw2 = TrackTween(T:Create(lc, TweenInfo.new(1.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)}))
            tw2:Play(); tw2.Completed:Wait()

            local twUp = TrackTween(T:Create(poke, TweenInfo.new(1.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.75, 0, 0.5, 0)}))
            twUp:Play(); twUp.Completed:Wait()

            task.wait(3.0)

            local twDown = TrackTween(T:Create(poke, TweenInfo.new(1.5, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.75, 0, 1.5, 0)}))
            twDown:Play(); twDown.Completed:Wait()

            local tw3 = TrackTween(T:Create(lc, TweenInfo.new(1.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)}))
            tw3:Play(); tw3.Completed:Wait()

            splashActive = false
            task.wait(0.2)

            local fadeTime = 1.5
            TrackTween(T:Create(gTop, TweenInfo.new(fadeTime), {BackgroundTransparency=1})):Play()
            TrackTween(T:Create(gBot, TweenInfo.new(fadeTime), {BackgroundTransparency=1})):Play()
            TrackTween(T:Create(ig, TweenInfo.new(fadeTime), {BackgroundTransparency=1})):Play()
            TrackTween(T:Create(lc, TweenInfo.new(fadeTime, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})):Play()
            task.wait(fadeTime)
        end)

        splashActive = false
        CancelAllTweens()
        pcall(function() if sg then sg:Destroy() end end)
        if not sucesso then warn("[KRLLX_Splash] animação interrompida.") end
    end)
end)

-- ================================================================
-- SCRIPT PRINCIPAL (INÍCIO)
-- ================================================================
print("🟢 K R L L X V14.6 — Carregando menu...")

local ok, err = pcall(function()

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
local menuOpen = false
local animating = false
local currentTweens = {}

local noclipConn = nil
local noclipOriginalStates = {}
local oldLight = nil
local savedPos = nil
local tpButtons = {}
local espPlayers = {}
local aS = nil

local tbDrag = false
local tbStartPos = nil
local tbOrigPos = nil

local dr, ds2, dp = false, nil, nil

local TC = Color3.fromRGB(100, 200, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)

local POKEMON_ID = "rbxassetid://109702610166327"
local ICON_OLHO = "rbxassetid://109715023501388"
local ICON_PESSOA = "rbxassetid://112583377525392"
local ICON_ESPADA = "rbxassetid://73672364355291"
local ICON_ENGRENAGEM = "rbxassetid://109756843849644"
local ICON_COROA = "rbxassetid://119682466861070"

local S = {Speed = 16, Jump = 50, Noclip = false, Fullbright = false, ESP = false, ESPPlayers = false}
local tabs = {}
local pages = {}

local mapName = game.Name
local gameId = game.PlaceId
pcall(function()
    local info = MS:GetProductInfo(gameId)
    if info and info.Name and info.Name ~= "" then
        mapName = info.Name
    end
end)

local AI = "rbxthumb://type=Avatar&id=" .. lp.UserId .. "&w=420&h=420"

local function detectarExecutor()
    local genv = getgenv and getgenv() or _G
    if genv.Delta or genv.delta or (getexecutorname and string.find(string.lower(getexecutorname()), "delta")) then return "Delta" end
    if genv.fluxus or genv.Fluxus or (getexecutorname and string.find(string.lower(getexecutorname()), "fluxus")) then return "Fluxus" end
    if genv.arceus or genv.Arceus or (getexecutorname and string.find(string.lower(getexecutorname()), "arceus")) then return "Arceus X" end
    if genv.krnl or genv.Krnl or (getexecutorname and string.find(string.lower(getexecutorname()), "krnl")) then return "Krnl" end
    if genv.synapse or genv.Synapse or (getexecutorname and string.find(string.lower(getexecutorname()), "synapse")) then return "Synapse X" end
    if genv.hydroxide or (getexecutorname and string.find(string.lower(getexecutorname()), "hydroxide")) then return "Hydroxide" end
    if genv.electron or (getexecutorname and string.find(string.lower(getexecutorname()), "electron")) then return "Electron" end
    if genv.solara or (getexecutorname and string.find(string.lower(getexecutorname()), "solara")) then return "Solara" end
    if genv.codex or (getexecutorname and string.find(string.lower(getexecutorname()), "codex")) then return "Codex" end
    if genv.fallen or (getexecutorname and string.find(string.lower(getexecutorname()), "fallen")) then return "Fallenscript" end
    if hookfunction and getrawmetatable then return "Script-Ware" end
    if getexecutorname then
        local nome = getexecutorname()
        if nome and nome ~= "" then return nome end
    end
    return "Desconhecido"
end

local executorName = detectarExecutor()
local playerName = lp.DisplayName or lp.Name
local function Conectar(ev, fn)
    local c = ev:Connect(fn)
    table.insert(Conexoes, c)
    return c
end

local function stopAllTweens()
    for _, tw in ipairs(currentTweens) do
        pcall(function() tw:Cancel() end)
    end
    currentTweens = {}
end

local function addTween(tw)
    table.insert(currentTweens, tw)
    return tw
end

local function Limpar()
    rodando = false
    for _, c in ipairs(Conexoes) do
        if c and typeof(c) == "RBXScriptConnection" then c:Disconnect() end
    end
    Conexoes = {}
    stopAllTweens()
end

pcall(function()
    if pg:FindFirstChild("GameUI_Mobile") then pg.GameUI_Mobile:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "GameUI_Mobile"
sg.ResetOnSpawn = false
sg.DisplayOrder = 10
sg.IgnoreGuiInset = true
sg.Parent = pg

local function C(cl, pr, pa)
    local o = Instance.new(cl)
    for k, v in pairs(pr) do o[k] = v end
    o.Parent = pa
    return o
end

local mf = C("Frame", {
    Size = UDim2.fromOffset(500, 280),
    Position = UDim2.new(0.5, 0, 1.5, 0),
    AnchorPoint = Vector2.new(0.5, 0.5),
    BackgroundColor3 = DB,
    BackgroundTransparency = 0.35,
    Visible = false,
    ZIndex = 10
}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 20)}, mf)

local tb = C("Frame", {
    Size = UDim2.new(1, 0, 0, 50),
    BackgroundTransparency = 1,
    ZIndex = 11
}, mf)

C("ImageLabel", {
    Size = UDim2.fromOffset(36, 36),
    Position = UDim2.fromOffset(15, 7),
    BackgroundTransparency = 1,
    Image = POKEMON_ID,
    ScaleType = Enum.ScaleType.Fit,
    ZIndex = 12
}, tb)

C("TextLabel", {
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

C("TextLabel", {
    Size = UDim2.fromOffset(250, 15),
    Position = UDim2.fromOffset(20, 42),
    BackgroundTransparency = 1,
    Text = "MAPA: " .. mapName,
    TextColor3 = W,
    Font = Enum.Font.GothamBold,
    TextSize = 10,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 12
}, tb)

local mBtn = C("TextButton", {
    Size = UDim2.fromOffset(34, 34),
    Position = UDim2.new(1, -76, 0, 8),
    BackgroundTransparency = 1,
    Text = "-",
    TextColor3 = W,
    Font = Enum.Font.GothamBold,
    TextSize = 24,
    ZIndex = 12
}, tb)

-- X Branco
local cBtn = C("TextButton", {
    Size = UDim2.fromOffset(34, 34),
    Position = UDim2.new(1, -40, 0, 8),
    BackgroundTransparency = 1,
    Text = "X",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamBold,
    TextSize = 20,
    ZIndex = 12
}, tb)

local sb = C("Frame", {
    Size = UDim2.new(0, 130, 1, -75),
    Position = UDim2.fromOffset(15, 60),
    BackgroundColor3 = DB,
    BackgroundTransparency = 0.5,
    ZIndex = 11
}, mf)
C("UICorner", {CornerRadius = UDim.new(0, 16)}, sb)

local ca = C("Frame", {
    Size = UDim2.new(1, -165, 1, -75),
    Position = UDim2.fromOffset(150, 60),
    BackgroundColor3 = Color3.fromRGB(15, 15, 15),
    BackgroundTransparency = 0.6,
    ZIndex = 11
}, mf)
C("UICorner", {CornerRadius = UDim.new(0, 16)}, ca)

local topBar = C("Frame", {
    Size = UDim2.new(0.50, 0, 0, 22),
    Position = UDim2.new(0.5, 0, 0, -40),
    AnchorPoint = Vector2.new(0.5, 0),
    BackgroundColor3 = DB,
    BackgroundTransparency = 0.15,
    ZIndex = 20,
    Visible = true,
    Active = true
}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 11)}, topBar)

C("TextLabel", {
    Size = UDim2.new(0.30, 0, 1, 0),
    Position = UDim2.fromOffset(8, 0),
    BackgroundTransparency = 1,
    Text = "V14.6",
    TextColor3 = TC,
    Font = Enum.Font.GothamBold,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 21
}, topBar)

C("TextLabel", {
    Size = UDim2.new(0.45, 0, 1, 0),
    Position = UDim2.new(0.30, 0, 0, 0),
    BackgroundTransparency = 1,
    Text = "KRLL X",
    TextColor3 = W,
    Font = Enum.Font.GothamBlack,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Center,
    ZIndex = 21
}, topBar)

local menuBtn = C("TextButton", {
    Size = UDim2.new(0.25, 0, 1, 0),
    Position = UDim2.new(0.75, 0, 0, 0),
    BackgroundTransparency = 1,
    Text = "",
    ZIndex = 22
}, topBar)

local barsContainer = C("Frame", {
    Size = UDim2.fromOffset(14, 10),
    Position = UDim2.new(0.5, -7, 0.5, -5),
    BackgroundTransparency = 1,
    ZIndex = 22
}, menuBtn)

for i = 0, 2 do
    C("Frame", {
        Size = UDim2.fromOffset(14, 2),
        Position = UDim2.fromOffset(0, i * 4),
        BackgroundColor3 = W,
        ZIndex = 22
    }, barsContainer)
end

local function estaNaBarra(pos)
    if not topBar.Visible then return false end
    local ap = topBar.AbsolutePosition
    local as = topBar.AbsoluteSize
    return pos.X >= ap.X - 12 and pos.X <= ap.X + as.X + 12 and pos.Y >= ap.Y - 12 and pos.Y <= ap.Y + as.Y + 12
end

local function estaNoMenuBtn(pos)
    local mp = menuBtn.AbsolutePosition
    local ms = menuBtn.AbsoluteSize
    return pos.X >= mp.X and pos.X <= mp.X + ms.X and pos.Y >= mp.Y and pos.Y <= mp.Y + ms.Y
end

Conectar(U.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = Vector2.new(i.Position.X, i.Position.Y)
        if estaNaBarra(pos) and not estaNoMenuBtn(pos) then
            tbDrag = true
            tbStartPos = pos
            tbOrigPos = topBar.Position
        end
    end
end)

Conectar(U.InputChanged, function(i)
    if tbDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local pos = Vector2.new(i.Position.X, i.Position.Y)
        local delta = pos - tbStartPos
        topBar.Position = UDim2.new(
            tbOrigPos.X.Scale,
            tbOrigPos.X.Offset + delta.X,
            tbOrigPos.Y.Scale,
            tbOrigPos.Y.Offset + delta.Y
        )
    end
end)

Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        tbDrag = false
    end
end)

local topBarPosNormal = UDim2.new(0.5, 0, 0, 10)
local topBarPosHidden = UDim2.new(0.5, 0, 0, -40)

local menuPosNormal = UDim2.new(0.5, 0, 0.5, 0)
local menuPosHidden = UDim2.new(0.5, 0, 1.5, 0)

local function openMenu()
    if menuOpen or animating then return end
    menuOpen = true
    animating = true
    stopAllTweens()

    if topBar.Position.Y.Offset > -30 then
        topBarPosNormal = topBar.Position
    end

    local twBar = addTween(T:Create(topBar, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        Position = topBarPosHidden
    }))
    twBar:Play()

    twBar.Completed:Connect(function(state)
        if state ~= Enum.PlaybackState.Completed then return end
        if not menuOpen then animating = false; return end
        topBar.Visible = false

        mf.Visible = true
        mf.Position = menuPosHidden
        local twMenu = addTween(T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
            Position = menuPosNormal
        }))
        twMenu:Play()

        twMenu.Completed:Connect(function()
            animating = false
        end)
    end)
end

local function closeMenu()
    if not menuOpen or animating then return end
    menuOpen = false
    animating = true
    stopAllTweens()

    local twMenu = addTween(T:Create(mf, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        Position = menuPosHidden
    }))
    twMenu:Play()

    twMenu.Completed:Connect(function(state)
        if state ~= Enum.PlaybackState.Completed then return end
        if menuOpen then animating = false; return end
        mf.Visible = false

        topBar.Visible = true
        topBar.Position = topBarPosHidden
        local twBar = addTween(T:Create(topBar, TweenInfo.new(0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
            Position = topBarPosNormal
        }))
        twBar:Play()

        twBar.Completed:Connect(function()
            animating = false
        end)
    end)
end

Conectar(menuBtn.MouseButton1Click, function()
    openMenu()
end)
local tabData = {
    {"CRÉDITOS", ICON_COROA},
    {"PRINCIPAL", ICON_ESPADA},
    {"ESP", ICON_OLHO},
    {"TELEPORTE", ICON_PESSOA},
    {"CONFIG", ICON_ENGRENAGEM},
}

for i, data in ipairs(tabData) do
    local name = data[1]
    local icon = data[2]

    local tab = C("TextButton", {
        Size = UDim2.new(1, -20, 0, 28),
        Position = UDim2.fromOffset(10, (i-1)*32+10),
        BackgroundColor3 = (i==1) and TC or Color3.fromRGB(50,50,50),
        BackgroundTransparency = (i==1) and 0 or 0.4,
        Text = name,
        TextColor3 = (i==1) and DB or W,
        Font = Enum.Font.GothamBlack,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Center,
        ZIndex = 13
    }, sb)
    C("UICorner", {CornerRadius = UDim.new(0, 8)}, tab)

    if icon then
        C("ImageLabel", {
            Size = UDim2.fromOffset(18, 18),
            Position = UDim2.fromOffset(8, 5),
            BackgroundTransparency = 1,
            Image = icon,
            ScaleType = Enum.ScaleType.Fit,
            ZIndex = 14
        }, tab)
    end

    table.insert(tabs, tab)

    local page = C("ScrollingFrame", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Visible = (i==1),
        ZIndex = 12,
        ScrollBarThickness = 4,
        ScrollBarImageColor3 = TC,
        CanvasSize = UDim2.fromOffset(0, 500)
    }, ca)
    table.insert(pages, page)
end

local function SetT(t)
    for _, v in ipairs(tabs) do
        local a = (v == t)
        v.BackgroundColor3 = a and TC or Color3.fromRGB(50,50,50)
        v.BackgroundTransparency = a and 0 or 0.4
        v.TextColor3 = a and DB or W
    end
end

for i, tab in ipairs(tabs) do
    Conectar(tab.MouseButton1Click, function()
        SetT(tab)
        for j, p in ipairs(pages) do p.Visible = (j == i) end
    end)
end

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
    C("TextLabel", {Size = UDim2.new(1,-40,0,18), BackgroundTransparency = 1, Text = t, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    C("TextLabel", {Size = UDim2.new(1,-40,0,15), Position = UDim2.fromOffset(0,16), BackgroundTransparency = 1, Text = d, TextColor3 = Color3.fromRGB(150,150,150), Font = Enum.Font.GothamMedium, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 12}, f)
    local s = C("TextButton", {Size = UDim2.fromOffset(34,16), Position = UDim2.new(1,-34,0.5,-8), BackgroundColor3 = Color3.fromRGB(60,60,60), BackgroundTransparency = 0.2, Text = "", ZIndex = 13}, f)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, s)
    local c = C("Frame", {Size = UDim2.fromOffset(12,12), Position = UDim2.new(0,2,0.5,-6), BackgroundColor3 = W, ZIndex = 14}, s)
    C("UICorner", {CornerRadius = UDim.new(1,0)}, c)

    local o = defOn or false
    if o then s.BackgroundColor3 = TC; c.Position = UDim2.new(1,-14,0.5,-6) end
    cb(o)

    Conectar(s.MouseButton1Click, function()
        o = not o
        addTween(T:Create(s, TweenInfo.new(0.2), {BackgroundColor3 = o and TC or Color3.fromRGB(60,60,60)})):Play()
        addTween(T:Create(c, TweenInfo.new(0.2), {Position = o and UDim2.new(1,-14,0.5,-6) or UDim2.new(0,2,0.5,-6)})):Play()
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

    Conectar(b.InputBegan, function(i)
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

local avBox = C("Frame", {
    Size = UDim2.fromOffset(60, 60),
    Position = UDim2.fromOffset(10, 10),
    BackgroundColor3 = Color3.fromRGB(255, 255, 255),
    ZIndex = 13
}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0, 10)}, avBox)
C("ImageLabel", {
    Size = UDim2.new(1, -4, 1, -4),
    Position = UDim2.fromOffset(2, 2),
    BackgroundTransparency = 1,
    Image = AI,
    ScaleType = Enum.ScaleType.Crop,
    ZIndex = 14
}, avBox)

local crdBox = C("Frame", {
    Size = UDim2.fromOffset(100, 60),
    Position = UDim2.fromOffset(75, 10),
    BackgroundColor3 = Color3.fromRGB(45, 45, 45),
    BackgroundTransparency = 0.3,
    ZIndex = 13
}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0, 10)}, crdBox)

C("TextLabel", {Size = UDim2.new(1, 0, 0, 18), Position = UDim2.fromOffset(0, 4), BackgroundTransparency = 1, Text = "CRÉDITOS", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 11, ZIndex = 14}, crdBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 18), Position = UDim2.fromOffset(0, 22), BackgroundTransparency = 1, Text = "criador: YGOR", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, ZIndex = 14}, crdBox)
C("TextLabel", {Size = UDim2.new(1, 0, 0, 18), Position = UDim2.fromOffset(0, 40), BackgroundTransparency = 1, Text = "ajudante: Vinícius", TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, ZIndex = 14}, crdBox)

local infoBox = C("Frame", {
    Size = UDim2.fromOffset(150, 60),
    Position = UDim2.fromOffset(180, 10),
    BackgroundColor3 = Color3.fromRGB(45, 45, 45),
    BackgroundTransparency = 0.3,
    ZIndex = 13
}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0, 10)}, infoBox)

C("TextLabel", {Size = UDim2.new(1, -8, 0, 18), Position = UDim2.fromOffset(6, 4), BackgroundTransparency = 1, Text = "NOME: " .. playerName, TextColor3 = TC, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)
C("TextLabel", {Size = UDim2.new(1, -8, 0, 18), Position = UDim2.fromOffset(6, 22), BackgroundTransparency = 1, Text = "EXECUTOR: " .. executorName, TextColor3 = Color3.fromRGB(255, 200, 50), Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)
C("TextLabel", {Size = UDim2.new(1, -8, 0, 18), Position = UDim2.fromOffset(6, 40), BackgroundTransparency = 1, Text = "MAPA: " .. mapName, TextColor3 = W, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 14}, infoBox)

local mapBox = C("Frame", {
    Size = UDim2.new(1, -20, 0, 100),
    Position = UDim2.fromOffset(10, 75),
    BackgroundColor3 = Color3.fromRGB(30, 30, 30),
    BackgroundTransparency = 0.2,
    ZIndex = 13
}, pages[1])
C("UICorner", {CornerRadius = UDim.new(0, 10)}, mapBox)

C("TextLabel", {Size = UDim2.new(1, 0, 0, 16), Position = UDim2.fromOffset(0, 2), BackgroundTransparency = 1, Text = "MAPA ATUAL", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 10, ZIndex = 14}, mapBox)

-- Banner customizado via ID
local mapImage = "rbxassetid://110884865727693"
local bannerImg = C("ImageLabel", {
    Size = UDim2.new(1, -12, 1, -20),
    Position = UDim2.fromOffset(6, 17),
    BackgroundTransparency = 1,
    Image = mapImage,
    ScaleType = Enum.ScaleType.Crop,
    ZIndex = 14
}, mapBox)
Csl(pages[2], "Velocidade", 0, 16, 150, 16, function(v) 
    S.Speed = v 
    local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if h then h.WalkSpeed = v end
end)

Csl(pages[2], "Pulo", 50, 50, 150, 50, function(v) 
    S.Jump = v 
    local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
    if h then
        if h.UseJumpPower then
            h.JumpPower = v
        else
            h.JumpHeight = v / 5
        end
    end
end)

Ctg(pages[2], "FULLBRIGHT", "Iluminação total", 110, function(v)
    S.Fullbright = v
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

Ctg(pages[2], "NOCLIP", "Atravessar paredes", 160, function(v)
    S.Noclip = v
    if v then
        if not noclipConn then
            noclipConn = R.Stepped:Connect(function()
                if not S.Noclip or not rodando then return end
                local c = lp.Character
                if c then
                    for _, p in ipairs(c:GetDescendants()) do
                        if p:IsA("BasePart") and p.Name ~= "HumanoidRootPart" then
                            if not noclipOriginalStates[p] then
                                noclipOriginalStates[p] = p.CanCollide
                            end
                            p.CanCollide = false
                        end
                    end
                end
            end)
        end
    else
        if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
        for part, originalState in pairs(noclipOriginalStates) do
            if part and part.Parent then
                pcall(function() part.CanCollide = originalState end)
            end
        end
        noclipOriginalStates = {}
    end
end)

Conectar(lp.CharacterAdded, function(char)
    local h = char:WaitForChild("Humanoid", 5)
    if h then
        task.wait(0.5)
        h.WalkSpeed = S.Speed
        if h.UseJumpPower then
            h.JumpPower = S.Jump
        else
            h.JumpHeight = S.Jump / 5
        end
    end
end)

-- ==========================================
-- ABA ESP (ESP RATO COM AVISO)
-- ==========================================
local espRatoEnabled = false
local espRatoObjects = {}
local espRatoConnection = nil
local espWarningText = "se você ver dois Mikey marcado, o que sempre fica parado é uma segurança do mapa pra não tomar ban."

local function clearESP_Rato()
    for _, item in ipairs(espRatoObjects) do
        if item.highlight then item.highlight:Destroy() end
        if item.billboard then item.billboard:Destroy() end
    end
    espRatoObjects = {}
end

local function createESPForObject(obj, targetPart)
    if not obj or not obj.Parent or not targetPart then return end
    
    local highlight = Instance.new("Highlight")
    highlight.Name = "RatoESP_Highlight"
    highlight.Adornee = obj
    highlight.FillColor = Color3.fromRGB(255, 0, 0)
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.5
    highlight.Parent = obj

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "RatoESP_Billboard"
    billboard.Adornee = targetPart
    billboard.Size = UDim2.new(0, 200, 0, 70)
    billboard.StudsOffset = Vector3.new(0, 2, 0)
    billboard.AlwaysOnTop = true
    billboard.Parent = targetPart
    
    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, 0, 1, 0)
    textLabel.BackgroundTransparency = 1
    textLabel.RichText = true
    textLabel.TextWrapped = true
    textLabel.Text = "<font color='rgb(255,0,0)'>RATO</font>\n<font color='rgb(255,255,255)'>0 STUDS</font>\n<font color='rgb(255,255,0)'>" .. espWarningText .. "</font>"
    textLabel.TextStrokeTransparency = 0
    textLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    textLabel.Font = Enum.Font.GothamBold
    textLabel.TextSize = 12
    textLabel.Parent = billboard
    
    table.insert(espRatoObjects, {obj = obj, highlight = highlight, billboard = billboard, text = textLabel, part = targetPart})
end

local function updateESP_Rato()
    if not espRatoEnabled then return end
    
    for i = #espRatoObjects, 1, -1 do
        if not espRatoObjects[i].obj or not espRatoObjects[i].obj.Parent or not espRatoObjects[i].part or not espRatoObjects[i].part.Parent then
            if espRatoObjects[i].highlight then espRatoObjects[i].highlight:Destroy() end
            if espRatoObjects[i].billboard then espRatoObjects[i].billboard:Destroy() end
            table.remove(espRatoObjects, i)
        end
    end

    local keywords = {"mickey", "rato"}
    local ignoreKeywords = {"ship", "boat", "deck", "door", "wall", "crate", "window", "rope", "anchor", "steam", "wheel", "floor", "ceiling", "prop", "decoration", "railing"}
    
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Model") then
            local nameLower = string.lower(obj.Name)
            local isTarget = false
            local isProp = false
            
            for _, kw in ipairs(keywords) do
                if string.find(nameLower, kw) then isTarget = true; break end
            end
            
            if isTarget then
                for _, kw in ipairs(ignoreKeywords) do
                    if string.find(nameLower, kw) then isProp = true; break end
                end
                
                if not isProp and not P:GetPlayerFromCharacter(obj) then
                    local already = false
                    for _, e in ipairs(espRatoObjects) do 
                        if e.obj == obj then already = true; break end 
                    end
                    
                    if not already then
                        local targetPart = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head") or obj:FindFirstChild("Torso") or obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")
                        if targetPart then 
                            createESPForObject(obj, targetPart) 
                        end
                    end
                end
            end
        end
    end
end

Ctg(pages[3], "ESP RATO (MICKEY)", "Marca o monstro com nome e distância", 10, function(v)
    S.ESP = v
    espRatoEnabled = v
    if v then
        if not espRatoConnection then
            espRatoConnection = task.spawn(function()
                while espRatoEnabled and rodando do
                    updateESP_Rato()
                    task.wait(1)
                end
            end)
        end
    else
        clearESP_Rato()
        if espRatoConnection then 
            task.cancel(espRatoConnection)
            espRatoConnection = nil 
        end
    end
end)

-- ==========================================
-- ESP PLAYERS
-- ==========================================
local function clearESPPlayers()
    for _, it in ipairs(espPlayers) do
        pcall(function() if it.billboard then it.billboard:Destroy() end end)
    end
    espPlayers = {}
end

local function createESPPlayer(player, part)
    if not player or not part then return end
    local b = Instance.new("BillboardGui")
    b.Adornee = part
    b.Size = UDim2.fromOffset(120, 40)
    b.StudsOffset = Vector3.new(0, 4, 0)
    b.AlwaysOnTop = true
    b.Parent = part
    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1, 0, 1, 0)
    t.BackgroundTransparency = 1
    t.RichText = true
    t.TextStrokeTransparency = 0.3
    t.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    t.Font = Enum.Font.GothamBold
    t.TextSize = 14
    t.Text = "<font color='rgb(100,200,255)'>" .. player.DisplayName .. "</font>\n<font color='rgb(255,255,255)'>0 STUDS</font>"
    t.Parent = b
    table.insert(espPlayers, {player = player, billboard = b, text = t, part = part})
end

local function updateESPPlayers()
    if not S.ESPPlayers then return end
    for i = #espPlayers, 1, -1 do
        local it = espPlayers[i]
        if not it.player or not it.player.Parent or not it.part or not it.part.Parent then
            pcall(function() if it.billboard then it.billboard:Destroy() end end)
            table.remove(espPlayers, i)
        end
    end
    local existingPlayers = {}
    for _, it in ipairs(espPlayers) do
        if it.player then existingPlayers[it.player] = true end
    end
    for _, player in ipairs(P:GetPlayers()) do
        if player ~= lp and not existingPlayers[player] then
            local char = player.Character
            if char then
                local hrp = char:FindFirstChild("HumanoidRootPart")
                if hrp then
                    createESPPlayer(player, hrp)
                end
            end
        end
    end
end

Ctg(pages[3], "ESP PLAYERS", "Nome + Studs (sem luz)", 55, function(v)
    S.ESPPlayers = v
    if not v then clearESPPlayers() end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    local myHRP = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    
    if espRatoEnabled and myHRP then
        for _, item in ipairs(espRatoObjects) do
            if item.part and item.part.Parent and item.text then
                local dist = math.floor((myHRP.Position - item.part.Position).Magnitude)
                item.text.Text = string.format("<font color='rgb(255,0,0)'>RATO</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>\n<font color='rgb(255,255,0)'>%s</font>", dist, espWarningText)
            end
        end
    end

    if S.ESPPlayers then
        pcall(updateESPPlayers)
        if myHRP then
            for _, it in ipairs(espPlayers) do
                if it.part and it.part.Parent and it.text and it.player then
                    local d = math.floor((myHRP.Position - it.part.Position).Magnitude)
                    it.text.Text = string.format("<font color='rgb(100,200,255)'>%s</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>", it.player.DisplayName, d)
                end
            end
        end
    end
end)

-- ==========================================
-- ABA TELEPORTE
-- ==========================================
Ctg(pages[4], "TELEPORTE RÁPIDO", "Botões simples na tela", 10, function(v)
    if v then
        local btnSave = C("TextButton", {
            Size = UDim2.fromOffset(180, 45),
            Position = UDim2.fromOffset(20, 70),
            BackgroundColor3 = Color3.fromRGB(150, 150, 150),
            BackgroundTransparency = 0.3,
            Text = "Salvar Posição",
            TextColor3 = Color3.fromRGB(30, 30, 30),
            Font = Enum.Font.SourceSans,
            TextSize = 16,
            ZIndex = 5
        }, sg)

        local btnTP = C("TextButton", {
            Size = UDim2.fromOffset(180, 45),
            Position = UDim2.fromOffset(20, 125),
            BackgroundColor3 = Color3.fromRGB(150, 150, 150),
            BackgroundTransparency = 0.3,
            Text = "Teleportar",
            TextColor3 = Color3.fromRGB(30, 30, 30),
            Font = Enum.Font.SourceSans,
            TextSize = 16,
            ZIndex = 5
        }, sg)

        Conectar(btnSave.MouseButton1Click, function()
            local c = lp.Character
            if c and c:FindFirstChild("HumanoidRootPart") then
                savedPos = c.HumanoidRootPart.CFrame
            end
        end)

        Conectar(btnTP.MouseButton1Click, function()
            if savedPos then
                local c = lp.Character
                if c and c:FindFirstChild("HumanoidRootPart") then
                    c.HumanoidRootPart.CFrame = savedPos
                end
            end
        end)

        tpButtons = {saveBtn = btnSave, tpBtn = btnTP}
    else
        for _, btn in pairs(tpButtons) do
            if btn then btn:Destroy() end
        end
        tpButtons = {}
    end
end)

-- ==========================================
-- ABA CONFIG
-- ==========================================
Csl(pages[5], "Transparência", 10, 0, 90, 35, function(v) mf.BackgroundTransparency = v / 100 end)
local function PosDentro(pos, gui)
    local ap, as = gui.AbsolutePosition, gui.AbsoluteSize
    return pos.X >= ap.X and pos.X <= ap.X + as.X
       and pos.Y >= ap.Y and pos.Y <= ap.Y + as.Y
end

Conectar(tb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = Vector2.new(i.Position.X, i.Position.Y)
        if PosDentro(pos, mBtn) or PosDentro(pos, cBtn) then return end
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
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dr = false
    end
end)

-- ==========================================
-- BOTÕES DO MENU
-- ==========================================
Conectar(mBtn.MouseButton1Click, function()
    closeMenu()
end)

Conectar(cBtn.MouseButton1Click, function()
    Limpar()
    stopAllTweens()

    pcall(function()
        local h = lp.Character and lp.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed = 16; h.UseJumpPower = true; h.JumpPower = 50 end
    end)

    pcall(function()
        if oldLight then
            L.Brightness = oldLight.Brightness; L.ClockTime = oldLight.ClockTime
            L.Ambient = oldLight.Ambient; L.OutdoorAmbient = oldLight.OutdoorAmbient
            oldLight = nil
        end
    end)

    pcall(function()
        if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
        for part, state in pairs(noclipOriginalStates) do
            if part and part.Parent then
                pcall(function() part.CanCollide = state end)
            end
        end
        noclipOriginalStates = {}
    end)

    S.Fullbright = false
    S.Noclip = false
    S.ESP = false
    S.ESPPlayers = false

    pcall(clearESP_Rato)
    if espRatoConnection then task.cancel(espRatoConnection); espRatoConnection = nil end
    pcall(clearESPPlayers)
    
    for _, btn in pairs(tpButtons) do
        if btn then btn:Destroy() end
    end
    tpButtons = {}

    pcall(function() sg:Destroy() end)
end)

Conectar(U.InputBegan, function(i, gpe)
    if gpe then return end
    if i.KeyCode == Enum.KeyCode.Insert then
        if menuOpen then
            closeMenu()
        else
            openMenu()
        end
    end
end)

-- ==========================================
-- ANIMAÇÃO FINAL (ESPERAR SPLASH SUMIR)
-- ==========================================
task.spawn(function()
    local tempoEspera = 0
    while (pg:FindFirstChild("KRLLX_Splash") or (gethui and gethui() and gethui():FindFirstChild("KRLLX_Splash"))) do
        task.wait(0.1)
        tempoEspera = tempoEspera + 0.1
        if tempoEspera > 30 then break end
    end

    task.wait(0.3)

    topBar.Position = topBarPosHidden
    local twEntrada = addTween(T:Create(topBar, TweenInfo.new(0.8, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Position = topBarPosNormal
    }))
    twEntrada:Play()
end)

end) -- Fecha a função Pcall principal

if not ok then
    print("❌ ERRO: " .. tostring(err))
else
    print("✅ K R L L X V14.6 RATO PRONTO!")
end
