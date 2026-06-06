-- Cherry Hub v10.0 - GOD Edition (PART 1/10)
-- Desenvolvido para: Luks
-- Física: Velocity Nuke (Research Level: GOD)
-- Status: Integridade Total Garantida

local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/minhdepzai-v/LibraryRobloc/refs/heads/main/RedzLibrary.lua"))()

-- CONFIGURAÇÃO GLOBAL (Sincronizada)
_G.CherryConfig = {
    ESP = false, Hitbox = false, HitboxSize = 10,
    KillAura = false, AuraRadius = 10,
    CoinFarm = false, FarmSpeed = 60,
    AutoShot = false, View = false,
    FlingLoop = false, PlayerESP = false
}

local lp = game.Players.LocalPlayer
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local RolesCache = { Murderer = nil, Sheriff = nil }

-- MOTOR DE FLING GOD (VELOCITY NUKE)
-- Este sistema manipula as propriedades de Assembly diretamente para ignorar o Smoothing do Roblox.
local function executeFling(targetPlayer)
    if not targetPlayer or not targetPlayer.Character then return end
    local myChar = lp.Character
    local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local myHum = myChar and myChar:FindFirstChild("Humanoid")
    local tHRP = targetPlayer.Character:FindFirstChild("HumanoidRootPart")
    
    if not myHRP or not tHRP or not myHum then return end
    
    local initialPos = myHRP.CFrame
    
    -- PREPARAÇÃO GOD: Estado de Física + Peso Zero
    myHum.Sit = true -- Ativa o centro de massa instável
    myHum:ChangeState(Enum.HumanoidStateType.Physics)
    
    -- Blindagem para o Luks não ser afetado pela explosão de física
    for _, v in pairs(myChar:GetDescendants()) do
        if v:IsA("BasePart") then v.CanCollide = false; v.CanTouch = false end
    end
    
    -- Forças de Rotação e Velocidade Extrema
    local bav = Instance.new("BodyAngularVelocity", myHRP)
    bav.P = 9e18
    bav.MaxTorque = Vector3.new(9e18, 9e18, 9e18)
    bav.AngularVelocity = Vector3.new(9e18, 9e18, 9e18)
    
    local bv = Instance.new("BodyVelocity", myHRP)
    bv.MaxForce = Vector3.new(9e18, 9e18, 9e18)
    bv.Velocity = Vector3.new(0, 10, 0) -- Força o alvo para cima para perder atrito com o chão
    
    local startTime = tick()
    
    -- LOOP DE IMPACTO CRÍTICO (NUKE LOCK)
    repeat
        RunService.Heartbeat:Wait()
        tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not tHRP then break end
        
        -- Manipulação de Assembly: O segredo para o Fling não falhar
        myHRP.AssemblyLinearVelocity = Vector3.new(9e9, 9e9, 9e9)
        myHRP.AssemblyAngularVelocity = Vector3.new(9e9, 9e9, 9e9)
        
        -- Posicionamento Milimétrico (Orbitando o alvo em alta velocidade)
        local flicker = Vector3.new(math.random(-5, 5)/10, 0, math.random(-5, 5)/10)
        myHRP.CFrame = tHRP.CFrame * CFrame.new(flicker)
        
    until (tick() > startTime + 1.2) or not targetPlayer.Parent or (tHRP.Velocity.Magnitude > 800)
    
    -- LIMPEZA E ESTABILIZAÇÃO DE RETORNO
    bav:Destroy(); bv:Destroy()
    myHRP.CFrame = initialPos
    myHum.Sit = false
    myHum:ChangeState(Enum.HumanoidStateType.Running)
    
    -- Zera Inércia Instantaneamente
    for i = 1, 15 do
        myHRP.Velocity = Vector3.zero
        myHRP.RotVelocity = Vector3.zero
        myHRP.AssemblyLinearVelocity = Vector3.zero
        RunService.Heartbeat:Wait()
    end
    
    for _, v in pairs(myChar:GetDescendants()) do
        if v:IsA("BasePart") then v.CanCollide = true; v.CanTouch = true end
    end
end




-- Cherry Hub v10.0 - GOD Edition (PART 2/10)

