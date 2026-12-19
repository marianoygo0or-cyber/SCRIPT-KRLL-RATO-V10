-- K R L L X - V18.37 - BLOCO 1/8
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
        pcall(function() if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end)
    end
    Conexoes = {}
end

pcall(function() if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"; sg.IgnoreGuiInset = true; sg.ResetOnSpawn = false; sg.DisplayOrder = 100; sg.Parent = pg

local function C(c, p, f) local o = Instance.new(c); for k, v in pairs(p) do o[k] = v end; o.Parent = f; return o end

local TC = Color3.fromRGB(58, 190, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local PANEL_GRAY = Color3.fromRGB(30, 30, 34)
local TAB_OFF = Color3.fromRGB(42, 42, 48)
local BOX_BG = Color3.fromRGB(45, 45, 50)
local AMARELO = Color3.fromRGB(255, 220, 50)
local VERMELHO = Color3.fromRGB(255, 80, 80)
local VERDE = Color3.fromRGB(80, 255, 120)
local DOURADO = Color3.fromRGB(255, 180, 40)
local BTN_BG = Color3.fromRGB(35, 35, 40)
local CINZA = Color3.fromRGB(180, 180, 180)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)

local exName = "Mobile"
pcall(function() local e = identifyexecutor(); if type(e) == "string" and e ~= "" then exName = e end end)

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end

local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", teleporte = "TELEPORTE", autofarm = "AUTO FARM",
        vel = "Velocidade", pulo = "Pulo", fullbright = "Fullbright", antileg = "Anti Lag", noclip = "Noclip",
        antiJump = "ANTI JUMPSCARE", antiJumpDesc = "Bloqueia sustos (GUI + rosto 3D + som)",
        espPlayers = "ESP Players", espStalker = "ESP Stalker", espObjetos = "ESP Objetos",
        rayx = "Ray-X", rayxDesc = "Transparencia das paredes",
        autoFarmItens = "Auto Farm Itens", autoFarmItensDesc = "Pega itens, larga no elevador, para na meta",
        slotsMax = "Slots Maximo", slotsDesc = "8 slots (itens grandes = 2 slots)",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO", loading = "Carregando..."
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT", autofarm = "AUTO FARM",
        vel = "Speed", pulo = "Jump", fullbright = "Fullbright", antileg = "Anti Lag", noclip = "Noclip",
        antiJump = "ANTI JUMPSCARE", antiJumpDesc = "Blocks scares (GUI + 3D face + sound)",
        espPlayers = "ESP Players", espStalker = "ESP Stalker", espObjetos = "ESP Objects",
        rayx = "X-Ray", rayxDesc = "Wall transparency",
        autoFarmItens = "Auto Farm Items", autoFarmItensDesc = "Grabs items, drops, stops at goal",
        slotsMax = "Max Slots", slotsDesc = "8 slots (big items = 2 slots)",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO", loading = "Loading..."
    }
}
local function getT(key) return L_UI[Lang][key] or key end

local frames = 0; local lastTime = os.clock()

-- SPLASH
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.new(0,0,0), BackgroundTransparency=1, ZIndex=10000}, sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)})
    g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04); local gBot = makeFullGlow(270, 0.04)
local lc = C("Frame", {Size=UDim2.fromOffset(450,170), Position=UDim2.new(0.5, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tvTitle = C("TextLabel", {Size=UDim2.new(1,0,0,105), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=95, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
local tvStroke = C("UIStroke", {Color=Color3.fromRGB(160, 235, 255), Thickness=2, Transparency=1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.42, TC), ColorSequenceKeypoint.new(0.50, Color3.fromRGB(230, 250, 255)), ColorSequenceKeypoint.new(0.58, TC), ColorSequenceKeypoint.new(1, TC)})
splashShine.Offset = Vector2.new(-1, 0); splashShine.Parent = tvTitle
C("TextLabel", {Size=UDim2.new(1,0,0,60), Position=UDim2.new(0,0,0,95), BackgroundTransparency=1, Text="V18.37", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=55, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

-- FPS
local fpsBox = C("Frame", {Size=UDim2.fromOffset(115,50), Position=UDim2.new(1,-130,0,10), BackgroundColor3=DB, BackgroundTransparency=0.3, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, fpsBox)
local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nPLAYERS: --", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=true; fpsStart=i.Position; fpsOrig=fpsBox.Position end end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local delta=i.Position-fpsStart; local cam=workspace.CurrentCamera; if not cam then return end
        local vps=cam.ViewportSize; local scaleX,scaleY=fpsOrig.X.Scale,fpsOrig.Y.Scale
        local absX=(vps.X*scaleX)+fpsOrig.X.Offset+delta.X; local absY=(vps.Y*scaleY)+fpsOrig.Y.Offset+delta.Y
        local sizeX,sizeY=fpsBox.AbsoluteSize.X,fpsBox.AbsoluteSize.Y
        if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end
        if vps.Y>sizeY then absY=math.clamp(absY,0,vps.Y-sizeY) else absY=0 end
        fpsBox.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY))
    end
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=false end end)
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then fpsLabel.Text="FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers(); frames=0; lastTime=os.clock() end
end)

-- MENU BAR
local mb = C("Frame", {Size=UDim2.fromOffset(350,16), Position=savedMbPos, BackgroundColor3=DB, BackgroundTransparency=0.4, Visible=false, ZIndex=999, ClipsDescendants=true}, sg)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient")
shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1)})
shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position=UDim2.new(-1,0,0,0); local tw=T:Create(shine,TweenInfo.new(1.5,Enum.EasingStyle.Linear),{Position=UDim2.new(1.5,0,0,0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel", {Size=UDim2.fromOffset(50,16), Position=UDim2.fromOffset(15,0), BackgroundTransparency=1, Text="V18.37", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=1000}, mb)
C("TextLabel", {Size=UDim2.fromScale(1,1), BackgroundTransparency=1, Text="K R L L X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=1000}, mb)
local mp = C("TextButton", {Size=UDim2.fromOffset(40,16), Position=UDim2.new(1,-45,0,0), BackgroundTransparency=1, Text="≡", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=1001}, mb)
local dM,sM,oM = false,nil,nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse=i.Position; local mpPos=mp.AbsolutePosition; local mpSize=mp.AbsoluteSize; if mouse.X>=mpPos.X and mouse.X<=mpPos.X+mpSize.X and mouse.Y>=mpPos.Y and mouse.Y<=mpPos.Y+mpSize.Y then return end; dM=true; sM=i.Position; oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)
-- K R L L X - V18.37 - BLOCO 2/8
-- PAINEL
local mf = C("Frame", {Size=UDim2.fromOffset(520,310), Position=UDim2.new(.5,-260,.5,-155), BackgroundColor3=PANEL_GRAY, BackgroundTransparency=0.25, Visible=false, ClipsDescendants=true, ZIndex=10}, sg)
C("UICorner", {CornerRadius=UDim.new(0,20)}, mf)
local tb = C("Frame", {Size=UDim2.new(1,0,0,60), BackgroundTransparency=1, ZIndex=11}, mf)
C("Frame", {Size=UDim2.fromOffset(180, 2), Position=UDim2.new(0.5, 10, 0, 6), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, tb)

local panelPoke = nil
pcall(function() panelPoke = C("ImageLabel", {Size=UDim2.fromOffset(42,42), Position=UDim2.fromOffset(15,9), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=12}, tb) end)
if panelPoke then
    task.spawn(function()
        local baseX=15; local baseY=9; local amplitude=3.2; local speed=2.0; local startT=os.clock()
        while rodando and panelPoke and panelPoke.Parent do
            panelPoke.Position = UDim2.fromOffset(baseX, baseY+math.sin((os.clock()-startT)*speed)*amplitude)
            task.wait(0.05)
        end
    end)
end

local panelTitle = C("TextLabel", {Size=UDim2.fromOffset(200,25), Position=UDim2.fromOffset(68,16), BackgroundTransparency=1, Text="K R L L X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=20, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, tb)
local titleGrad = Instance.new("UIGradient")
titleGrad.Color = ColorSequence.new({ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.45, Color3.fromRGB(180, 240, 255)), ColorSequenceKeypoint.new(0.55, W), ColorSequenceKeypoint.new(1, TC)})
titleGrad.Offset = Vector2.new(-1, 0); titleGrad.Parent = panelTitle
task.spawn(function() while rodando and panelTitle.Parent do titleGrad.Offset=Vector2.new(-1,0); local tw=T:Create(titleGrad,TweenInfo.new(2.0,Enum.EasingStyle.Linear),{Offset=Vector2.new(1,0)}); tw:Play(); tw.Completed:Wait(); task.wait(1.5) end end)

local mBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-85,0,10), BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=30, ZIndex=12}, tb)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-40,0,10), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=26, ZIndex=12}, tb)

