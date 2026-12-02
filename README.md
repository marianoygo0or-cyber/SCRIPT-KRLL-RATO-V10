-- K R L L X - V18.0 (PARTE 1/5)
local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local L = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")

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
        if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"; sg.IgnoreGuiInset = true; sg.ResetOnSpawn = false; sg.DisplayOrder = 999
local hui = nil
pcall(function() hui = gethui() end)
if hui and typeof(hui) == "Instance" then sg.Parent = hui else sg.Parent = pg end

local function C(c, p, f) local o = Instance.new(c); for k, v in pairs(p) do o[k] = v end; o.Parent = f; return o end

local TC = Color3.fromRGB(100, 200, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local exName = identifyexecutor and identifyexecutor() or "Mobile"
local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end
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
        esp_rato = "ESP RATO", esp_rato_d = "Marca o monstro no mapa",
        esp_player = "ESP PLAYERS", esp_player_d = "Marca outros jogadores",
        esp_rayx = "RAY-X", esp_rayx_d = "Paredes semi-transparentes",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        idioma = "IDIOMA DO SCRIPT", ativar_tp = "ATIVAR BOTOES TP",
        config_titulo = "CONFIGURACOES", config_idioma = "IDIOMA DO SCRIPT", config_idioma_desc = "Escolha o idioma da interface",
        config_info = "INFORMACOES", config_executor = "Executor", config_jogador = "Jogador",
        tp_desc = "Ative a alavanca para mostrar os botoes de teleporte.",
        btn_salvar = "Salvar Posicao", btn_tp = "Teleportar",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando...", on = "ON", off = "OFF",
        tp_salvo = "Posicao salva!", tp_tp = "Teleportado!", tp_erro = "Salve uma posicao primeiro",
        tp_salvo_f5 = "Posicao salva (F5)", tp_tp_f6 = "Teleportado (F6)"
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT", config = "CONFIG",
        vel = "Speed", pulo = "Jump", inf_jump = "INFINITE JUMP", inf_jump_d = "Jump infinitely in the air",
        fly = "FLY", fly_d = "Fly freely around the map",
        fullbright = "FULLBRIGHT", fullbright_d = "Full lighting",
        esp_rato = "RAT ESP", esp_rato_d = "Highlights the monster on the map",
        esp_player = "PLAYER ESP", esp_player_d = "Highlights other players",
        esp_rayx = "RAY-X", esp_rayx_d = "Semi-transparent walls",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        idioma = "SCRIPT LANGUAGE", ativar_tp = "ENABLE TP BUTTONS",
        config_titulo = "SETTINGS", config_idioma = "SCRIPT LANGUAGE", config_idioma_desc = "Choose the interface language",
        config_info = "INFORMATION", config_executor = "Executor", config_jogador = "Player",
        tp_desc = "Enable the toggle to show teleport buttons.",
        btn_salvar = "Save Position", btn_tp = "Teleport",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading...", on = "ON", off = "OFF",
        tp_salvo = "Position saved!", tp_tp = "Teleported!", tp_erro = "Save a position first",
        tp_salvo_f5 = "Position saved (F5)", tp_tp_f6 = "Teleported (F6)"
    }
}

local uiTexts = {}
local function getT(key) return L_UI[Lang][key] or key end

local frames=0; local lastTime=os.clock()