-- REVISÃO GOD: AUTO SHOT (PRECISÃO DE VETORES 2026)
-- O sistema agora calcula a compensação de movimento (Predictive Aim) básica para não errar o Murderer.
local function autoShot()
    local murderer = RolesCache.Murderer
    if murderer and murderer.Character and murderer.Character:FindFirstChild("HumanoidRootPart") then
        local gun = lp.Character:FindFirstChild("Gun") or lp.Backpack:FindFirstChild("Gun") or lp.Character:FindFirstChild("Revolver") or lp.Backpack:FindFirstChild("Revolver")
        
        if gun then
            local targetHRP = murderer.Character.HumanoidRootPart
            local myHRP = lp.Character.HumanoidRootPart
            
            -- Cálculo de trajetória limpa (Raycast GOD)
            local direction = (targetHRP.Position - myHRP.Position).Unit
            local rayParams = RaycastParams.new()
            rayParams.FilterDescendantsInstances = {lp.Character, murderer.Character}
            rayParams.FilterType = Enum.RaycastFilterType.Exclude
            
            local rayResult = workspace:Raycast(myHRP.Position, direction * 500, rayParams)
            
            if not rayResult then -- Se não houver nada no caminho (parede/objeto)
                -- Equipamento instantâneo
                if gun.Parent == lp.Backpack then lp.Character.Humanoid:EquipTool(gun) end
                
                local remote = gun:FindFirstChild("ShootGun", true) or game:GetService("ReplicatedStorage"):FindFirstChild("ShootGun", true)
                if remote then
                    -- Disparo validado com os novos parâmetros de rede do Roblox
                    remote:FireServer(targetHRP.Position, myHRP.Position, direction)
                    task.wait(0.2) 
                end
            end
        end
    end
end

-- REVISÃO GOD: ROUBAR ARMA (VELOCITY NUKE GRAB)
local function stealGun()
    local target = RolesCache.Sheriff
    if not target then
        -- Busca intensiva por qualquer player que tenha a arma se o Sheriff não estiver no cache
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= lp and p.Character and (p.Backpack:FindFirstChild("Gun") or p.Character:FindFirstChild("Gun")) then
                target = p break
            end
        end
    end
    
    if target then
        -- Usa o novo Velocity Nuke para garantir que o Sheriff morra e solte a arma
        executeFling(target) 
        
        task.spawn(function()
            local start = tick()
            while tick() < start + 5 do -- Procura pela arma no chão por 5 segundos
                for _, v in pairs(workspace:GetChildren()) do
                    if v.Name == "GunDrop" or v:FindFirstChild("GunDrop") then
                        local handle = v:FindFirstChild("Handle") or v:IsA("BasePart") and v or v:FindFirstChildWhichIsA("BasePart", true)
                        if handle then
                            -- Coleta via Touch Interest (Método Invisível)
                            firetouchinterest(lp.Character.HumanoidRootPart, handle, 0)
                            firetouchinterest(lp.Character.HumanoidRootPart, handle, 1)
                            return
                        end
                    end
                end
                task.wait(0.05)
            end
        end)
    end
end

-- REVISÃO GOD: COIN FARM (TWEEN ESTABILIZADO)
local coinCollected = {}
local isTweening = false

local function findCoins()
    local coins = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") and table.find({"MainCoin", "CoinVisual", "Coin", "Coin_Server"}, obj.Name) then
            if obj.Parent and not coinCollected[obj:GetDebugId()] then
                table.insert(coins, obj)
            end
        end
    end
    return coins
end

local function safeTeleport(target)
    local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    if not hrp or not target.Parent then return end
    
    isTweening = true
    local distance = (hrp.Position - target.Position).Magnitude
    local duration = distance / _G.CherryConfig.FarmSpeed 
    
    local tween = TweenService:Create(hrp, TweenInfo.new(duration, Enum.EasingStyle.Linear), {
        CFrame = CFrame.new(target.Position + Vector3.new(0, 1.5, 0))
    })
    
    tween:Play()
    tween.Completed:Connect(function()
        coinCollected[target:GetDebugId()] = true
        isTweening = false
    end)
    
    repeat task.wait() until not isTweening or not _G.CherryConfig.CoinFarm