local sb = C("Frame", {Size=UDim2.new(0,135,1,-80), Position=UDim2.fromOffset(15,68), BackgroundColor3=Color3.fromRGB(24,24,28), BackgroundTransparency=0.35, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, sb)
local divHolder = C("Frame", {Size=UDim2.new(0, 6, 1, -80), Position=UDim2.fromOffset(151, 68), BackgroundTransparency=1, ZIndex=12}, mf)
C("Frame", {Size=UDim2.new(0, 4, 1, 0), Position=UDim2.new(0, 1, 0, 0), BackgroundColor3=Color3.new(0,0,0), BorderSizePixel=0, ZIndex=12}, divHolder)
C("Frame", {Size=UDim2.new(0, 2, 1, 0), Position=UDim2.new(0, 2, 0, 0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, divHolder)
local ca = C("Frame", {Size=UDim2.new(1,-173,1,-80), Position=UDim2.fromOffset(158,68), BackgroundColor3=Color3.fromRGB(15,15,18), BackgroundTransparency=0.45, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, ca)

-- ABAS (5)
local tabs = {}; local tabIconObjs = {}
local tabIcons = {creditos="rbxassetid://108257502910949", principal="rbxassetid://73672364355291", esp="rbxassetid://109715023501388", autofarm="rbxassetid://112583377525392", teleporte="rbxassetid://112583377525392"}
local tabNames = {"creditos", "principal", "esp", "autofarm", "teleporte"}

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
end

local pages = {}
for i = 1, 5 do pages[i] = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=(i==1), ZIndex=12}, ca) end

local function ChangeTab(index)
    T:Create(tabIndicator, TweenInfo.new(0.28, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(1, -6, 0, 14 + (index - 1) * 38)}):Play()
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3=active and TC or TAB_OFF, TextColor3=active and DB or W}):Play()
        if tabIconObjs[i] then
            local sz = active and 28 or 19
            T:Create(tabIconObjs[i], TweenInfo.new(0.4, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(sz, sz)}):Play()
        end
        pages[i].Visible = active
    end
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end
-- K R L L X - V18.37 - BLOCO 3/8
-- HELPERS
local aS = nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1); aS.f.Size=UDim2.new(sx,0,1,0); local v=math.floor(aS.m+(aS.x-aS.m)*sx); aS.l.Text=aS.t..": "..v; aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,45), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    C("TextLabel", {Size=UDim2.new(1,-50,0,18), Position=UDim2.fromOffset(0,2), BackgroundTransparency=1, Text=getT(tKey), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    C("TextLabel", {Size=UDim2.new(1,-50,0,14), Position=UDim2.fromOffset(0,20), BackgroundTransparency=1, Text=getT(dKey), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local s = C("TextButton", {Size=UDim2.fromOffset(40,20), Position=UDim2.new(1,-45,.5,-10), BackgroundColor3=Color3.fromRGB(60,60,60), Text="", ZIndex=13}, f); C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(16,16), Position=UDim2.new(0,2,.5,-8), BackgroundColor3=W, ZIndex=14}, s); C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false; if o then s.BackgroundColor3=TC; c.Position=UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function() o=not o; T:Create(s,TweenInfo.new(.2),{BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play(); T:Create(c,TweenInfo.new(.2),{Position=o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play(); cb(o) end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,50), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,15), BackgroundTransparency=1, Text=getT(tKey)..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,25), BackgroundColor3=Color3.fromRGB(60,60,60), ZIndex=13}, f); C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=TC, ZIndex=14}, b); C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1); fl.Size=UDim2.new(sx,0,1,0); local v=math.floor(mn+(mx-mn)*sx); l.Text=getT(tKey)..": "..v; cb(v) end end)
end