-- SPLASH
local ig=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=1,ZIndex=10000},sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient"); g.Rotation = rot; g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)}); g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04); local gBot = makeFullGlow(270, 0.04)
local lc=C("Frame",{Size=UDim2.fromOffset(300,120),Position=UDim2.new(0.5, 0, 1.5, 0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
C("TextLabel",{Size=UDim2.new(1,0,0,75),BackgroundTransparency=1,Text="KRLL X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=70,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
C("TextLabel",{Size=UDim2.new(1,0,0,50),Position=UDim2.new(0,0,0,70),BackgroundTransparency=1,Text="V18.0",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=45,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

-- FPS
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.3,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta = i.Position - fpsStart; local cam = workspace.CurrentCamera; if not cam then return end; local vps = cam.ViewportSize; local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale; local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X; local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y; local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y; if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end; if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end; fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then 
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames=0; lastTime=os.clock() 
    end
end)

-- MENU BAR (COM BRILHO ANIMADO E ICONE CORRETO)
local mb=C("Frame",{Size=UDim2.fromOffset(350,20),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.4,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),NumberSequenceKeypoint.new(0.5, 0),NumberSequenceKeypoint.new(1, 1)}); shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position = UDim2.new(-1, 0, 0, 0); local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel",{Size=UDim2.fromOffset(50,20),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.0",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)
C("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=1000},mb)
local mp=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,0,0),BackgroundTransparency=1,Text="≡",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Center,TextYAlignment=Enum.TextYAlignment.Center,ZIndex=1001},mb)
local dM,sM,oM=false,nil,nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize; if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end; dM=true;sM=i.Position;oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)
-- K R L L X - V18.0 (PARTE 2/5)
-- PAINEL
local mf=C("Frame",{Size=UDim2.fromOffset(500,300),Position=UDim2.new(.5,-250,.5,-150),BackgroundColor3=DB,BackgroundTransparency=0.35,Visible=false,ZIndex=10},sg)
C("UICorner",{CornerRadius=UDim.new(0,20)},mf)

local tb=C("Frame",{Size=UDim2.new(1,0,0,50),BackgroundTransparency=1,ZIndex=11},mf)
pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(35,35),Position=UDim2.fromOffset(8,7),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=12},tb) end)
C("TextLabel",{Size=UDim2.fromOffset(150,20),Position=UDim2.fromOffset(50,15),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},tb)
C("TextLabel",{Size=UDim2.fromOffset(150,15),Position=UDim2.fromOffset(8,33),BackgroundTransparency=1,Text="MAPA: "..mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},tb)
local mBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-75,0,7.5),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=24,ZIndex=12},tb)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-40,0,7.5),BackgroundTransparency=1,Text="X",TextColor3=TC,Font=Enum.Font.GothamBold,TextSize=22,ZIndex=12},tb)

local sb=C("Frame",{Size=UDim2.new(0,130,1,-75),Position=UDim2.fromOffset(15,60),BackgroundColor3=DB,BackgroundTransparency=0.5,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local ca=C("Frame",{Size=UDim2.new(1,-165,1,-75),Position=UDim2.fromOffset(150,60),BackgroundColor3=Color3.fromRGB(15,15,15),BackgroundTransparency=0.6,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)

local tabs = {}
local tabNames = {"creditos", "principal", "esp", "teleporte", "config"}
local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    teleporte = "rbxassetid://112583377525392",
    config = "rbxassetid://109756843849644"
}
for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10, 10 + (i-1)*34),BackgroundColor3=isActive and TC or Color3.fromRGB(50,50,50),Text="       "..getT(key),TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13,TextXAlignment=Enum.TextXAlignment.Left},sb)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then
        pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.fromOffset(6,7),BackgroundTransparency=1,Image=tabIcons[key],ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn) end)
    end
    tabs[i] = btn
    table.insert(uiTexts, {obj = btn, key = key, type = "Text"})
end
local pages = {}
for i = 1, 5 do pages[i] = C("Frame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Visible = (i==1), ZIndex = 12}, ca) end
local function ChangeTab(index) 
    for i, btn in ipairs(tabs) do 
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or Color3.fromRGB(50,50,50), TextColor3 = active and DB or W}):Play()
        pages[i].Visible = active 
    end 
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end