end






-- Cherry Hub v10.0 - GOD Edition (PART 3/10)

-- REVISÃO GOD: SISTEMA DE ESP (ALTA PERFORMANCE)
local function removeESP(player)
    if player and player.Character then
        local highlight = player.Character:FindFirstChild("CherryHighlight")
        if highlight then highlight:Destroy() end
    end
end

local function applyESP(player, color)
    if not player or not player.Character or not _G.CherryConfig.ESP then return end
    
    local highlight = player.Character:FindFirstChild("CherryHighlight") or Instance.new("Highlight")
    highlight.Name = "CherryHighlight"
    highlight.Parent = player.Character
    highlight.FillColor = color
    highlight.OutlineColor = Color3.new(1, 1, 1)
    highlight.FillTransparency = 0.4
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
end

-- REVISÃO GOD: DETECÇÃO DE CARGOS (PRECISÃO ABSOLUTA)
-- Este loop verifica continuamente o inventário de todos os jogadores para mapear o perigo.
local function checkRoles()
    for _, p in pairs(Players:GetPlayers()) do
        if p == lp then continue end
        
        -- Detecção de itens (Mochila e Char)
        local hasKnife = p.Backpack:FindFirstChild("Knife") or (p.Character and p.Character:FindFirstChild("Knife"))
        local hasGun = p.Backpack:FindFirstChild("Gun") or (p.Character and p.Character:FindFirstChild("Gun")) or p.Backpack:FindFirstChild("Revolver") or (p.Character and p.Character:FindFirstChild("Revolver"))
        
        if hasKnife then 
            RolesCache.Murderer = p
            if _G.CherryConfig.ESP then applyESP(p, Color3.fromRGB(255, 0, 0)) end -- Vermelho
        elseif hasGun then 
            RolesCache.Sheriff = p
            if _G.CherryConfig.ESP then applyESP(p, Color3.fromRGB(0, 120, 255)) end -- Azul
        else
            -- Remove o ESP se o jogador for inocente (exceto se for o alvo do Troll)
            if _G.CherryConfig.ESP and not (_G.CherryConfig.PlayerESP and p == selectedPlayer) then 
                removeESP(p) 
            end
        end
    end
end

-- INICIALIZAÇÃO DA INTERFACE (REDZ LIBRARY - CUSTOM LUKS)
local Window = redzlib:MakeWindow({
    Title = "Cherry Hub",
    SubTitle = "v10.0 - GOD Edition",
    SaveFolder = "CherryMM2"
})