-- ABA 1: CRÉDITOS
local p0 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0, 0, 0, 430)}, pages[1])
local avBox = C("Frame", {Size=UDim2.fromOffset(85,85), Position=UDim2.fromOffset(15,15), BackgroundColor3=W, ZIndex=13}, p0); C("UICorner", {CornerRadius=UDim.new(0,10)}, avBox)
C("ImageLabel", {Size=UDim2.new(1,-4,1,-4), Position=UDim2.fromOffset(2,2), BackgroundTransparency=1, Image=AI, ZIndex=14}, avBox)
local crdBox = C("Frame", {Size=UDim2.new(1,-120,0,85), Position=UDim2.fromOffset(110,15), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0); C("UICorner", {CornerRadius=UDim.new(0,10)}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,12), BackgroundTransparency=1, Text=getT("creditos"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,36), BackgroundTransparency=1, Text=getT("criador"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,56), BackgroundTransparency=1, Text=getT("ajudante"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
C("Frame", {Size=UDim2.new(1,-30,0,2), Position=UDim2.new(0.5,0,1,-10), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, crdBox)
local mapContainer = C("Frame", {Size=UDim2.new(1,-30,0,185), Position=UDim2.fromOffset(15,110), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0); C("UICorner", {CornerRadius=UDim.new(0,10)}, mapContainer)
local mapPhotoBox = C("Frame", {Size=UDim2.new(1,-20,0,145), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=14}, mapContainer); C("UICorner", {CornerRadius=UDim.new(0,8)}, mapPhotoBox)
local loadingTxt = C("TextLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text=getT("loading"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, mapPhotoBox)
local mapImg = C("ImageLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScaleType=Enum.ScaleType.Crop, ZIndex=15}, mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image="rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image="rbxthumb://type=GameIcon&id="..gameId.."&w=150&h=150" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel", {Size=UDim2.new(1,-20,0,22), Position=UDim2.fromOffset(10,155), BackgroundTransparency=1, Text=mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=14}, mapContainer)
C("TextLabel", {Size=UDim2.new(1,-20,0,18), Position=UDim2.fromOffset(10,175), BackgroundTransparency=1, Text=#P:GetPlayers().." "..getT("online"), TextColor3=TC, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, mapContainer)
local tmpBox = C("Frame", {Size=UDim2.new(1,-30,0,70), Position=UDim2.fromOffset(15,305), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0); C("UICorner", {CornerRadius=UDim.new(0,10)}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,0,0,18), Position=UDim2.fromOffset(0,6), BackgroundTransparency=1, Text=getT("tempo"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=11, ZIndex=14}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,-16,0,38), Position=UDim2.fromOffset(8,24), BackgroundTransparency=1, Text=getT("desc"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=9, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, tmpBox)
-- K R L L X - V18.37 - BLOCO 4/8
-- ABA 2: PRINCIPAL
local p1 = pages[2]
local sc1 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,380)}, p1)

local velocidadeAtual = 13.2; local puloAtual = 50
Csl(sc1, "vel", 10, 13, 150, 13, function(v) velocidadeAtual = v end)
Csl(sc1, "pulo", 65, 50, 150, 50, function(v) puloAtual = v end)

local autoFarmAtivo = false
local slotsMaximo = 8
local noclipAtivo = false

Conectar(R.Heartbeat, function()
    if not rodando then return end
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.UseJumpPower = true
            hum.JumpPower = puloAtual
            hum.WalkSpeed = autoFarmAtivo and math.max(velocidadeAtual, 25) or velocidadeAtual
        end
    end
end)

Conectar(R.RenderStepped, function(dt)
    if not rodando or velocidadeAtual <= 14 then return end
    local char = lp.Character
    if char then
        local root = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if root and hum and hum.WalkSpeed < velocidadeAtual - 1 then
            local moveDir = hum.MoveDirection
            if moveDir.Magnitude > 0 then root.CFrame = CFrame.new(root.Position + moveDir * velocidadeAtual * dt) * root.CFrame.Rotation end
        end
    end
    if noclipAtivo and lp.Character then for _, part in ipairs(lp.Character:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=false end end end
end)

local fbOriginal = {Brightness = Lighting.Brightness, ClockTime = Lighting.ClockTime, Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient, GlobalShadows = Lighting.GlobalShadows, FogEnd = Lighting.FogEnd}
Ctg(sc1, "fullbright", "Ilumina tudo", 120, function(v)
    if v then Lighting.Brightness=2; Lighting.ClockTime=14; Lighting.Ambient=Color3.new(1,1,1); Lighting.OutdoorAmbient=Color3.new(1,1,1); Lighting.GlobalShadows=false; Lighting.FogEnd=100000
    else Lighting.Brightness=fbOriginal.Brightness; Lighting.ClockTime=fbOriginal.ClockTime; Lighting.Ambient=fbOriginal.Ambient; Lighting.OutdoorAmbient=fbOriginal.OutdoorAmbient; Lighting.GlobalShadows=fbOriginal.GlobalShadows; Lighting.FogEnd=fbOriginal.FogEnd end
end, false)

local particulasDesativadas = {}
Ctg(sc1, "antileg", "Remove efeitos para performance", 170, function(v)
    if v then
        local function desativar(parent)
            for _, child in ipairs(parent:GetChildren()) do
                if child:IsA("ParticleEmitter") or child:IsA("Sparkles") or child:IsA("Beam") or child:IsA("Trail") or child:IsA("Fire") or child:IsA("Smoke") then
                    if not particulasDesativadas[child] then particulasDesativadas[child]=child.Enabled; child.Enabled=false end
                end
                pcall(function() desativar(child) end)
            end
        end
        desativar(workspace)
    else
        for part, estado in pairs(particulasDesativadas) do if part and part.Parent then part.Enabled=estado end end
        particulasDesativadas = {}
    end
end, false)

Ctg(sc1, "noclip", "Atravessa paredes (salva colisão)", 220, function(v)
    noclipAtivo = v
    if not v then
        local char = lp.Character
        if char then for _, part in ipairs(char:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=true end end end
    end
end, false)

-- ANTI JUMPSCARE V2 (GUI + ROSTO 3D + SOM)
local antiJumpscareAtivo = false
local jumpscareBloqueados = 0
local jumpInfoLabel = nil

local nomesSuspeitos = {"JUMPSCARE","SCARE","SUSTO","MONSTERFACE","FEAR","HORROR","STALKERFACE","JUMPFACE","SCREAM","FACEMESH","MONSTERHEAD"}
local nomesSomSuspeito = {"JUMPSCARE","SCREAM","SUSTO","HORROR","SCARE","MONSTER","STALKER","FACEMESH"}

local function nomeSuspeito(nome)
    nome = (nome or ""):upper()
    for _, s in ipairs(nomesSuspeitos) do if nome:find(s) then return true end end
    return false
end

local function somSuspeito(nome)
    nome = (nome or ""):upper()
    for _, s in ipairs(nomesSomSuspeito) do if nome:find(s) then return true end end
    return false
end

local function contarBloqueio()
    jumpscareBloqueados = jumpscareBloqueados + 1
    if jumpInfoLabel and jumpInfoLabel.Parent then jumpInfoLabel.Text = "🛡️ Bloqueados: " .. jumpscareBloqueados end
end

local function deveBloquearGUI(gui)
    if not gui or not gui.Parent then return false end
    if gui.Name == "KRLLX_UI" or gui.Name == "DIAG_LOCKERS" or gui.Name == "DIAG_ITENS" or gui.Name == "TopbarPlus" then return false end
    if nomeSuspeito(gui.Name) then return true end
    if gui:IsA("LayerCollector") then
        for _, d in ipairs(gui:GetDescendants()) do
            if d:IsA("ImageLabel") or d:IsA("Image") then
                local ok1, sx = pcall(function() return d.AbsoluteSize.X end)
                local ok2, sy = pcall(function() return d.AbsoluteSize.Y end)
                if ok1 and ok2 and sx and sy then
                    local cam = workspace.CurrentCamera
                    local vw = cam and cam.ViewportSize.X or 1000
                    local vh = cam and cam.ViewportSize.Y or 1000
                    if sx > vw * 0.5 and sy > vh * 0.5 then return true end
                end
            end
        end
    end
    return false
end

local function bloquearGUI(gui)
    pcall(function() gui.Enabled = false end)
    pcall(function() for _, d in ipairs(gui:GetDescendants()) do if d:IsA("Sound") then d:Stop(); d:Destroy() end end end)
    pcall(function() gui:Destroy() end)
    contarBloqueio()
end

local function deveBloquearPart3D(part)
    local cam = workspace.CurrentCamera
    if not cam then return false end
    local camPos = cam.CFrame.Position
    local partPos = part.Position
    local dist = (partPos - camPos).Magnitude
    if dist > 12 then return false end
    local size = part.Size
    if math.max(size.X, size.Y) < 6 then return false end
    local char = lp.Character
    if char and part:IsDescendantOf(char) then return false end
    local temTexture = false
    pcall(function() for _, d in ipairs(part:GetChildren()) do if d:IsA("Texture") or d:IsA("Decal") then temTexture = true end end end)
    if nomeSuspeito(part.Name) then return true end
    if temTexture and dist < 10 then return true end
    if part:IsA("MeshPart") and dist < 8 and math.max(size.X, size.Y) > 8 then return true end
    return false
end

local function bloquearPart3D(part)
    pcall(function() part.CFrame = CFrame.new(0, -1000, 0); part.Transparency = 1; part.CanCollide = false end)
    pcall(function() for _, d in ipairs(part:GetDescendants()) do if d:IsA("Sound") then d:Stop() end end end)
    contarBloqueio()
end

local function bloquearSom(sound)
    pcall(function() sound:Stop(); sound.Volume = 0; sound:Destroy() end)
    contarBloqueio()
end

local jumpConns = {}

Ctg(sc1, "antiJump", "antiJumpDesc", 270, function(v)
    antiJumpscareAtivo = v
    for _, c in ipairs(jumpConns) do pcall(function() c:Disconnect() end) end
    jumpConns = {}
    if v then
        table.insert(jumpConns, pg.ChildAdded:Connect(function(gui)
            if not antiJumpscareAtivo then return end
            task.wait(0.05)
            if gui:IsA("LayerCollector") and deveBloquearGUI(gui) then bloquearGUI(gui) end
        end))
        pcall(function()
            table.insert(jumpConns, game:GetService("CoreGui").ChildAdded:Connect(function(gui)
                if not antiJumpscareAtivo then return end
                task.wait(0.05)
                if gui:IsA("LayerCollector") and gui.Name ~= "KRLLX_UI" and nomeSuspeito(gui.Name) then
                    pcall(function() gui.Enabled = false end)
                    pcall(function() gui:Destroy() end)
                    contarBloqueio()
                end
            end))
        end)
        table.insert(jumpConns, workspace.DescendantAdded:Connect(function(obj)
            if not antiJumpscareAtivo then return end
            if obj:IsA("BasePart") then
                task.wait(0.05)
                if obj.Parent and deveBloquearPart3D(obj) then bloquearPart3D(obj) end
            elseif obj:IsA("Sound") and somSuspeito(obj.Name) then
                task.wait(0.05)
                if obj.Parent then bloquearSom(obj) end
            end
        end))
        for _, gui in ipairs(pg:GetChildren()) do
            if gui:IsA("LayerCollector") and deveBloquearGUI(gui) then bloquearGUI(gui) end
        end
    end
end, false)

jumpInfoLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,20), Position=UDim2.fromOffset(5,322), BackgroundTransparency=1, Text="🛡️ Bloqueados: 0", TextColor3=VERDE, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, sc1)
-- K R L L X - V18.37 - BLOCO 5/8
-- ABA 3: ESP
local p2 = pages[3]
local sc2 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p2)

local itensSet = {}
for _, n in ipairs({"Keyboard","Phone_Keys","MusicBox_Key","Typewriter_Keys","Teeth_Key","Laptop_Keys","Calculator_Keys","CashBox_Keyhole"}) do itensSet[n] = true end

local todosEsp = {}

local function criarHighlightComNome(model, root, cor, nome, fillTransp)
    if not model or not root or todosEsp[model] then return end
    local ok, data = pcall(function()
        local hl = Instance.new("Highlight")
        hl.FillColor=cor; hl.FillTransparency=fillTransp; hl.OutlineColor=cor; hl.OutlineTransparency=0
        hl.Parent = model
        local bb = Instance.new("BillboardGui")
        bb.Size=UDim2.fromOffset(160,26); bb.StudsOffset=Vector3.new(0,3,0); bb.AlwaysOnTop=true
        bb.Parent = root
        local lbl = Instance.new("TextLabel")
        lbl.Size=UDim2.fromScale(1,1); lbl.BackgroundTransparency=1; lbl.Text=nome; lbl.TextColor3=cor
        lbl.Font=Enum.Font.GothamBlack; lbl.TextSize=14; lbl.TextStrokeColor3=Color3.new(0,0,0); lbl.TextStrokeTransparency=0
        lbl.Parent = bb
        return {hl=hl, bb=bb, lbl=lbl, root=root, nome=nome, model=model}
    end)
    if ok and data then todosEsp[model] = data end
end

local function destruirEsp(model)
    local data = todosEsp[model]
    if not data then return end
    pcall(function() if data.hl then data.hl:Destroy() end end)
    pcall(function() if data.bb then data.bb:Destroy() end end)
    todosEsp[model] = nil
end

local espPlayersAtivo = false
local function aplicarESPPlayer(player)
    if not espPlayersAtivo then return end
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    criarHighlightComNome(char, root, TC, player.Name, 0.7)
end
Ctg(sc2, "espPlayers", "Destaca outros jogadores", 10, function(v)
    espPlayersAtivo = v
    if not v then
        for _, pl in ipairs(P:GetPlayers()) do if pl ~= lp then destruirEsp(pl.Character) end end
    else
        for _, pl in ipairs(P:GetPlayers()) do if pl ~= lp then aplicarESPPlayer(pl) end end
    end
end, false)
Conectar(P.PlayerAdded, function(pl) pl.CharacterAdded:Connect(function() if espPlayersAtivo and pl ~= lp then task.wait(0.5) aplicarESPPlayer(pl) end end) end)
Conectar(P.PlayerRemoving, function(pl) if pl.Character then destruirEsp(pl.Character) end end)
for _, pl in ipairs(P:GetPlayers()) do
    if pl ~= lp then pl.CharacterAdded:Connect(function() if espPlayersAtivo then task.wait(0.5) aplicarESPPlayer(pl) end end) end
end

local espStalkerAtivo = false; local stalkerCache = {}
local function acharStalkers()
    local lista = {}
    local function scan(parent, depth)
        if depth > 4 then return end
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("Model") then
                local hum = child:FindFirstChildOfClass("Humanoid")
                local root = child:FindFirstChild("HumanoidRootPart")
                if hum and root and not P:GetPlayerFromCharacter(child) and root.Position.Y > -50 then table.insert(lista, child) end
            end
            scan(child, depth + 1)
        end
    end
    scan(workspace, 0)
    return lista
end
local function atualizarStalker()
    if not espStalkerAtivo then return end
    local atuais = {}
    for _, m in ipairs(acharStalkers()) do
        atuais[m] = true
        if not todosEsp[m] then
            local root = m:FindFirstChild("HumanoidRootPart")
            if root then criarHighlightComNome(m, root, VERMELHO, "⚠ STALKER", 0.5) end
        end
    end
    for m, _ in pairs(stalkerCache) do if not atuais[m] then destruirEsp(m) end end
    stalkerCache = atuais
end
Ctg(sc2, "espStalker", "Destaca o Stalker (Monster)", 55, function(v)
    espStalkerAtivo = v
    if not v then for m, _ in pairs(stalkerCache) do destruirEsp(m) end; stalkerCache = {}
    else atualizarStalker() end
end, false)
task.spawn(function() while rodando do if espStalkerAtivo then atualizarStalker() end; task.wait(2) end end)
-- K R L L X - V18.37 - BLOCO 6/8
local espObjetosAtivo = false; local pickupsCache = {}; local keysCache = {}
local function processarPickup(model)
    if not model or not model:IsA("Model") or todosEsp[model] then return end
    local primary = model.PrimaryPart
    if primary then criarHighlightComNome(model, primary, AMARELO, model.Name, 0.4); pickupsCache[model] = true end
end
local function processarKey(part)
    if not part or not (part:IsA("BasePart") or part:IsA("MeshPart")) or todosEsp[part] then return end
    if itensSet[part.Name] then criarHighlightComNome(part, part, AMARELO, part.Name, 0.4); keysCache[part] = true end
end
local function scanItensInicial()
    local pickups = workspace:FindFirstChild("Pickups")
    if pickups then for _, item in ipairs(pickups:GetChildren()) do if item:IsA("Model") then processarPickup(item) end end end
    local function scan(parent, depth)
        if depth > 6 then return end
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") or child:IsA("MeshPart") then if itensSet[child.Name] then processarKey(child) end end
            pcall(function() scan(child, depth + 1) end)
        end
    end
    pcall(function() scan(workspace, 0) end)
end
local function limparRemovidos()
    for model, _ in pairs(pickupsCache) do if not model or not model.Parent then destruirEsp(model); pickupsCache[model]=nil end end
    for part, _ in pairs(keysCache) do if not part or not part.Parent then destruirEsp(part); keysCache[part]=nil end end
end
Conectar(workspace.DescendantAdded, function(obj)
    if not espObjetosAtivo then return end
    if obj:IsA("Model") then
        local parent = obj.Parent
        if parent and parent.Name == "Pickups" then task.wait(0.2); processarPickup(obj) end
    elseif obj:IsA("BasePart") or obj:IsA("MeshPart") then
        if itensSet[obj.Name] then processarKey(obj) end
    end
end)
Ctg(sc2, "espObjetos", "Destaca itens (amarelo)", 100, function(v)
    espObjetosAtivo = v
    if not v then
        for model, _ in pairs(pickupsCache) do destruirEsp(model) end
        for part, _ in pairs(keysCache) do destruirEsp(part) end
        pickupsCache = {}; keysCache = {}
    else scanItensInicial() end
end, false)
task.spawn(function() while rodando do if espObjetosAtivo then limparRemovidos() end; task.wait(3) end end)

task.spawn(function()
    while rodando do
        if Camera then
            local cp = Camera.CFrame.Position
            for _, d in pairs(todosEsp) do
                pcall(function()
                    if d.root and d.root.Parent and d.lbl and d.lbl.Parent then
                        d.lbl.Text = d.nome .. " [" .. math.floor((d.root.Position - cp).Magnitude) .. "m]"
                    end
                end)
            end
        end
        task.wait(0.5)
    end
end)

local paredesOriginais = {}; local paredesAfetadas = {}; local ultimoTransp = -1
local function coletarParedes()
    if #paredesAfetadas > 0 then return end
    local function processar(parent)
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") then
                local nome = child.Name:lower()
                if nome:find("wall") or nome:find("door") or nome:find("frame") or nome:find("lintel") or nome:find("ceiling") or nome:find("pillar") or nome:find("column") or nome:find("skirting") then
                    if not paredesOriginais[child] then paredesOriginais[child] = {Transparency=child.Transparency, Material=child.Material} end
                    table.insert(paredesAfetadas, child)
                end
            end
            pcall(function() processar(child) end)
        end
    end
    processar(workspace)
end
Csl(sc2, "rayx", 150, 0, 100, 0, function(v)
    local transp = v / 100
    if transp == ultimoTransp then return end
    ultimoTransp = transp
    if transp <= 0.01 then
        for _, part in ipairs(paredesAfetadas) do pcall(function() local dados=paredesOriginais[part]; if dados and part and part.Parent then part.Transparency=dados.Transparency; part.Material=dados.Material end end) end
        paredesAfetadas = {}
    else
        coletarParedes()
        for _, part in ipairs(paredesAfetadas) do pcall(function() if part and part.Parent then part.Transparency=transp; part.Material=Enum.Material.Glass end end) end
    end
end)
-- K R L L X - V18.37 - BLOCO 7/8
-- ABA 4: AUTO FARM
local pAF = pages[4]
local scAF = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,520)}, pAF)

local ELEVADOR_POS = Vector3.new(222.99, 2.99, 365.64)
local safeZones = {{nome="Elevador", pos=ELEVADOR_POS, raio=18}, {nome="Loja", pos=Vector3.new(370,2.5,270), raio=20}}

local function itemEmSafeZone(pos)
    for _, z in ipairs(safeZones) do if (pos-z.pos).Magnitude<=z.raio then return true end end
    return false
end

local valoresItens = {GoldBar=800, CashBox=500, Safe=150, Trophy=400, Statue=350, Briefcase=300, Maleta=300, Suitcase=300, Laptop=120, Notebook=104, Typewriter=100, Radio=60, Teeth=50, Extinguisher=45, AirHorn=40, Clock=35, Polaroid=35, Lamp=32, Phone=30, SnowGlobe=30, Medkit=25, Fan=25, Cactus=26, Calculator=24, Stapler=20, Flare=20, Mug=18, Duck=6, Toolbox=22, Watch=80}
local slotsPorItem = {GoldBar=2, CashBox=2, Briefcase=2, Maleta=2, Suitcase=2, Safe=2, Statue=2, Trophy=2, Typewriter=2, Laptop=2, Notebook=2, Radio=2, Extinguisher=2, AirHorn=2, Cactus=2, Fan=2, Lamp=2, SnowGlobe=2}

local ciclosFeitos = 0; local lucroTotal = 0

local statusFrame = C("Frame", {Size=UDim2.new(1,-10,0,130), Position=UDim2.fromOffset(5,5), BackgroundColor3=BOX_BG, BackgroundTransparency=0.3, ZIndex=12}, scAF)
C("UICorner", {CornerRadius=UDim.new(0,10)}, statusFrame)
C("TextLabel", {Size=UDim2.new(1,-10,0,16), Position=UDim2.fromOffset(5,4), BackgroundTransparency=1, Text="📊 STATUS", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)
local statusLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,20), Position=UDim2.fromOffset(5,20), BackgroundTransparency=1, Text="⏸️ Parado", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)
local debugLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,20), Position=UDim2.fromOffset(5,40), BackgroundTransparency=1, Text="🔍 Aguardando...", TextColor3=CINZA, Font=Enum.Font.Code, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=13}, statusFrame)
local radarLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,16), Position=UDim2.fromOffset(5,58), BackgroundTransparency=1, Text="📡 Radar: Seguro", TextColor3=VERDE, Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)
local metaLabel = C("TextLabel", {Size=UDim2.new(1,-10,0,16), Position=UDim2.fromOffset(5,76), BackgroundTransparency=1, Text="🎯 Meta: $0 / $0", TextColor3=DOURADO, Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)
local ciclosLabel = C("TextLabel", {Size=UDim2.new(0.5,-5,0,16), Position=UDim2.fromOffset(5,96), BackgroundTransparency=1, Text="Ciclos: 0", TextColor3=AMARELO, Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)
local lucroLabel = C("TextLabel", {Size=UDim2.new(0.5,-5,0,16), Position=UDim2.fromOffset(175,96), BackgroundTransparency=1, Text="Lucro: $0", TextColor3=VERDE, Font=Enum.Font.GothamBold, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=13}, statusFrame)

local function atualizarStatus(t) if statusLabel then statusLabel.Text = "📊 "..t end end
local function atualizarDebug(t) if debugLabel then debugLabel.Text = "🔍 "..t end end
local function atualizarRadar(t, c) if radarLabel then radarLabel.Text = "📡 Radar: "..t; radarLabel.TextColor3 = c or VERDE end end
local function atualizarMeta(d, m) if metaLabel then metaLabel.Text = "🎯 Meta: $"..d.." / $"..m end end

local itensFalhos = {}
local function itemEstaBloqueado(item)
    local d = itensFalhos[item]
    if not d then return false end
    if os.clock() > d.expira then itensFalhos[item] = nil; return false end
    return true
end
local function marcarItemFalho(item)
    local d = itensFalhos[item]
    if not d then itensFalhos[item] = {tentativas=1, expira=os.clock()+5}
    else d.tentativas=d.tentativas+1; d.expira=os.clock()+(d.tentativas>=2 and 10 or 5) end
end
local function limparCooldowns()
    local now = os.clock()
    for item, d in pairs(itensFalhos) do if now > d.expira then itensFalhos[item] = nil end end
end

local dinheiroAtual=0; local metaAtual=0; local pisoAtual=0; local metaBatida=false

local function lerMetaFase()
    local playerGui = lp:FindFirstChild("PlayerGui")
    if not playerGui then return end
    for _, gui in ipairs(playerGui:GetDescendants()) do
        if gui:IsA("TextLabel") and gui.Text then
            local texto = gui.Text
            local dinheiro, meta = texto:match("%$(%d+)%s*/%s*%$(%d+)")
            if dinheiro and meta then dinheiroAtual=tonumber(dinheiro) or 0; metaAtual=tonumber(meta) or 0 end
            local piso = texto:match("Piso%s+(%d+)")
            if piso then pisoAtual=tonumber(piso) or 0 end
        end
    end
    atualizarMeta(dinheiroAtual, metaAtual)
    if metaAtual>0 and dinheiroAtual>=metaAtual then
        if not metaBatida then metaBatida=true; atualizarStatus("🎯 META BATIDA!"); atualizarDebug("🔍 $"..dinheiroAtual.." >= $"..metaAtual) end
    else metaBatida=false end
end

local function verificarBotoesMobile()
    local playerGui = lp:FindFirstChild("PlayerGui")
    if not playerGui then return end
    for _, gui in ipairs(playerGui:GetDescendants()) do
        if gui:IsA("ScreenGui") then pcall(function() gui.Enabled=true end) end
        if gui:IsA("TextButton") or gui:IsA("ImageButton") then
            local texto=""
            pcall(function() texto=gui.Text end)
            if texto:upper():find("CORRER") or texto:upper():find("USAR") or texto:upper():find("LOJA") then
                pcall(function() gui.Visible=true end)
                pcall(function() gui.Parent.Visible=true end)
            end
        end
    end
end

local stalkerPerto = false
local function verificarStalkerPerto()
    local char = lp.Character
    if not char then return false end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return false end
    local minhaPos = root.Position
    local distanciaMinima = 999
    local function scan(parent, depth)
        if depth>4 then return end
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("Model") then
                local hum = child:FindFirstChildOfClass("Humanoid")
                local hrp = child:FindFirstChild("HumanoidRootPart")
                if hum and hrp and not P:GetPlayerFromCharacter(child) and hrp.Position.Y>-50 then
                    local dist = (hrp.Position-minhaPos).Magnitude
                    if dist<distanciaMinima then distanciaMinima=dist end
                end
            end
            scan(child, depth+1)
        end
    end
    scan(workspace, 0)
    local perto = distanciaMinima<40
    if perto then atualizarRadar("⚠️ STALKER A "..math.floor(distanciaMinima).."m!", VERMELHO) else atualizarRadar("✅ Seguro", VERDE) end
    stalkerPerto = perto
    return perto
end

local ALTURA_SEGURA = 5
local function teleportarSimples(pos)
    local char = lp.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if root then root.CFrame = CFrame.new(pos.X, pos.Y+ALTURA_SEGURA, pos.Z) end
end
local function teleportarElevador()
    local char = lp.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if root then root.CFrame = CFrame.new(ELEVADOR_POS.X, ELEVADOR_POS.Y+ALTURA_SEGURA, ELEVADOR_POS.Z) end
end

local function verificarVoidAgressivo()
    local char = lp.Character
    if not char then return false end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return false end
    if root.Position.Y<-15 then atualizarDebug("🕳️ VOID! Resgatando..."); teleportarElevador(); task.wait(1.5); return true end
    local rayOrigin = root.Position
    local rayDirection = Vector3.new(0,-10,0)
    local raycastParams = RaycastParams.new()
    raycastParams.FilterDescendantsInstances = {char}
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    local raycastResult = workspace:Raycast(rayOrigin, rayDirection, raycastParams)
    if not raycastResult then atualizarDebug("⚠️ Sem chão! Teleportando..."); teleportarElevador(); task.wait(1); return true end
    return false
end

local function acharItemMaisCaro()
    local pickups = workspace:FindFirstChild("Pickups")
    if not pickups then return nil, -1 end
    local melhor=nil; local melhorValor=-1
    for _, item in ipairs(pickups:GetChildren()) do
        if item:IsA("Model") and item.PrimaryPart and not itemEstaBloqueado(item) then
            local pos = item.PrimaryPart.Position
            if not itemEmSafeZone(pos) then
                local valor = valoresItens[item.Name] or 0
                if valor>melhorValor then melhorValor=valor; melhor=item end
            end
        end
    end
    return melhor, melhorValor
end

local function contarSlotsOcupados()
    local backpack = lp:FindFirstChild("Backpack")
    if not backpack then return 0 end
    local total = 0
    for _, item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then total=total+(slotsPorItem[item.Name] or 1) end end
    local char = lp.Character
    if char then local toolMao = char:FindFirstChildOfClass("Tool"); if toolMao then total=total+(slotsPorItem[toolMao.Name] or 1) end end
    return total
end

local function garantirColisaoAtiva()
    local char = lp.Character
    if not char then return end
    for _, part in ipairs(char:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=true end end
end

local function pegarItem(item)
    if not item or not item.PrimaryPart then return false end
    garantirColisaoAtiva()
    local prompt = nil
    for _, d in ipairs(item:GetDescendants()) do if d:IsA("ProximityPrompt") then prompt=d; break end end
    if not prompt then atualizarDebug("❌ Sem prompt em "..item.Name); return false end
    local char = lp.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return false end
    local posItem = item.PrimaryPart.Position
    local slotsAntes = contarSlotsOcupados()
    local distanciaSeguranca = stalkerPerto and 5 or 3
    local direcao = (root.Position-posItem)
    if direcao.Magnitude<0.1 then direcao=Vector3.new(distanciaSeguranca,0,0) else direcao=direcao.Unit end
    local posFinal = posItem+direcao*distanciaSeguranca
    posFinal = Vector3.new(posFinal.X, posFinal.Y+ALTURA_SEGURA, posFinal.Z)
    root.CFrame = CFrame.new(posFinal)
    task.wait(0.6)
    if verificarVoidAgressivo() then return false end
    atualizarDebug("🔧 Tentando pegar "..item.Name.."...")
    local fp = fireproximityprompt or (getgenv and getgenv().fireproximityprompt)
    if fp then
        pcall(function() fp(prompt) end)
        task.wait(0.8)
        if contarSlotsOcupados()>slotsAntes then atualizarDebug("✅ Pegou "..item.Name.." (fireproximityprompt)"); return true end
    end
    pcall(function() prompt:InputHoldBegin() end)
    task.wait(prompt.HoldDuration+0.5)
    pcall(function() prompt:InputHoldEnd() end)
    task.wait(0.6)
    local pegou = contarSlotsOcupados()>slotsAntes
    atualizarDebug(pegou and ("✅ Pegou "..item.Name) or ("❌ Falhou em "..item.Name))
    return pegou
end
-- K R L L X - V18.37 - BLOCO 8/8
local function acharBotaoLargarUI()
    local playerGui = lp:FindFirstChild("PlayerGui")
    if not playerGui then return nil end
    for _, gui in ipairs(playerGui:GetDescendants()) do
        if (gui:IsA("TextButton") or gui:IsA("ImageButton")) and gui.Visible then
            local texto=""
            pcall(function() texto=gui.Text end)
            texto=(texto or ""):upper()
            if texto=="LARGAR" or texto=="DROP" or texto=="SOLTAR" then return gui end
        end
    end
    return nil
end

local function largarItemAtual()
    local char = lp.Character
    if not char then return false end
    local toolMao = char:FindFirstChildOfClass("Tool")
    if not toolMao then return false end
    atualizarDebug("🔧 Largando: "..toolMao.Name)
    local btnLargar = acharBotaoLargarUI()
    if btnLargar then
        pcall(function() btnLargar.MouseButton1Click:Fire() end)
        pcall(function() btnLargar:Activate() end)
        pcall(function() btnLargar:Fire() end)
        task.wait(1)
        if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com botão UI!"); verificarBotoesMobile(); return true end
    end
    pcall(function() toolMao:Activate() end)
    task.wait(1)
    if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com Activate()!"); verificarBotoesMobile(); return true end
    pcall(function() if keypress then keypress(0x51); task.wait(0.1); keyrelease(0x51) end end)
    task.wait(1)
    if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com tecla Q!"); verificarBotoesMobile(); return true end
    local backpack = lp:FindFirstChild("Backpack")
    if backpack then
        pcall(function() toolMao.Parent=backpack end)
        task.wait(0.5)
        if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Guardou no Backpack!"); verificarBotoesMobile(); return true end
    end
    atualizarDebug("❌ Falhou em largar "..toolMao.Name)
    verificarBotoesMobile()
    return false
end

local function largarTudo()
    local char = lp.Character
    if not char then atualizarDebug("❌ Sem personagem!"); return false end
    garantirColisaoAtiva()
    teleportarElevador()
    task.wait(2)
    if verificarVoidAgressivo() then return false end
    local backpack = lp:FindFirstChild("Backpack")
    if not backpack then atualizarDebug("❌ Sem backpack!"); return false end
    local itensLargados = 0
    atualizarDebug("📦 Largando no elevador...")
    for i=1,15 do
        if not autoFarmAtivo then break end
        local toolBackpack = nil
        for _, item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then toolBackpack=item; break end end
        if toolBackpack then pcall(function() toolBackpack.Parent=char end); task.wait(0.6) end
        local toolMao = char:FindFirstChildOfClass("Tool")
        if not toolMao then atualizarDebug("✅ Esvaziou!"); verificarBotoesMobile(); return true end
        if largarItemAtual() then itensLargados=itensLargados+1; atualizarDebug("📊 Largados: "..itensLargados)
        else if itensLargados==0 and i>=3 then atualizarDebug("⚠️ Falhou 3x, saindo..."); break end end
        task.wait(0.6)
    end
    verificarBotoesMobile()
    local aindaTem = false
    for _, item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then aindaTem=true; break end end
    if char:FindFirstChildOfClass("Tool") then aindaTem=true end
    return not aindaTem
end

Ctg(scAF, "autoFarmItens", "autoFarmItensDesc", 130, function(v)
    autoFarmAtivo=v; metaBatida=false
    if v then atualizarStatus("▶️ Iniciando farm..."); atualizarDebug("🔍 Começando..."); garantirColisaoAtiva()
    else atualizarStatus("⏸️ Parado"); atualizarDebug("🔍 Parado") end
end, false)

Csl(scAF, "slotsMax", 180, 5, 8, 8, function(v) slotsMaximo=v end)

local resetBtn = C("TextButton", {Size=UDim2.new(1,-10,0,40), Position=UDim2.fromOffset(5,230), BackgroundColor3=BTN_BG, BackgroundTransparency=0.35, Text="🔄 RESETAR ESTATÍSTICAS", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=13}, scAF)
C("UICorner", {CornerRadius=UDim.new(0,10)}, resetBtn)
C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.5}, resetBtn)
resetBtn.MouseButton1Click:Connect(function()
    ciclosFeitos=0; lucroTotal=0; itensFalhos={}; metaBatida=false
    if ciclosLabel then ciclosLabel.Text="Ciclos: 0" end
    if lucroLabel then lucroLabel.Text="Lucro: $0" end
    atualizarDebug("🔄 Resetado")
end)

task.spawn(function()
    local ultimoProgresso=os.clock(); local slotsAnteriores=-1; local modoLargando=false
    local contagemSemItem=0; local falhasLargar=0; local esperandoElevador=false; local pisoAntesMeta=0
    while rodando do
        lerMetaFase()
        if autoFarmAtivo and math.floor(os.clock())%5==0 then verificarBotoesMobile() end
        if autoFarmAtivo then
            garantirColisaoAtiva(); verificarStalkerPerto()
            local char=lp.Character; local root=char and char:FindFirstChild("HumanoidRootPart")
            if root then
                verificarVoidAgressivo()
                if metaBatida and not esperandoElevador then
                    esperandoElevador=true; pisoAntesMeta=pisoAtual; autoFarmAtivo=false
                    atualizarStatus("🎯 Meta batida! Voltando ao elevador..."); teleportarElevador(); task.wait(3)
                end
                if esperandoElevador then
                    lerMetaFase()
                    if pisoAtual>pisoAntesMeta or pisoAtual==0 then
                        esperandoElevador=false; metaBatida=false; autoFarmAtivo=true; itensFalhos={}
                        atualizarStatus("🛗 Elevador abriu! Continuando..."); atualizarDebug("🔍 Piso "..pisoAntesMeta.." → "..pisoAtual); task.wait(2)
                    else atualizarStatus("⏳ Aguardando elevador (Piso "..pisoAtual..")..."); task.wait(2) end
                    task.wait(0.5)
                else
                    limparCooldowns()
                    local slotsOcupados=contarSlotsOcupados()
                    if slotsOcupados~=slotsAnteriores then ultimoProgresso=os.clock(); slotsAnteriores=slotsOcupados end
                    if os.clock()-ultimoProgresso>30 then
                        itensFalhos={}; modoLargando=false; falhasLargar=0; ultimoProgresso=os.clock()
                        atualizarStatus("⚠️ Resetando (30s)"); atualizarDebug("🔍 Watchdog"); task.wait(2)
                    end
                    if slotsOcupados>=slotsMaximo or modoLargando then
                        modoLargando=true; atualizarStatus("Cheio! Largando...")
                        if largarTudo() then
                            modoLargando=false; falhasLargar=0; ciclosFeitos=ciclosFeitos+1; lucroTotal=lucroTotal+100
                            if ciclosLabel then ciclosLabel.Text="Ciclos: "..ciclosFeitos end
                            if lucroLabel then lucroLabel.Text="Lucro: ~$"..lucroTotal end
                            atualizarStatus("✅ Largou! Ciclo "..ciclosFeitos); ultimoProgresso=os.clock()
                        else
                            falhasLargar=falhasLargar+1; atualizarStatus("❌ Falhou em largar ("..falhasLargar..")")
                            if falhasLargar>=3 then modoLargando=false; falhasLargar=0; itensFalhos={} end
                            task.wait(2)
                        end
                        task.wait(1)
                    else
                        local item, valor=acharItemMaisCaro()
                        if item then
                            contagemSemItem=0; atualizarStatus("Pegando "..item.Name.." ($"..valor..")")
                            if pegarItem(item) then ultimoProgresso=os.clock() else marcarItemFalho(item); atualizarStatus("⚠️ Falhou em "..item.Name) end
                            task.wait(0.4)
                        else
                            contagemSemItem=contagemSemItem+1; atualizarStatus("Sem itens ("..contagemSemItem..")")
                            if contagemSemItem>5 then itensFalhos={}; contagemSemItem=0 end
                            task.wait(3)
                        end
                    end
                end
            else atualizarStatus("Aguardando spawn..."); task.wait(2) end
        else
            if not esperandoElevador then modoLargando=false; contagemSemItem=0; falhasLargar=0 end
            task.wait(1)
        end
        task.wait(0.3)
    end
end)

-- ABA 5: TELEPORTE
local p3 = pages[5]
local sc3 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p3)