-- HELPERS UI
local aS=nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1);aS.f.Size=UDim2.new(sx,0,1,0);local v=math.floor(aS.m+(aS.x-aS.m)*sx);aS.l.Text=aS.t..": "..v;aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p,tKey,dKey,y,cb,defOn) 
    local f=C("Frame",{Size=UDim2.new(1,-10,0,45),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local tObj = C("TextLabel",{Size=UDim2.new(1,-50,0,18),Position=UDim2.fromOffset(0,2),BackgroundTransparency=1,Text=getT(tKey),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local dObj = C("TextLabel",{Size=UDim2.new(1,-50,0,14),Position=UDim2.fromOffset(0,20),BackgroundTransparency=1,Text=getT(dKey),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=9,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = tObj, key = tKey, type = "Text"}); table.insert(uiTexts, {obj = dObj, key = dKey, type = "Text"})
    local s=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,.5,-10),BackgroundColor3=Color3.fromRGB(60,60,60),Text="",ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},s)
    local c=C("Frame",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,2,.5,-8),BackgroundColor3=W,ZIndex=14},s); C("UICorner",{CornerRadius=UDim.new(1,0)},c)
    local o=defOn or false; if o then s.BackgroundColor3=TC;c.Position=UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function() 
        o=not o
        T:Create(s,TweenInfo.new(.2),{BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c,TweenInfo.new(.2),{Position=o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o) 
    end)
end

local function Csl(p,tKey,y,mn,mx,df,cb) 
    local f=C("Frame",{Size=UDim2.new(1,-10,0,50),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local l=C("TextLabel",{Size=UDim2.new(1,0,0,15),BackgroundTransparency=1,Text=getT(tKey)..": "..df,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    table.insert(uiTexts, {obj = l, key = tKey, type = "Slider", val = df})
    local b=C("Frame",{Size=UDim2.new(1,0,0,12),Position=UDim2.fromOffset(0,25),BackgroundColor3=Color3.fromRGB(60,60,60),ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},b)
    local fl=C("Frame",{Size=UDim2.new((df-mn)/(mx-mn),0,1,0),BackgroundColor3=TC,ZIndex=14},b); C("UICorner",{CornerRadius=UDim.new(1,0)},fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1);fl.Size=UDim2.new(sx,0,1,0);local v=math.floor(mn+(mx-mn)*sx);l.Text=getT(tKey)..": "..v;cb(v) end end)
end

-- ABA CREDITOS
local p0 = C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0, 0, 0, 430)},pages[1])
local avBox=C("Frame",{Size=UDim2.fromOffset(80,80),Position=UDim2.fromOffset(15,15),BackgroundColor3=W,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},avBox); C("ImageLabel",{Size=UDim2.new(1,-4,1,-4),Position=UDim2.fromOffset(2,2),BackgroundTransparency=1,Image=AI,ZIndex=14},avBox)
local crdBox=C("Frame",{Size=UDim2.new(1,-115,0,80),Position=UDim2.fromOffset(105,15),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},crdBox)
local crdTitle = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,8),BackgroundTransparency=1,Text=getT("creditos"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=14},crdBox); table.insert(uiTexts, {obj = crdTitle, key = "creditos", type = "Text"})
local criadorLabel = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,32),BackgroundTransparency=1,Text=getT("criador"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox); table.insert(uiTexts, {obj = criadorLabel, key = "criador", type = "Text"})
local ajudanteLabel = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,52),BackgroundTransparency=1,Text=getT("ajudante"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox); table.insert(uiTexts, {obj = ajudanteLabel, key = "ajudante", type = "Text"})
local mapContainer = C("Frame",{Size=UDim2.new(1,-30,0,195),Position=UDim2.fromOffset(15,105),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},mapContainer)
local mapPhotoBox = C("Frame",{Size=UDim2.new(1,-20,0,130),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,ClipsDescendants=true,ZIndex=14},mapContainer); C("UICorner",{CornerRadius=UDim.new(0,8)},mapPhotoBox)
local loadingTxt = C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loading"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},mapPhotoBox); table.insert(uiTexts, {obj = loadingTxt, key = "loading", type = "Text"})
local mapImg = C("ImageLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ScaleType=Enum.ScaleType.Crop,ZIndex=15},mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel",{Size=UDim2.new(1,-20,0,25),Position=UDim2.fromOffset(10,145),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
local jogadoresLabel = C("TextLabel",{Size=UDim2.new(1,-20,0,20),Position=UDim2.fromOffset(10,165),BackgroundTransparency=1,Text=#P:GetPlayers().." "..getT("online"),TextColor3=TC,Font=Enum.Font.GothamMedium,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer); table.insert(uiTexts, {obj = jogadoresLabel, key = "online", type = "Players"})
local infoB=C("Frame",{Size=UDim2.fromOffset(80,100),Position=UDim2.fromOffset(15,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,8),BackgroundTransparency=1,Text=lp.Name,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,40),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,70),BackgroundTransparency=1,Text=exName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
local tmpBox=C("Frame",{Size=UDim2.new(1,-115,0,100),Position=UDim2.fromOffset(105,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},tmpBox)
local tmpTitle = C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,15),BackgroundTransparency=1,Text=getT("tempo"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=14},tmpBox); table.insert(uiTexts, {obj = tmpTitle, key = "tempo", type = "Text"})
local tmpDesc = C("TextLabel",{Size=UDim2.new(1,-10,0,40),Position=UDim2.fromOffset(5,40),BackgroundTransparency=1,Text=getT("desc"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},tmpBox); table.insert(uiTexts, {obj = tmpDesc, key = "desc", type = "Text"})
-- K R L L X - V18.0 (PARTE 3/5)
-- ABA PRINCIPAL
local p1 = pages[2]
local sc1=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,300)},p1)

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
Conectar(U.JumpRequest, function() if infJumpEnabled and rodando then local char = lp.Character; if char and char:FindFirstChild("Humanoid") then char.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping) end end end)