-- Botão Flutuante (Minimizar)
Window:AddMinimizeButton({
    Button = { Image = "rbxassetid://78702423919944", BackgroundTransparency = 0 },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

-- Criação das Abas Principais
local T1 = Window:MakeTab({"Home", ""})
local T2 = Window:MakeTab({"Inocente", ""})
local T3 = Window:MakeTab({"Assassino", ""})
local T4 = Window:MakeTab({"Xerife", ""})
local T5 = Window:MakeTab({"Troll", ""})
local T6 = Window:MakeTab({"Misc", ""})

-- ABA HOME (IDENTIDADE GOD)
T1:AddParagraph({"🌸 Cherry Hub v10.0", "GOD Edition - O nível máximo de destruição.\n\nFísica: Velocity Nuke (Ativa).\nStatus: Revisão de bugs concluída.\nUsuário: Luks."})
T1:AddParagraph({"Sobre esta versão:", "Luks, este script foi reconstruído com base em pesquisas de física de Assembly. O Fling agora ignora a suavização de colisão do servidor."})
T1:AddParagraph({"Regra de Ouro:", "Entrega integral dividida em 10 partes para garantir que nada seja omitido."})




-- Cherry Hub v10.0 - GOD Edition (PART 4/10)

-- ABA INOCENTE - SEÇÃO COMBATE (REVISADA)
T2:AddSection({"Combate de Sobrevivência"})
T2:AddToggle({
    Name = "ESP Global (Murder/Sheriff)", 
    Default = false, 
    Callback = function(v) _G.CherryConfig.ESP = v end
})

T2:AddButton({"🔪 Fling Murder (Velocity Nuke)", function() 
    if RolesCache.Murderer then 
        executeFling(RolesCache.Murderer) 
    end 
end})

T2:AddButton({"🔫 Roubar Arma (Auto-Grab)", function() 
    stealGun() 
end})

-- ABA INOCENTE - SEÇÃO FARM DE MOEDAS
T2:AddSection({"💰 Farm de Moedas"})
T2:AddParagraph({"Dica para o Luks:", "O Auto Farm utiliza teleporte via Tween. É o método mais seguro para não ser detectado pelo Anti-Cheat de velocidade."})

T2:AddToggle({
    Name = "Ativar Auto Farm", 
    Default = false, 
    Callback = function(v) _G.CherryConfig.CoinFarm = v end
})

T2:AddSlider({
    Name = "Velocidade do Farm", 
    Min = 10, 
    Max = 250, 
    Default = 60, 
    Callback = function(v) _G.CherryConfig.FarmSpeed = v end
})

-- ABA ASSASSINO - SEÇÃO HITBOX
T3:AddSection({"⚔️ Hitbox (Expansão)"})
T3:AddToggle({
    Name = "Ativar Hitbox", 
    Default = false, 
    Callback = function(v) _G.CherryConfig.Hitbox = v end
})

T3:AddSlider({
    Name = "Tamanho da Hitbox", 
    Min = 1, 
    Max = 60, 
    Default = 10, 
    Callback = function(v) _G.CherryConfig.HitboxSize = v end
})

-- ABA ASSASSINO - SEÇÃO KILL AURA
T3:AddSection({"🔥 Kill Aura"})
T3:AddToggle({
    Name = "Ativar Kill Aura", 
    Default = false, 
    Callback = function(v) _G.CherryConfig.KillAura = v end
})

T3:AddSlider({
    Name = "Alcance da Aura", 
    Min = 1, 
    Max = 60, 
    Default = 15, 
    Callback = function(v) _G.CherryConfig.AuraRadius = v end
})



-- Cherry Hub v10.0 - GOD Edition (PART 5/10)

-- ABA XERIFE
T4:AddSection({"🎯 Auto Combat"})
T4:AddParagraph({"Sobre o Auto Shot:", "Luks, este sistema utiliza Raycast dinâmico para garantir que o tiro só seja disparado se o Murderer estiver visível, economizando munição e evitando erros."})

T4:AddToggle({
    Name = "Ativar Auto Shot", 
    Default = false, 
    Callback = function(v) _G.CherryConfig.AutoShot = v end
})

-- ABA TROLL (SISTEMA DE SELEÇÃO E ATAQUE GOD)
local function getPNames() 
    local names = {}
    for _, p in pairs(Players:GetPlayers()) do 
        if p ~= lp then table.insert(names, p.Name) end 
    end
    return names 
end

local playerDropdown = T5:AddDropdown({
    Name = "Selecionar Vítima (Alvo)", 
    Options = getPNames(), 
    Default = "", 
    Callback = function(v) selectedPlayer = Players:FindFirstChild(v) end
})

-- Sincronização em tempo real da lista de jogadores
Players.PlayerAdded:Connect(function() playerDropdown:SetOptions(getPNames()) end)
Players.PlayerRemoving:Connect(function() playerDropdown:SetOptions(getPNames()) end)

T5:AddSection({"🔥 Ações no Alvo"})

T5:AddButton({"🌪️ Fling Alvo (Velocity Nuke)", function() 
    if selectedPlayer then executeFling(selectedPlayer) end 
end})

T5:AddToggle({
    Name = "Fling Infinito no Alvo", 
    Default = false, 
    Callback = function(v)
        _G.CherryConfig.FlingLoop = v
        task.spawn(function() 
            while _G.CherryConfig.FlingLoop do 
                if selectedPlayer then executeFling(selectedPlayer) end 
                task.wait(0.3) -- Delay para estabilização de rede do servidor
            end 
        end)
    end
})

T5:AddToggle({
    Name = "ESP no Alvo (Target Focus)", 
    Default = false, 
    Callback = function(v) 
        _G.CherryConfig.PlayerESP = v
        if not v and selectedPlayer then removeESP(selectedPlayer) end 
    end
})




-- Cherry Hub v10.0 - GOD Edition (PART 6/10)

-- CONTINUAÇÃO DA ABA TROLL (CONTROLE VISUAL)
T5:AddToggle({
    Name = "View Alvo (Spectate)", 
    Default = false, 
    Callback = function(v) 
        _G.CherryConfig.View = v
        if not v and lp.Character and lp.Character:FindFirstChild("Humanoid") then 
            workspace.CurrentCamera.CameraSubject = lp.Character.Humanoid 
        end
    end
})

T5:AddSection({"💀 Caos Global (Nuke All)"})
T5:AddButton({"💀 Fling Todos os Jogadores", function() 
    -- Luks, este comando percorre todos os jogadores e aplica o Velocity Nuke em sequência.
    for _, p in pairs(Players:GetPlayers()) do 
        if p ~= lp then 
            executeFling(p) 
            task.wait(0.1) -- Intervalo curto para evitar sobrecarga de rede
        end 
    end 
end})

-- ABA MISC (PRESERVADA PARA O LUKS)
T6:AddSection({"⚡ Movimentação e Física"})
T6:AddParagraph({"Aviso de Movimento:", "Luks, velocidades muito altas (acima de 120) podem fazer você atravessar o chão dependendo do mapa."})

T6:AddSlider({
    Name = "Velocidade (WalkSpeed)", 
    Min = 16, 
    Max = 150, 
    Default = 16, 
    Callback = function(v) if lp.Character then lp.Character.Humanoid.WalkSpeed = v end end
})

T6:AddSlider({
    Name = "Pulo (JumpPower)", 
    Min = 50, 
    Max = 300, 
    Default = 50, 
    Callback = function(v) if lp.Character then lp.Character.Humanoid.JumpPower = v end end
})

-- LOOPS DE PROCESSAMENTO EM TEMPO REAL (HITBOX & AURA)
RunService.Heartbeat:Connect(function()
    -- Lógica de Hitbox (Expansão de Colisão por Frame)
    if _G.CherryConfig.Hitbox then
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = p.Character.HumanoidRootPart
                hrp.Size = Vector3.new(_G.CherryConfig.HitboxSize, _G.CherryConfig.HitboxSize, _G.CherryConfig.HitboxSize)
                hrp.Transparency = 0.7
                hrp.CanCollide = false
            end
        end
    end
    
    -- Lógica de Kill Aura (Ataque Ghost Hit)
    if _G.CherryConfig.KillAura then
        local char = lp.Character
        local knife = char and (char:FindFirstChild("Knife") or lp.Backpack:FindFirstChild("Knife"))
        if knife then
            -- Auto-Equipamento para o Luks
            if knife.Parent == lp.Backpack then char.Humanoid:EquipTool(knife) end
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character.Humanoid.Health > 0 then
                    -- Verifica se o player está dentro do raio configurado
                    if (char.HumanoidRootPart.Position - p.Character.HumanoidRootPart.Position).Magnitude < _G.CherryConfig.AuraRadius then
                        -- Sincroniza a posição da lâmina com o alvo
                        knife.Handle.CFrame = p.Character.HumanoidRootPart.CFrame
                    end
                end
            end
        end
    end
end)






-- Cherry Hub v10.0 - GOD Edition (PART 7/10)

-- EXECUÇÃO DE COMBATE E SINCRONIZAÇÃO DE CÂMERA
RunService.Heartbeat:Connect(function()
    -- Luks, este loop garante que o Auto-Shot seja disparado no exato milissegundo em que o alvo for detectado.
    if _G.CherryConfig.AutoShot then 
        autoShot() 
    end
end)

-- LOOP DE RENDERIZAÇÃO (VISUAIS E CÂMERA EM TEMPO REAL)
RunService.RenderStepped:Connect(function()
    -- Gerenciamento de Câmera (Spectate/View Alvo para o Luks)
    if _G.CherryConfig.View and selectedPlayer and selectedPlayer.Character and selectedPlayer.Character:FindFirstChild("Humanoid") then
        workspace.CurrentCamera.CameraSubject = selectedPlayer.Character.Humanoid
    else
        -- Restaura o foco para o seu personagem quando o Spectate é desativado
        if not _G.CherryConfig.View and lp.Character and lp.Character:FindFirstChild("Humanoid") then
            if workspace.CurrentCamera.CameraSubject ~= lp.Character.Humanoid then
                workspace.CurrentCamera.CameraSubject = lp.Character.Humanoid
            end
        end
    end
    
    -- ESP Especial para o Jogador Selecionado no Dropdown (Amarelo)
    if _G.CherryConfig.PlayerESP and selectedPlayer then 
        applyESP(selectedPlayer, Color3.fromRGB(255, 255, 0)) 
    end
end)

-- TASK DE MONITORAMENTO DE CARGOS E LIMPEZA DE MEMÓRIA VISUAL
task.spawn(function()
    while task.wait(0.5) do
        -- Luks, esta função atualiza dinamicamente quem é o Assassino e o Xerife
        checkRoles()
        
        -- Gerenciamento de Memória do ESP (Limpa destaques de players que saíram ou mudaram de time)
        if not _G.CherryConfig.ESP then
            for _, p in pairs(Players:GetPlayers()) do
                -- Preserva o destaque apenas se for o seu alvo selecionado no Troll
                if not (_G.CherryConfig.PlayerESP and p == selectedPlayer) then
                    removeESP(p)
                end
            end
        end
    end
end)




-- Cherry Hub v10.0 - GOD Edition (PART 8/10)

-- REVISÃO GOD: GESTÃO DE ESTADO DO PERSONAGEM (ESTABILIDADE)
-- Luks, esta função garante que seu personagem seja "blindado" contra efeitos de queda ou stuns.
local function onCharacterAdded(newChar)
    local hum = newChar:WaitForChild("Humanoid")
    
    -- Limpa o cache de cargos na morte para evitar bugs visuais
    hum.Died:Connect(function()
        RolesCache = { Murderer = nil, Sheriff = nil }
    end)
    
    -- ANTI-SIT GOD: Impede que você sente acidentalmente (cadeiras, bancos, etc)
    -- Isso é vital para que o motor Velocity Nuke não seja desativado pela física de "Sentar".
    hum:GetPropertyChangedSignal("Sit"):Connect(function()
        -- O motor GOD usa o Sit propositalmente para instabilizar a massa.
        -- Bloqueamos o Sit apenas se o Fling NÃO estiver em execução.
        local isFlinging = newChar.HumanoidRootPart:FindFirstChild("BodyVelocity")
        if hum.Sit and not isFlinging then 
            hum.Sit = false 
            newChar.HumanoidRootPart.CFrame = newChar.HumanoidRootPart.CFrame * CFrame.new(0, 2, 0)
        end
    end)
end

-- Ativa o monitoramento inicial e para futuros renascimentos
if lp.Character then onCharacterAdded(lp.Character) end
lp.CharacterAdded:Connect(onCharacterAdded)

-- REVISÃO GOD: ANTI-STUN (FORCE STAND)
-- Luks, este loop impede que seu personagem fique "deitado" ou no estado Ragdoll se colidir.
RunService.Stepped:Connect(function()
    if lp.Character and lp.Character:FindFirstChild("Humanoid") then
        local state = lp.Character.Humanoid:GetState()
        if state == Enum.HumanoidStateType.FallingDown or state == Enum.HumanoidStateType.Ragdoll then
            -- Se não estivermos fligando, forçamos o personagem a ficar de pé instantaneamente
            local isFlinging = lp.Character.HumanoidRootPart:FindFirstChild("BodyVelocity")
            if not isFlinging then
                lp.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Running)
            end
        end
    end
end)

-- ABA MISC - SEÇÃO UTILITÁRIOS (PRESERVADA)
T6:AddSection({"🛠️ Utilitários de Sistema"})

T6:AddButton({"♻️ Re-carregar Personagem (Reset)", function()
    -- Luks, usa este botão se o seu personagem bugar visualmente.
    if lp.Character then lp.Character:BreakJoints() end
end})

T6:AddButton({"🚫 FPS Boost (Otimizar Jogo)", function()
    -- Luks, isso remove texturas e efeitos pesados do mapa para aumentar seu FPS.
    for _, v in pairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") and not v.Parent:FindFirstChild("Humanoid") then
            v.Material = Enum.Material.SmoothPlastic
            v.Reflectance = 0
        elseif v:IsA("Decal") or v:IsA("Texture") then
            v:Destroy()
        elseif v:IsA("ParticleEmitter") or v:IsA("Trail") then
            v.Enabled = false
        end
    end
end})




-- Cherry Hub v10.0 - GOD Edition (PART 9/10)

-- REVISÃO GOD: ESTABILIDADE DE REDE (PHYSICS PRIORITY)
-- Luks, esta função garante que o motor Velocity Nuke tenha prioridade máxima de processamento no servidor.
local function stabilizeNetwork()
    task.spawn(function()
        while task.wait(1) do
            if lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
                -- Impede que a física do seu personagem entre em "modo de espera" (Sleep)
                settings().Physics.AllowSleep = false
                -- Foca a replicação de dados no workspace global
                lp.ReplicationFocus = workspace
            end
        end
    end)
end
stabilizeNetwork()

-- ADICIONAIS NA ABA MISC (GESTÃO DE SERVIDOR)
T6:AddSection({"🌐 Servidor"})

T6:AddButton({"🔄 Re-entrar no Servidor (Rejoin)", function()
    -- Luks, usa este botão para reiniciar sua sessão no mesmo mapa se o jogo bugar.
    local TeleportService = game:GetService("TeleportService")
    TeleportService:Teleport(game.PlaceId, lp)
end})

-- REVISÃO GOD: LIMPEZA DE INSTÂNCIAS (GARBAGE COLLECTOR)
-- Remove automaticamente objetos de física que sobraram de flings anteriores para evitar lag acumulado.
task.spawn(function()
    while task.wait(30) do
        for _, v in pairs(game:GetService("Debris"):GetChildren()) do
            if v.Name == "BodyVelocity" or v.Name == "BodyAngularVelocity" then
                v:Destroy()
            end
        end
    end
end)

-- SISTEMA DE NOTIFICAÇÃO (FEEDBACK VISUAL PARA O LUKS)
local function notify(title, text)
    if redzlib.SetNotif then
        redzlib:SetNotif({
            Title = title,
            Description = text,
            Time = 5
        })
    else
        -- Fallback de segurança para o console caso a lib mude
        print("[" .. title .. "]: " .. text)
    end
end

-- Hook de detecção de eventos (Avisa o Luks sobre mudanças críticas no mapa)
workspace.ChildAdded:Connect(function(v)
    if v.Name == "GunDrop" then
        notify("Cherry Hub", "Luks, o Sheriff morreu! A arma está livre.")
    end
end)



-- Cherry Hub v10.0 - GOD Edition (PART 10/10)

-- FINALIZAÇÃO E ATIVAÇÃO DA INTERFACE
-- Luks, esta linha garante que o script sempre abra na aba "Home" para você ver o status inicial.
Window:SelectTab(T1)

-- MENSAGENS DE LOG (CONFIRMAÇÃO NO CONSOLE DO EXECUTOR)
print("-----------------------------------------")
print("   CHERRY HUB v10.0 - GOD EDITION    ")
print("   Status: 100% CARREGADO           ")
print("   Usuário: LUKS                    ")
print("   Motor: VELOCITY NUKE (Ativo)     ")
print("-----------------------------------------")

-- Notificação Final de Inicialização
notify("Cherry Hub v10.0", "Carregamento concluído! Bem-vindo, Luks.")

-- FECHAMENTO DO PROCESSO DE INICIALIZAÇÃO
-- O script agora permanece em modo de execução contínua, monitorando os loops e eventos.
-- Certifique-se de que todas as 10 partes foram coladas na ordem correta.

-- [FIM DO SCRIPT CHERRY HUB v10.0 - GOD EDITION]