local function teleportarParaElevador()
    local char=lp.Character
    if char then local root=char:FindFirstChild("HumanoidRootPart"); if root then root.CFrame=CFrame.new(222.99313354492188,2.9980249404907227,365.6459655761719) end end
end

local function teleportarItemCaro()
    local item=acharItemMaisCaro()
    if item and item.PrimaryPart then teleportarSimples(item.PrimaryPart.Position) end
end

local function criarBotaoElegante(pai, texto, corTexto, y, callback)
    local btn=C("TextButton", {Size=UDim2.new(1,-10,0,48), Position=UDim2.fromOffset(5,y), BackgroundColor3=BTN_BG, BackgroundTransparency=0.35, Text=texto, TextColor3=corTexto or W, Font=Enum.Font.GothamBlack, TextSize=13, ZIndex=13}, pai)
    C("UICorner", {CornerRadius=UDim.new(0,10)}, btn)
    C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.5}, btn)
    btn.MouseEnter:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.2}):Play() end) end)
    btn.MouseLeave:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.35}):Play() end) end)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

criarBotaoElegante(sc3, "🛗 TELEPORTAR PARA ELEVADOR", TC, 10, teleportarParaElevador)
criarBotaoElegante(sc3, "💰 TP ITEM MAIS CARO (fora safe zones)", DOURADO, 65, teleportarItemCaro)