Ctg(sc1, "fly", "fly_d", 170, function(v)
    if v then
        pcall(function()
            loadstring(game:HttpGet("https://luau.pro/storage/FLY-GUI.lua"))()
        end)
    end
end, false)

Ctg(sc1, "fullbright", "fullbright_d", 220, function(v)
    if v then L.Brightness = 3; L.ClockTime = 12; L.Ambient = Color3.fromRGB(255,255,255); L.OutdoorAmbient = Color3.fromRGB(255,255,255)
    else L.Brightness = 1; L.ClockTime = 14; L.Ambient = Color3.fromRGB(70,70,70); L.OutdoorAmbient = Color3.fromRGB(128,128,128) end
end, false)

-- ABA ESP (COM RAY-X)
local p2 = pages[3]
local sc2=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=0,CanvasSize=UDim2.fromOffset(0,200)},p2)
local espRatoEnabled, espPlayerEnabled, rayXEnabled = false, false, false
local espObjects, espPlayersObjects = {}, {}
local partesOriginais = {}

local function createESP(obj, targetPart, color, textStr)
    if not obj or not obj.Parent or not targetPart then return nil end
    for _, item in ipairs(espObjects) do if item.obj == obj then return nil end end
    for _, item in ipairs(espPlayersObjects) do if item.obj == obj then return nil end end
    local highlight = Instance.new("Highlight")
    highlight.Adornee = obj; highlight.FillColor = color; highlight.OutlineColor = Color3.new(1,1,1); highlight.FillTransparency = 0.5; highlight.Parent = obj
    local billboard = Instance.new("BillboardGui")
    billboard.Adornee = targetPart; billboard.Size = UDim2.new(0, 120, 0, 40); billboard.StudsOffset = Vector3.new(0, 2, 0); billboard.AlwaysOnTop = true; billboard.Parent = targetPart
    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, 0, 1, 0); textLabel.BackgroundTransparency = 1; textLabel.RichText = true; textLabel.Text = textStr; textLabel.TextStrokeTransparency = 0; textLabel.TextStrokeColor3 = Color3.new(0,0,0); textLabel.Font = Enum.Font.GothamBlack; textLabel.TextSize = 18; textLabel.Parent = billboard
    return {obj = obj, highlight = highlight, billboard = billboard, text = textLabel, part = targetPart}