local painelItemCaro = C("Frame", {Size=UDim2.fromOffset(220,70), Position=UDim2.new(0,10,0,170), BackgroundColor3=Color3.fromRGB(25,25,30), BackgroundTransparency=0.2, Visible=false, ZIndex=900, Active=false}, sg)
C("UICorner", {CornerRadius=UDim.new(0,14)}, painelItemCaro)
C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.6}, painelItemCaro)
local dragHandleItem = C("Frame", {Size=UDim2.new(1,0,0,14), Position=UDim2.new(0,0,0,0), BackgroundTransparency=1, ZIndex=905, Active=true}, painelItemCaro)
local itemCaroLabel = C("TextLabel", {Size=UDim2.new(1,-16,0,26), Position=UDim2.fromOffset(8,6), BackgroundTransparency=1, Text="🏆 Procurando...", TextColor3=DOURADO, Font=Enum.Font.GothamBlack, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=901}, painelItemCaro)
local itemCaroInfo = C("TextLabel", {Size=UDim2.new(1,-16,0,22), Position=UDim2.new(0,8,0,32), BackgroundTransparency=1, Text="Valor: $0 | Dist: --m", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=901}, painelItemCaro)
local itemCaroBtn = C("TextButton", {Size=UDim2.new(1,-16,0,18), Position=UDim2.fromOffset(8,50), BackgroundColor3=BTN_BG, BackgroundTransparency=0.3, Text="⚡ IR AGORA", TextColor3=DOURADO, Font=Enum.Font.GothamBlack, TextSize=10, ZIndex=902, Active=true}, painelItemCaro)
C("UICorner", {CornerRadius=UDim.new(0,6)}, itemCaroBtn)
C("UIStroke", {Color=DOURADO, Thickness=1, Transparency=0.5}, itemCaroBtn)
itemCaroBtn.MouseButton1Click:Connect(teleportarItemCaro)