end

local function clearESP(list)
    for _, item in ipairs(list) do 
        if item.highlight then pcall(function() item.highlight:Destroy() end) end
        if item.billboard then pcall(function() item.billboard:Destroy() end) end 
    end
    for i = #list, 1, -1 do table.remove(list, i) end
end

local function isRato(obj)
    if not obj:IsA("Model") then return false end
    local name = string.lower(obj.Name)
    return string.find(name, "rato") or string.find(name, "mickey")
end

local function addRatoESP(obj)
    if not espRatoEnabled then return end
    if not isRato(obj) then return end
    if P:GetPlayerFromCharacter(obj) then return end
    local part = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head") or obj.PrimaryPart
    if part then
        local item = createESP(obj, part, Color3.fromRGB(255,0,0), "<font color='rgb(255,0,0)'>RATO</font>\n<font color='rgb(255,255,255)'>0 STUDS</font>")
        if item then table.insert(espObjects, item) end
    end
end

local function addPlayerESP(player)
    if not espPlayerEnabled then return end
    if player == lp then return end
    local char = player.Character
    if not char then return end
    local part = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head")
    if part then
        local item = createESP(char, part, Color3.fromRGB(0, 170, 255), "<font color='rgb(0,170,255)'>"..player.Name.."</font>\n<font color='rgb(255,255,255)'>0 STUDS</font>")
        if item then table.insert(espPlayersObjects, item) end
    end
end

local function scanWorkspaceForRatos()
    for _, obj in ipairs(workspace:GetDescendants()) do addRatoESP(obj) end
end
local function scanPlayers()
    for _, player in ipairs(P:GetPlayers()) do addPlayerESP(player) end
end

workspace.DescendantAdded:Connect(function(obj)
    if not rodando then return end
    if espRatoEnabled then addRatoESP(obj) end
end)

workspace.DescendantRemoving:Connect(function(obj)
    for i = #espObjects, 1, -1 do
        if espObjects[i].obj == obj then
            if espObjects[i].highlight then pcall(function() espObjects[i].highlight:Destroy() end) end
            if espObjects[i].billboard then pcall(function() espObjects[i].billboard:Destroy() end) end
            table.remove(espObjects, i)
        end
    end
end)

P.PlayerAdded:Connect(function(player)
    if not rodando then return end
    if espPlayerEnabled then
        player.CharacterAdded:Connect(function() addPlayerESP(player) end)
    end
end)

P.PlayerRemoving:Connect(function(player)
    for i = #espPlayersObjects, 1, -1 do
        if espPlayersObjects[i].obj and espPlayersObjects[i].obj.Parent and espPlayersObjects[i].obj.Parent == player.Character then
            if espPlayersObjects[i].highlight then pcall(function() espPlayersObjects[i].highlight:Destroy() end) end
            if espPlayersObjects[i].billboard then pcall(function() espPlayersObjects[i].billboard:Destroy() end) end
            table.remove(espPlayersObjects, i)
        end
    end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    local char = lp.Character
    local myHRP = char and char:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    if espRatoEnabled then 
        for _, item in ipairs(espObjects) do 
            if item.part and item.part.Parent and item.text then 
                local dist = math.floor((myHRP.Position - item.part.Position).Magnitude)
                item.text.Text = string.format("<font color='rgb(255,0,0)'>RATO</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>", dist) 
            end 
        end 
    end
    if espPlayerEnabled then 
        for _, item in ipairs(espPlayersObjects) do 
            if item.part and item.part.Parent and item.text then 
                local dist = math.floor((myHRP.Position - item.part.Position).Magnitude)
                item.text.Text = string.format("<font color='rgb(0,170,255)'>%s</font>\n<font color='rgb(255,255,255)'>%d STUDS</font>", item.obj.Name, dist) 
            end 
        end 
    end
end)