local function criarPainelDragavel(painel, dragHandle)
    local drag, dragStart, dragOrig=false, nil, nil
    Conectar(dragHandle.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true; dragStart=i.Position; dragOrig=painel.Position; i.Changed:Connect(function() if i.UserInputState==Enum.UserInputState.End then drag=false end end) end end)
    Conectar(U.InputChanged, function(i)
        if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            local delta=i.Position-dragStart; local cam=workspace.CurrentCamera
            if cam then local vps=cam.ViewportSize; painel.Position=UDim2.fromOffset(math.clamp(dragOrig.X.Offset+delta.X,0,vps.X-painel.AbsoluteSize.X), math.clamp(dragOrig.Y.Offset+delta.Y,0,vps.Y-painel.AbsoluteSize.Y)) end
        end
    end)
    Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end end)
end
criarPainelDragavel(painelItemCaro, dragHandleItem)

task.spawn(function()
    while rodando do
        if painelItemCaro.Visible then
            local item, valor=acharItemMaisCaro()
            if item and item.PrimaryPart then
                itemCaroLabel.Text="🏆 "..item.Name
                local dist="???"
                local char=lp.Character
                if char then local root=char:FindFirstChild("HumanoidRootPart"); if root then dist=tostring(math.floor((root.Position-item.PrimaryPart.Position).Magnitude)).."m" end end
                itemCaroInfo.Text="Valor: $"..valor.." | Dist: "..dist
            else itemCaroLabel.Text="🏆 Nenhum item"; itemCaroInfo.Text="Valor: $0 | Dist: ---" end
        end
        task.wait(1)
    end
end)