Ctg(sc2, "esp_rato", "esp_rato_d", 10, function(v) espRatoEnabled = v; if v then scanWorkspaceForRatos() else clearESP(espObjects) end end, false)
Ctg(sc2, "esp_player", "esp_player_d", 60, function(v) espPlayerEnabled = v; if v then scanPlayers() else clearESP(espPlayersObjects) end end, false)

Ctg(sc2, "esp_rayx", "esp_rayx_d", 110, function(v)
    rayXEnabled = v
    if v then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") and obj.Transparency < 0.9 then
                local char = lp.Character
                if char and obj:IsDescendantOf(char) then continue end
                partesOriginais[obj] = obj.Transparency
                obj.Transparency = math.max(obj.Transparency, 0.7)
            end
        end
    else
        for obj, transp in pairs(partesOriginais) do
            if obj and obj.Parent then
                obj.Transparency = transp
            end
        end
        partesOriginais = {}
    end
end, false)

task.spawn(function()
    task.wait(2)
    if rodando then
        if espRatoEnabled then scanWorkspaceForRatos() end
        if espPlayerEnabled then scanPlayers() end
    end
end)
-- K R L L X - V18.0 (PARTE 4/5)
-- ABA TELEPORTE
local p3 = pages[4]
local savedPos = nil
local tpButtonsFrame = nil
local tpStatus = nil

local tpDesc = C("TextLabel",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("tp_desc"),TextColor3=Color3.fromRGB(180,180,180),Font=Enum.Font.GothamMedium,TextSize=10,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},p3)
table.insert(uiTexts, {obj = tpDesc, key = "tp_desc", type = "Text"})