local painelItemVisivel=false
local toggleItemBtn=criarBotaoElegante(sc3, "📌 MOSTRAR ITEM MAIS CARO", W, 120, function()
    painelItemVisivel=not painelItemVisivel
    if painelItemCaro and painelItemCaro.Parent then painelItemCaro.Visible=painelItemVisivel end
    if toggleItemBtn and toggleItemBtn.Parent then toggleItemBtn.Text=painelItemVisivel and "📌 OCULTAR ITEM MAIS CARO" or "📌 MOSTRAR ITEM MAIS CARO" end
end)

local painelTp=C("Frame", {Size=UDim2.fromOffset(180,60), Position=UDim2.new(0,10,0,100), BackgroundColor3=Color3.fromRGB(25,25,30), BackgroundTransparency=0.2, Visible=false, ZIndex=900, Active=false}, sg)
C("UICorner", {CornerRadius=UDim.new(0,14)}, painelTp)
C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.6}, painelTp)
local dragHandleTp=C("Frame", {Size=UDim2.new(1,0,0,14), Position=UDim2.new(0,0,0,0), BackgroundTransparency=1, ZIndex=905, Active=true}, painelTp)
local tpRapidoBtn=C("TextButton", {Size=UDim2.new(1,-16,1,-16), Position=UDim2.fromOffset(8,8), BackgroundColor3=BTN_BG, BackgroundTransparency=0.3, Text="🛗 TP ELEVADOR", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=901, Active=true}, painelTp)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tpRapidoBtn)
C("UIStroke", {Color=TC, Thickness=1, Transparency=0.5}, tpRapidoBtn)
tpRapidoBtn.MouseButton1Click:Connect(teleportarParaElevador)
tpRapidoBtn.MouseEnter:Connect(function() pcall(function() T:Create(tpRapidoBtn,TweenInfo.new(0.15),{BackgroundTransparency=0.15}):Play() end) end)
tpRapidoBtn.MouseLeave:Connect(function() pcall(function() T:Create(tpRapidoBtn,TweenInfo.new(0.15),{BackgroundTransparency=0.3}):Play() end) end)
criarPainelDragavel(painelTp, dragHandleTp)

local painelVisivel=false
local togglePainelBtn=criarBotaoElegante(sc3, "📌 MOSTRAR TP RÁPIDO", W, 175, function()
    painelVisivel=not painelVisivel
    if painelTp and painelTp.Parent then painelTp.Visible=painelVisivel end
    if togglePainelBtn and togglePainelBtn.Parent then togglePainelBtn.Text=painelVisivel and "📌 OCULTAR TP RÁPIDO" or "📌 MOSTRAR TP RÁPIDO" end
end)

-- LÓGICA GERAL
        end)
C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.6}, painelTp)


C("UIStroke", {Color=TC, Thickness=1, Transparency=0.5}, tpRapidoBtn)


local itemCaroBtn = C("TextButton", {Size=UDim2.new(1,-16,0,18), Position=UDim2.fromOffset(8,50), BackgroundColor3=BTN_BG, BackgroundTransparency=0.3, Text="⚡ IR AGORA", TextColor3=DOURADO, Font=Enum.Font.GothamBlack, TextSize=10, ZIndex=902, Active=true}, painelItemCaro)
        if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
tpRapidoBtn.MouseLeave:Connect(function() pcall(function() T:Create(tpRapidoBtn,TweenInfo.new(0.15),{BackgroundTransparency=0.3}):Play() end) end)
        mf.Visible=true; mf.Position=UDim2.new(0.5,-260,1.2,0); mf.BackgroundTransparency=0.25
        cT:Play()
task.spawn(function()
    if op then
        if painelItemCaro.Visible then
            if item and item.PrimaryPart then
    if togglePainelBtn and togglePainelBtn.Parent then togglePainelBtn.Text=painelVisivel and "📌 OCULTAR TP RÁPIDO" or "📌 MOSTRAR TP RÁPIDO" end
        T:Create(mf,TweenInfo.new(0.5,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,-260,0.5,-155)}):Play()
            if mf and mf.Parent then mf.Visible=false end
local function teleportarItemCaro()
local function criarBotaoElegante(pai, texto, corTexto, y, callback)
task.spawn(function()
C("TextLabel", {Size=UDim2.new(1,-20,0,60), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text=getT("fechar_titulo"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=15, TextWrapped=true, ZIndex=10001, TextXAlignment=Enum.TextXAlignment.Center}, cG2)
    btn.MouseLeave:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.35}):Play() end) end)
    Conectar(dragHandle.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true; dragStart=i.Position; dragOrig=painel.Position; i.Changed:Connect(function() if i.UserInputState==Enum.UserInputState.End then drag=false end end) end end)
    end
local painelVisivel=false
end)
local itemCaroLabel = C("TextLabel", {Size=UDim2.new(1,-16,0,26), Position=UDim2.fromOffset(8,6), BackgroundTransparency=1, Text="🏆 Procurando...", TextColor3=DOURADO, Font=Enum.Font.GothamBlack, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=901}, painelItemCaro)
        cT.Completed:Connect(function()
            if mb and mb.Parent then mb.Visible=true; mb.BackgroundTransparency=1; mb.Position=UDim2.new(savedMbPos.X.Scale,savedMbPos.X.Offset,savedMbPos.Y.Scale-0.08,savedMbPos.Y.Offset); T:Create(mb,TweenInfo.new(0.4,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=savedMbPos,BackgroundTransparency=0.4}):Play() end
local sc3 = C("ScrollingFrame", {Size=UDim2.new(1,-10,1,-10), Position=UDim2.fromOffset(5,5), BackgroundTransparency=1, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,300)}, p3)
criarBotaoElegante(sc3, "🛗 TELEPORTAR PARA ELEVADOR", TC, 10, teleportarParaElevador)
    else