tpStatus = C("TextLabel",{Size=UDim2.new(1,-20,0,20),Position=UDim2.fromOffset(10,45),BackgroundTransparency=1,Text=getT("tp_erro"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},p3)

local function criarBotoesTP()
    if tpButtonsFrame then return end
    local hiddenUI = nil
    pcall(function() hiddenUI = gethui() end)
    local tpGui = Instance.new("ScreenGui")
    tpGui.Name = "CoreGui_" .. math.random(100000, 999999)
    tpGui.ResetOnSpawn = false
    tpGui.IgnoreGuiInset = true
    tpGui.DisplayOrder = 9998
    if hiddenUI and typeof(hiddenUI) == "Instance" then
        tpGui.Parent = hiddenUI
    else
        tpGui.Parent = pg
    end
    tpButtonsFrame = C("Frame",{Size=UDim2.fromOffset(180,85),Position=UDim2.fromOffset(10,70),BackgroundColor3=Color3.fromRGB(180,180,180),BackgroundTransparency=0.15,ZIndex=9998},tpGui)
    local btnSalvar = C("TextButton",{Size=UDim2.new(1,-4,0,40),Position=UDim2.fromOffset(2,2),BackgroundColor3=Color3.fromRGB(200,200,200),Text=getT("btn_salvar"),TextColor3=Color3.fromRGB(30,30,30),Font=Enum.Font.GothamBold,TextSize=13,ZIndex=9999},tpButtonsFrame)
    local btnTP = C("TextButton",{Size=UDim2.new(1,-4,0,40),Position=UDim2.fromOffset(2,43),BackgroundColor3=Color3.fromRGB(200,200,200),Text=getT("btn_tp"),TextColor3=Color3.fromRGB(30,30,30),Font=Enum.Font.GothamBold,TextSize=13,ZIndex=9999},tpButtonsFrame)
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

Ctg(p3, "ativar_tp", "", 80, function(v)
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

-- ABA CONFIG
local p4 = pages[5]
local configTitle = C("TextLabel",{Size=UDim2.new(1,-10,0,25),Position=UDim2.fromOffset(5,10),BackgroundTransparency=1,Text=getT("config_titulo"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},p4); table.insert(uiTexts, {obj = configTitle, key = "config_titulo", type = "Text"})
C("Frame",{Size=UDim2.new(1,-10,0,2),Position=UDim2.fromOffset(5,40),BackgroundColor3=TC,BackgroundTransparency=0.5,ZIndex=12},p4)

local langBox = C("Frame",{Size=UDim2.new(1,-10,0,90),Position=UDim2.fromOffset(5,55),BackgroundColor3=Color3.fromRGB(40,40,40),BackgroundTransparency=0.3,ZIndex=12},p4)
C("UICorner",{CornerRadius=UDim.new(0,10)},langBox)
C("UIStroke",{Color=TC,Thickness=1,Transparency=0.6},langBox)

local langTitle = C("TextLabel",{Size=UDim2.new(1,-10,0,20),Position=UDim2.fromOffset(5,8),BackgroundTransparency=1,Text=getT("config_idioma"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},langBox); table.insert(uiTexts, {obj = langTitle, key = "config_idioma", type = "Text"})
local langDesc = C("TextLabel",{Size=UDim2.new(1,-10,0,15),Position=UDim2.fromOffset(5,30),BackgroundTransparency=1,Text=getT("config_idioma_desc"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},langBox); table.insert(uiTexts, {obj = langDesc, key = "config_idioma_desc", type = "Text"})

local langBtnPT = C("TextButton",{Size=UDim2.new(0.5,-5,0,30),Position=UDim2.fromOffset(5,52),BackgroundColor3=(Lang=="pt" and TC or Color3.fromRGB(60,60,60)),Text="PT",TextColor3=(Lang=="pt" and DB or W),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=13},langBox); C("UICorner",{CornerRadius=UDim.new(0,6)},langBtnPT)
local langBtnEN = C("TextButton",{Size=UDim2.new(0.5,-5,0,30),Position=UDim2.fromOffset(5+((325-10)/2)+5,52),BackgroundColor3=(Lang=="en" and TC or Color3.fromRGB(60,60,60)),Text="EN",TextColor3=(Lang=="en" and DB or W),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=13},langBox); C("UICorner",{CornerRadius=UDim.new(0,6)},langBtnEN)

local infoBox = C("Frame",{Size=UDim2.new(1,-10,0,70),Position=UDim2.fromOffset(5,160),BackgroundColor3=Color3.fromRGB(40,40,40),BackgroundTransparency=0.3,ZIndex=12},p4)
C("UICorner",{CornerRadius=UDim.new(0,10)},infoBox)
C("UIStroke",{Color=TC,Thickness=1,Transparency=0.6},infoBox)
local infoTitle = C("TextLabel",{Size=UDim2.new(1,-10,0,18),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,Text=getT("config_info"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},infoBox); table.insert(uiTexts, {obj = infoTitle, key = "config_info", type = "Text"})
local executorLabel = C("TextLabel",{Size=UDim2.new(1,-10,0,15),Position=UDim2.fromOffset(5,25),BackgroundTransparency=1,Text=getT("config_executor")..": "..exName,TextColor3=W,Font=Enum.Font.GothamMedium,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},infoBox); table.insert(uiTexts, {obj = executorLabel, key = "config_executor", type = "Text", prefix = true})
local jogadorLabel = C("TextLabel",{Size=UDim2.new(1,-10,0,15),Position=UDim2.fromOffset(5,42),BackgroundTransparency=1,Text=getT("config_jogador")..": "..lp.Name,TextColor3=W,Font=Enum.Font.GothamMedium,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},infoBox); table.insert(uiTexts, {obj = jogadorLabel, key = "config_jogador", type = "Text", prefix = true})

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
                    item.obj.Text = getT(item.key) .. ": " .. (item.key == "config_executor" and exName or lp.Name)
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
    for i, key in ipairs(tabNames) do tabs[i].Text = "       "..getT(key) end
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
-- K R L L X - V18.0 (PARTE 5/5)
-- LOGICA GERAL (COM ANIMACOES SUAVES NO MENU BAR)
local function TUI()
    op = not op
    if op then
        -- ABRIR: Menu bar fade out + slide para cima
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {
            BackgroundTransparency = 1,
            Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
        }):Play()
        task.delay(0.35, function()
            if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end
        end)
        mf.Visible = true
        mf.Position = UDim2.new(0.5, -250, 1.2, 0)
        mf.BackgroundTransparency = 0.35
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -250, 0.5, -150)}):Play()
    else
        -- FECHAR: Painel desce + menu bar reaparece com fade
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            mb.Visible = true
            mb.BackgroundTransparency = 1
            mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
                Position = savedMbPos,
                BackgroundTransparency = 0.4
            }):Play()
        end)
    end