Conectar(yB.MouseButton1Click, function() autoFarmAtivo=false; antiJumpscareAtivo=false; for model, _ in pairs(todosEsp) do destruirEsp(model) end; todosEsp={}; LimparConexoes(); if sg and sg.Parent then sg:Destroy() end end)
        T:Create(mb,TweenInfo.new(0.35,Enum.EasingStyle.Quart,Enum.EasingDirection.InOut),{BackgroundTransparency=1,Position=UDim2.new(savedMbPos.X.Scale,savedMbPos.X.Offset,savedMbPos.Y.Scale-0.08,savedMbPos.Y.Offset)}):Play()
local function criarPainelDragavel(painel, dragHandle)
local nB=C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(1,-130,1,-50), BackgroundTransparency=1, Text=getT("nao"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
    end

criarPainelDragavel(painelItemCaro, dragHandleItem)
end
local painelItemVisivel=false
    if toggleItemBtn and toggleItemBtn.Parent then toggleItemBtn.Text=painelItemVisivel and "📌 OCULTAR ITEM MAIS CARO" or "📌 MOSTRAR ITEM MAIS CARO" end
-- SPLASH
end
    Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end end)
    local splashActive=true
        local cT=T:Create(mf,TweenInfo.new(0.4,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.new(0.5,-260,1.2,0)})
    if painelTp and painelTp.Parent then painelTp.Visible=painelVisivel end
        end
Conectar(U.InputChanged, function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; mf.Position=UDim2.fromOffset(math.clamp(dp.X+(i.Position.X-ds2.X),0,math.max(0,vps.X-mf.AbsoluteSize.X)), math.clamp(dp.Y+(i.Position.Y-ds2.Y),0,math.max(0,vps.Y-mf.AbsoluteSize.Y))) end end)
Conectar(nB.MouseButton1Click, function() local cT=T:Create(cG2,TweenInfo.new(0.2),{Position=UDim2.new(0.5,-150,1.2,0)}); cT:Play(); cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible=false end end) end)
        task.wait(1)
    painelVisivel=not painelVisivel
Conectar(tb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local pos=i.Position; if pos.X>mBtn.AbsolutePosition.X then return end; dr=true; ds2=i.Position; dp=Vector2.new(mf.AbsolutePosition.X,mf.AbsolutePosition.Y) end end)
C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.6}, painelItemCaro)
        end
    C("UIStroke", {Color=Color3.fromRGB(80,80,90), Thickness=1, Transparency=0.5}, btn)
itemCaroBtn.MouseButton1Click:Connect(teleportarItemCaro)
                local char=lp.Character
    local char=lp.Character
end
                itemCaroInfo.Text="Valor: $"..valor.." | Dist: "..dist
-- ABA 5: TELEPORTE
local painelItemCaro = C("Frame", {Size=UDim2.fromOffset(220,70), Position=UDim2.new(0,10,0,170), BackgroundColor3=Color3.fromRGB(25,25,30), BackgroundTransparency=0.2, Visible=false, ZIndex=900, Active=false}, sg)
C("UICorner", {CornerRadius=UDim.new(0,6)}, itemCaroBtn)
            local delta=i.Position-dragStart; local cam=workspace.CurrentCamera
            local item, valor=acharItemMaisCaro()
                itemCaroLabel.Text="🏆 "..item.Name
    local item=acharItemMaisCaro()
    local btn=C("TextButton", {Size=UDim2.new(1,-10,0,48), Position=UDim2.fromOffset(5,y), BackgroundColor3=BTN_BG, BackgroundTransparency=0.35, Text=texto, TextColor3=corTexto or W, Font=Enum.Font.GothamBlack, TextSize=13, ZIndex=13}, pai)
    while rodando do
local yB=C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(0,20,1,-50), BackgroundTransparency=1, Text=getT("sim"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
    btn.MouseButton1Click:Connect(callback)
    Conectar(U.InputChanged, function(i)
local togglePainelBtn=criarBotaoElegante(sc3, "📌 MOSTRAR TP RÁPIDO", W, 175, function()
local itemCaroInfo = C("TextLabel", {Size=UDim2.new(1,-16,0,22), Position=UDim2.new(0,8,0,32), BackgroundTransparency=1, Text="Valor: $0 | Dist: --m", TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=901}, painelItemCaro)

criarBotaoElegante(sc3, "💰 TP ITEM MAIS CARO (fora safe zones)", DOURADO, 65, teleportarItemCaro)

    local drag, dragStart, dragOrig=false, nil, nil
Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position=UDim2.new(0.5,-150,1.2,0); T:Create(cG2,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,-150,0.5,-90)}):Play() end)
end)
local cG2=C("Frame", {Size=UDim2.fromOffset(300,180), Position=UDim2.new(.5,-150,.5,-90), BackgroundColor3=DB, BackgroundTransparency=0.1, Visible=false, ZIndex=10000}, sg); C("UICorner", {CornerRadius=UDim.new(0,16)}, cG2); C("UIStroke", {Color=TC, Thickness=1.5}, cG2)


local toggleItemBtn=criarBotaoElegante(sc3, "📌 MOSTRAR ITEM MAIS CARO", W, 120, function()
end)
task.delay(25, function() pcall(function() if ig and ig.Parent then ig:Destroy() end end) end)

end
    pcall(function()
    end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)
    end
local dragHandleItem = C("Frame", {Size=UDim2.new(1,0,0,14), Position=UDim2.new(0,0,0,0), BackgroundTransparency=1, ZIndex=905, Active=true}, painelItemCaro)
        task.wait(0.3)
    btn.MouseEnter:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.2}):Play() end) end)

    if char then local root=char:FindFirstChild("HumanoidRootPart"); if root then root.CFrame=CFrame.new(222.99313354492188,2.9980249404907227,365.6459655761719) end end

            else itemCaroLabel.Text="🏆 Nenhum item"; itemCaroInfo.Text="Valor: $0 | Dist: ---" end
local p3 = pages[5]
            if cam then local vps=cam.ViewportSize; painel.Position=UDim2.fromOffset(math.clamp(dragOrig.X.Offset+delta.X,0,vps.X-painel.AbsoluteSize.X), math.clamp(dragOrig.Y.Offset+delta.Y,0,vps.Y-painel.AbsoluteSize.Y)) end
    if item and item.PrimaryPart then teleportarSimples(item.PrimaryPart.Position) end
    painelItemVisivel=not painelItemVisivel

        T:Create(ig,TweenInfo.new(1.5),{BackgroundTransparency=0.3}):Play(); task.wait(1.5)
end)
        end
    if painelItemCaro and painelItemCaro.Parent then painelItemCaro.Visible=painelItemVisivel end
        T:Create(gTop,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.2}):Play()

        T:Create(gBot,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.2}):Play()
        task.wait(2.0)
        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(gTop,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.6}):Play()
                T:Create(gBot,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.2}):Play()
                T:Create(gBot,TweenInfo.new(1.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.2}):Play()
                task.wait(1.5)
            end
        end)
        local tw1=T:Create(lc,TweenInfo.new(1.2,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,0,0.5,0)}); tw1:Play(); tw1.Completed:Wait()
        local twShine=T:Create(splashShine,TweenInfo.new(0.9,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Offset=Vector2.new(1,0)}); twShine:Play()
        local twGlowIn=T:Create(tvStroke,TweenInfo.new(0.3,Enum.EasingStyle.Sine),{Transparency=0,Thickness=5}); twGlowIn:Play()
        local twScaleUp=T:Create(tvTitle,TweenInfo.new(0.3,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{TextSize=105}); twScaleUp:Play()
        task.delay(0.35, function()
            if tvStroke and tvStroke.Parent then T:Create(tvStroke,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{Transparency=1,Thickness=2}):Play() end
            if tvTitle and tvTitle.Parent then T:Create(tvTitle,TweenInfo.new(0.5,Enum.EasingStyle.Sine),{TextSize=95}):Play() end
        end)
        task.wait(1.1)
        local tw2=T:Create(lc,TweenInfo.new(1.0,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.25,0,0.5,0)}); tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)
        pcall(function()
            local pokeImg=C("ImageLabel", {Size=UDim2.fromOffset(360,360), Position=UDim2.new(0.85,0,1.5,0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=10003}, ig)
            T:Create(pokeImg,TweenInfo.new(1.0,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.85,0,0.5,0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg,TweenInfo.new(1.0,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.new(0.85,0,1.5,0)}):Play()
            task.wait(1); if pokeImg and pokeImg.Parent then pokeImg:Destroy() end
        end)
        local tw3=T:Create(lc,TweenInfo.new(1.2,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,0,0.5,0)}); tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)
        splashActive=false; task.wait(0.1)
        T:Create(gTop,TweenInfo.new(1.5),{BackgroundTransparency=1}):Play()
        T:Create(gBot,TweenInfo.new(1.5),{BackgroundTransparency=1}):Play()
        T:Create(ig,TweenInfo.new(1.5),{BackgroundTransparency=1}):Play()
        local tw4=T:Create(lc,TweenInfo.new(1.2,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.new(0.5,0,-0.5,0)}); tw4:Play(); task.wait(1.2)
        if ig and ig.Parent then ig:Destroy() end
    end)
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if mf and mf.Parent and not mf.Visible then TUI() end
end)