end
Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR PAINEL
local dr,ds2,dp=false,nil,nil
Conectar(tb.InputBegan, function(i) 
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then 
        local pos=i.Position
        if pos.X>mBtn.AbsolutePosition.X then return end
        dr=true; ds2=i.Position; dp=Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
    end 
end)
Conectar(U.InputChanged, function(i) 
    if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then 
        local cam=workspace.CurrentCamera
        if not cam then return end
        local vps=cam.ViewportSize
        local newX = dp.X + (i.Position.X - ds2.X)
        local newY = dp.Y + (i.Position.Y - ds2.Y)
        local sizeX, sizeY = mf.AbsoluteSize.X, mf.AbsoluteSize.Y
        newX = math.clamp(newX, 0, math.max(0, vps.X - sizeX))
        newY = math.clamp(newY, 0, math.max(0, vps.Y - sizeY))
        mf.Position = UDim2.fromOffset(newX, newY)
    end 
end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- CONFIRMACAO DE FECHAMENTO
local cG2=C("Frame",{Size=UDim2.fromOffset(300,180),Position=UDim2.new(.5,-150,.5,-90),BackgroundColor3=DB,BackgroundTransparency=0.1,Visible=false,ZIndex=10000},sg); C("UICorner",{CornerRadius=UDim.new(0,16)},cG2); C("UIStroke",{Color=TC,Thickness=1.5},cG2)
local fecharTitle = C("TextLabel",{Size=UDim2.new(1,-20,0,60),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("fechar_titulo"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=15,TextWrapped=true,ZIndex=10001,TextXAlignment=Enum.TextXAlignment.Center},cG2); table.insert(uiTexts, {obj = fecharTitle, key = "fechar_titulo", type = "Text"})
local yB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(0,20,1,-50),BackgroundTransparency=1,Text=getT("sim"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2); table.insert(uiTexts, {obj = yB, key = "sim", type = "Text"})
local nB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(1,-130,1,-50),BackgroundTransparency=1,Text=getT("nao"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2); table.insert(uiTexts, {obj = nB, key = "nao", type = "Text"})
Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position = UDim2.new(0.5, -150, 1.2, 0); T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)}); cT:Play(); cT.Completed:Connect(function() cG2.Visible=false end) end)
Conectar(yB.MouseButton1Click, function() LimparConexoes(); sg:Destroy() end)

-- SPLASH ANIMADO
task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)
        task.spawn(function() 
            while rodando and ig.Parent and splashActive do 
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
        tw1:Play(); tw1.Completed:Wait(); task.wait(0.8)
        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)
        pcall(function()
            local pokeImg = C("ImageLabel", {Size = UDim2.fromOffset(280, 280), Position = UDim2.new(0.82, -140, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.82, -140, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.82, -140, 1.5, 0)}):Play()
            task.wait(1); pokeImg:Destroy()
        end)
        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)
        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(1.2); ig:Destroy()
    end)
    if not mf.Visible then TUI() end
end)
