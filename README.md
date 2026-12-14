--[[
    Neymar Hub | TPS Street Soccer - FINAL
    Auto Follow (manual override) | Bypass ANTT | Reach | React |
    FPS Boost | Visual Flat | Tudo Cinza | Ping/CPU/GPU FFlags |
    Fake Skins | Avatar Stealer | Shift Locks | D-Pad Xbox
]]

local ok, result = pcall(function()
    return loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
end)
if not ok or not result then return end

local Window = result:CreateWindow({ Name = "Neymar Hub | Pro", KeySystem = false })

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ContextActionService = game:GetService("ContextActionService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local Terrain = Workspace:FindFirstChildOfClass("Terrain")

local p = Players.LocalPlayer

-- ================== CONFIG ==================
local S = {
    AutoFollow = false, LockedWalkSpeed = 23,
    FollowOverride = true,
    ANTTBypass = true, ANTTMaxSpeed = 23,

    FLeg = false, RLeg = false, FHead = false, FTorso = false,
    ReachSize = 3, OffsetX = 0, OffsetY = 0, OffsetZ = 0, Visual = false,
    AutoDisableReach = true, ReachSafe = true, ReachSafeDist = 70,

    FFlagActive = false, FFlagButton = Enum.KeyCode.ButtonR1,
    FPSBoostActive = false, AllGrayActive = false,
    PerformanceFlagsActive = false, PingPresetActive = false,

    KorbloxOn = false, HeadlessOn = false,

    ShiftLockStyle = "Nenhum", ShiftLockButton = Enum.KeyCode.ButtonL3,
    ShiftLockShowBall = true,

    AutoReact = false, ReactForce = 45, ReactRange = 4, ReactCooldown = 0.2,
    ReactPreset = "Normal",

    HookKick = false, AutoAim = true,
    GuidedSpeed = 180, GuidedYBoost = 0,
    PowerMin = 65, PowerMax = 95, SpinMax = 0.85,

    GkReact = false, GkRange = 45,

    Animation = "Rock'n'roll Star",
    Hash = "NeverFearTruth",
    FallbackDir = Vector3.new(4000000, 350, 4000000),
}

-- ================== HELPERS ==================
local function getBall()
    local vf = Workspace:FindFirstChild("ViewportFrame")
    if vf then local tps = vf:FindFirstChild("TPS"); if tps and tps:IsA("BasePart") then return tps end end
    local ts = Workspace:FindFirstChild("TPSSystem")
    if ts then local b = ts:FindFirstChild("TPS"); if b and b:IsA("BasePart") then return b end end
    return nil
end

local function getAllGoals()
    local goals = {}
    local fe = Workspace:FindFirstChild("FE")
    if fe then for _, v in ipairs(fe:GetDescendants()) do
        if v:IsA("BasePart") and (v.Name:lower():find("goal") or v.Name:lower():find("gol")) then table.insert(goals, v) end
    end end
    for _, name in ipairs({"LGoals", "RGoals", "Goal", "GoalPart"}) do
        local c = Workspace:FindFirstChild(name); if c and c:IsA("BasePart") then table.insert(goals, c) end
    end
    return goals
end

local cachedGoal, spawnPos
local function getEnemyGoal()
    if cachedGoal and cachedGoal.Parent then return cachedGoal end
    local goals = getAllGoals()
    if #goals == 0 then return nil end
    if #goals == 1 then cachedGoal = goals[1]; return cachedGoal end
    if not spawnPos then
        local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
        if hrp then spawnPos = hrp.Position end
    end
    if spawnPos then
        table.sort(goals, function(a, b)
            return (a.Position - spawnPos).Magnitude > (b.Position - spawnPos).Magnitude
        end)
        cachedGoal = goals[1]; return cachedGoal
    end
    return goals[1]
end

local function rand(min, max) return min + math.random() * (max - min) end
local function randVec(amp) return Vector3.new(rand(-amp, amp), rand(-amp, amp), rand(-amp, amp)) end

-- ================== ANTT ==================
task.spawn(function()
    while task.wait(0.3) do
        if S.ANTTBypass then
            local hum = p.Character and p.Character:FindFirstChildOfClass("Humanoid")
            if hum and hum.WalkSpeed > S.ANTTMaxSpeed then hum.WalkSpeed = S.ANTTMaxSpeed end
        end
    end
end)

-- ================== AUTO FOLLOW ==================
RunService.RenderStepped:Connect(function()
    local char = p.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local b = getBall()
    if not (hrp and b) then return end

    local manualInput = hum.MoveDirection.Magnitude > 0.1

    if S.AutoFollow and not (S.FollowOverride and manualInput) then
        local dist = (hrp.Position - b.Position).Magnitude
        if dist > 1.5 then
            local dir = Vector3.new(b.Position.X - hrp.Position.X, 0, b.Position.Z - hrp.Position.Z)
            if dir.Magnitude > 0 then
                dir = dir.Unit
                hum.AutoRotate = true
                hum.WalkSpeed = S.LockedWalkSpeed
                hum:Move(dir, false)
                if hrp.Velocity.Magnitude < S.LockedWalkSpeed * 0.5 then
                    hrp.AssemblyLinearVelocity = Vector3.new(dir.X * S.LockedWalkSpeed, hrp.AssemblyLinearVelocity.Y, dir.Z * S.LockedWalkSpeed)
                end
            end
        else
            hum:Move(Vector3.zero, false)
            hum.WalkSpeed = S.LockedWalkSpeed
        end
    elseif not S.AutoFollow then
        hum.WalkSpeed = S.LockedWalkSpeed
    end
end)

-- ================== REACH ==================
local reachFolder = Instance.new("Folder", Workspace)
reachFolder.Name = "NeymarReach"

local function mkBox(color)
    local pt = Instance.new("Part")
    pt.Shape = Enum.PartType.Ball; pt.Color = color
    pt.Material = Enum.Material.ForceField; pt.Transparency = 0.85
    pt.CanCollide = false; pt.Anchored = true; pt.CastShadow = false
    pt.Parent = reachFolder; return pt
end
local vLegL = mkBox(Color3.fromRGB(0,255,0))
local vLegR = mkBox(Color3.fromRGB(0,150,255))
local vHead = mkBox(Color3.fromRGB(255,0,255))
local vTorso = mkBox(Color3.fromRGB(255,150,0))

local isMoving, stoppedTime = true, 0
RunService.PreSimulation:Connect(function()
    local char = p.Character; if not char then return end
    local b = getBall(); if not b then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not (hrp and hum) then return end
    if hum.MoveDirection.Magnitude > 0.1 then isMoving = true; stoppedTime = 0
    else isMoving = false; stoppedTime = stoppedTime + 0.1 end

    local baseSize = S.ReachSize
    local ll = char:FindFirstChild("Left Leg") or char:FindFirstChild("LeftLowerLeg")
    local rl = char:FindFirstChild("Right Leg") or char:FindFirstChild("RightLowerLeg")
    local hd = char:FindFirstChild("Head")
    local tor = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")

    local function applyOffset(cf) return cf * CFrame.new(S.OffsetX, S.OffsetY, S.OffsetZ) end
    if ll then vLegL.Size = Vector3.new(baseSize,baseSize,baseSize); vLegL.CFrame = applyOffset(ll.CFrame) end
    if rl then vLegR.Size = Vector3.new(baseSize,baseSize,baseSize); vLegR.CFrame = applyOffset(rl.CFrame) end
    if hd then vHead.Size = Vector3.new(baseSize,baseSize,baseSize); vHead.CFrame = applyOffset(hd.CFrame) end
    if tor then vTorso.Size = Vector3.new(baseSize,baseSize,baseSize); vTorso.CFrame = applyOffset(tor.CFrame) end

    local canReach = true
    if S.AutoDisableReach and not isMoving and stoppedTime > 1.5 then canReach = false end
    if S.ReachSafe and (hrp.Position - b.Position).Magnitude > S.ReachSafeDist then canReach = false end

    local function inBox(box, ball)
        local v = box.CFrame:PointToObjectSpace(ball.Position)
        local s = box.Size * 0.5
        return math.abs(v.X) <= s.X and math.abs(v.Y) <= s.Y and math.abs(v.Z) <= s.Z
    end

    if canReach then
        if S.FLeg and inBox(vLegL, b) and ll then pcall(firetouchinterest, ll, b, 0); pcall(firetouchinterest, ll, b, 1) end
        if S.RLeg and inBox(vLegR, b) and rl then pcall(firetouchinterest, rl, b, 0); pcall(firetouchinterest, rl, b, 1) end
        if S.FHead and inBox(vHead, b) and hd then pcall(firetouchinterest, hd, b, 0); pcall(firetouchinterest, hd, b, 1) end
        if S.FTorso and inBox(vTorso, b) and tor then pcall(firetouchinterest, tor, b, 0); pcall(firetouchinterest, tor, b, 1) end
    end

    if S.Visual then
        vLegL.Transparency = S.FLeg and 0.85 or 1
        vLegR.Transparency = S.RLeg and 0.85 or 1
        vHead.Transparency = S.FHead and 0.85 or 1
        vTorso.Transparency = S.FTorso and 0.85 or 1
    else
        vLegL.Transparency = 1; vLegR.Transparency = 1; vHead.Transparency = 1; vTorso.Transparency = 1
    end
end)

-- ================== D-PAD XBOX ==================
local function handleControllerInput(actionName, inputState)
    if inputState ~= Enum.UserInputState.Begin then return Enum.ContextActionResult.Sink end
    if actionName == "Neymar_Left" then
        local n = not (S.FLeg or S.RLeg or S.FHead or S.FTorso)
        S.FLeg=n; S.RLeg=n; S.FHead=n; S.FTorso=n
        result:Notify({Title="Reach "..(n and "ON" or "OFF"),Content="Setinha Esquerda",Duration=2})
    elseif actionName == "Neymar_Right" then
        S.AutoFollow = not S.AutoFollow
        result:Notify({Title="Auto Seguir "..(S.AutoFollow and "ON" or "OFF"),Content="Setinha Direita",Duration=2})
    elseif actionName == "Neymar_Up" then
        if S.ReachSize < 35 then S.ReachSize = S.ReachSize + 1 end
        result:Notify({Title="Reach +",Content="Tamanho: "..S.ReachSize,Duration=1.5})
    elseif actionName == "Neymar_Down" then
        if S.ReachSize > 1 then S.ReachSize = S.ReachSize - 1 end
        result:Notify({Title="Reach -",Content="Tamanho: "..S.ReachSize,Duration=1.5})
    end
    return Enum.ContextActionResult.Sink
end

ContextActionService:BindActionAtPriority("Neymar_Left", handleControllerInput, false, 3000, Enum.KeyCode.DPadLeft)
ContextActionService:BindActionAtPriority("Neymar_Right", handleControllerInput, false, 3000, Enum.KeyCode.DPadRight)
ContextActionService:BindActionAtPriority("Neymar_Up", handleControllerInput, false, 3000, Enum.KeyCode.DPadUp)
ContextActionService:BindActionAtPriority("Neymar_Down", handleControllerInput, false, 3000, Enum.KeyCode.DPadDown)

-- ================== FAKE SKINS ==================
local korbloxConn = nil
local function applyFakeKorblox(enable)
    local char = p.Character; if not char then return end
    local existing = char:FindFirstChild("FakeKorblox"); if existing then existing:Destroy() end
    if korbloxConn then korbloxConn:Disconnect(); korbloxConn = nil end
    local rLeg = char:FindFirstChild("RightUpperLeg") or char:FindFirstChild("Right Leg")
    if not rLeg then return end
    if enable then
        local clone = rLeg:Clone()
        clone.Name = "FakeKorblox"
        clone.Color = Color3.fromRGB(25,25,25)
        clone.Material = Enum.Material.SmoothPlastic
        clone.Transparency = 0
        clone.CanCollide = false
        clone.Massless = true
        if clone:IsA("BasePart") then
            local mesh = Instance.new("SpecialMesh")
            mesh.MeshType = Enum.MeshType.FileMesh
            mesh.MeshId = "rbxassetid://162723224"
            mesh.TextureId = "rbxassetid://162723276"
            mesh.Scale = Vector3.new(1,1,1)
            mesh.Parent = clone
        end
        for _, child in ipairs(clone:GetChildren()) do
            if child:IsA("Motor6D") or child:IsA("Attachment") or child:IsA("BillboardGui") or child:IsA("Weld") then child:Destroy() end
        end
        clone.Parent = char
        rLeg.Transparency = 1
        korbloxConn = RunService.RenderStepped:Connect(function()
            if not clone.Parent or not rLeg.Parent then return end
            clone.CFrame = rLeg.CFrame * CFrame.Angles(math.rad(-90), 0, 0)
            clone.AssemblyLinearVelocity = Vector3.zero
            clone.AssemblyAngularVelocity = Vector3.zero
        end)
    else
        rLeg.Transparency = 0
    end
end

local function applyFakeHeadless(enable)
    local char = p.Character; if not char then return end
    local head = char:FindFirstChild("Head"); if not head then return end
    if enable then
        if not head:GetAttribute("OrigTransparency") then head:SetAttribute("OrigTransparency", head.Transparency) end
        head.Transparency = 1
        head.CanCollide = false
        head.Massless = true
        for _, child in ipairs(head:GetChildren()) do
            if child:IsA("Decal") or child:IsA("Texture") then child.Transparency = 1
            elseif child:IsA("SpecialMesh") then child.TextureId = "" end
        end
        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("Accessory") and obj:FindFirstChild("Handle") then
                local handle = obj.Handle
                if (handle.Position - head.Position).Magnitude < 3 then
                    if not handle:GetAttribute("OrigTransparency") then handle:SetAttribute("OrigTransparency", handle.Transparency) end
                    handle.Transparency = 1
                end
            end
        end
        result:Notify({Title="Fake Headless",Content="ON",Duration=2})
    else
        head.Transparency = head:GetAttribute("OrigTransparency") or 0
        head.CanCollide = true
        head.Massless = false
        for _, child in ipairs(head:GetChildren()) do
            if child:IsA("Decal") or child:IsA("Texture") then child.Transparency = 0 end
        end
        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("BasePart") and obj:GetAttribute("OrigTransparency") then
                obj.Transparency = obj:GetAttribute("OrigTransparency")
            end
        end
        result:Notify({Title="Fake Headless",Content="OFF",Duration=2})
    end
end

-- ================== AVATAR STEALER ==================
local function stealAvatar(username)
    task.spawn(function()
        local char = p.Character or p.CharacterAdded:Wait()
        local success, userId = pcall(function() return Players:GetUserIdFromNameAsync(username) end)
        if not success or not userId then result:Notify({Title="Avatar",Content="Usuário não encontrado",Duration=3}); return end
        for _, child in ipairs(char:GetChildren()) do
            if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("BodyColors") or child:IsA("CharacterMesh") then child:Destroy() end
        end
        local success2, appearance = pcall(function() return Players:GetCharacterAppearanceAsync(userId) end)
        if success2 and appearance then
            for _, child in ipairs(appearance:GetChildren()) do
                if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("BodyColors") then child:Clone().Parent = char end
            end
            appearance:Destroy()
            result:Notify({Title="Avatar",Content="Avatar de "..username.." aplicado",Duration=4})
        end
    end)
end

-- ================== FFLAGS ==================
local hasFFlag = type(setfflag) == "function"
local function ff(name, value) if hasFFlag then pcall(setfflag, name, tostring(value)) end end
local origLight = { Brightness = Lighting.Brightness, Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient,
    FogEnd = Lighting.FogEnd, FogStart = Lighting.FogStart, FogColor = Lighting.FogColor, GlobalShadows = Lighting.GlobalShadows }

local function backupSky(sky)
    if not sky or sky:FindFirstChild("NeymarBackup") then return end
    local bk = Instance.new("Folder"); bk.Name = "NeymarBackup"
    for _, prop in ipairs({"SkyboxBk","SkyboxDn","SkyboxFt","SkyboxLf","SkyboxRt","SkyboxUp","SunTextureId","MoonTextureId"}) do
        local sv = Instance.new("StringValue"); sv.Name = prop; sv.Value = sky[prop]; sv.Parent = bk
    end
    local ns = Instance.new("NumberValue"); ns.Name = "StarCount"; ns.Value = sky.StarCount; ns.Parent = bk
    bk.Parent = sky
end
local function restoreSky(sky)
    if not sky then return end
    local bk = sky:FindFirstChild("NeymarBackup"); if not bk then return end
    for _, sv in ipairs(bk:GetChildren()) do pcall(function() sky[sv.Name] = sv.Value end) end
    bk:Destroy()
end

local visualFlags = {
    ["FFlagDebugSkyGray"]="True",["FFlagDebugDisableSkybox"]="True",["FFlagDisableAtmosphere"]="True",
    ["FFlagRenderSkybox"]="False",["FIntCameraFarZPlane"]="600",
    ["DFIntSmoothTerrainPhysicsRayAabbSlop"]="-9999",["DFIntAssemblyExtentsExpansionStudHundredth"]="-50",
    ["FIntTextureCompositorLowResFactor"]="4",["DFFlagEnableRequestAsyncCompression"]="False",
    ["FFlagFastGPULightCulling3"]="True",["FIntRenderShadowIntensity"]="0",["DFFlagDebugPauseVoxelizer"]="True",
    ["DFIntCullFactorPixelThresholdShadowMapHighQuality"]="2147483647",["DFIntCullFactorPixelThresholdMainViewHighQuality"]="10000",
    ["DFFlagDebugDrawBroadPhaseAABBs"]="True",["DFIntDebugFRMQualityLevelOverride"]="1",
    ["FFlagDisablePostFx"]="True",["FFlagRenderSkipGrass"]="True",["FFlagRenderSkipTerrainDecoration"]="True",
    ["DFFlagTextureQualityOverrideEnabled"]="True",["DFIntTextureQualityOverride"]="0",
    ["FFlagFastGPUCulling"]="True",["FFlagRenderUseDepthPrepass"]="True",["DFFlagDisableCSG"]="True",
    ["DFFlagDisableDPIScale"]="True",["DFFlagDisableTelemetry"]="True"
}
local function applyVideoVisuals(enable)
    for name, val in pairs(visualFlags) do ff(name, enable and val or "False") end
    if enable then
        local sky = Lighting:FindFirstChildOfClass("Sky")
        if sky then backupSky(sky); for _, prop in ipairs({"SkyboxBk","SkyboxDn","SkyboxFt","SkyboxLf","SkyboxRt","SkyboxUp"}) do sky[prop]="" end; sky.StarCount=0 end
        Lighting.FogEnd=100000; Lighting.FogStart=0; Lighting.FogColor=Color3.fromRGB(140,200,255)
        Lighting.OutdoorAmbient=Color3.fromRGB(200,200,200); Lighting.Ambient=Color3.fromRGB(200,200,200)
        Lighting.Brightness=2; Lighting.GlobalShadows=false
        for _, atm in ipairs(Lighting:GetChildren()) do if atm:IsA("Atmosphere") then atm.Density=0 end end
        for _, fx in ipairs(Lighting:GetChildren()) do if fx:IsA("PostEffect") then fx.Enabled=false end end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") then
                if not obj:FindFirstChild("NeymarGroundOrig") then
                    local om = Instance.new("StringValue"); om.Name="NeymarGroundOrig"; om.Value=tostring(obj.Material); om.Parent=obj
                    local oc = Instance.new("Color3Value"); oc.Name="NeymarGroundColorOrig"; oc.Value=obj.Color; oc.Parent=obj
                end
                obj.Material = Enum.Material.SmoothPlastic
                local n = obj.Name:lower()
                if n:find("baseplate") or n:find("ground") or n:find("field") or obj.Size.X > 50 then obj.Color = Color3.fromRGB(200,150,115) end
            end
            if obj:IsA("Decal") or obj:IsA("Texture") or obj:IsA("SurfaceAppearance") then obj:Destroy() end
        end
    else
        local sky = Lighting:FindFirstChildOfClass("Sky"); if sky then restoreSky(sky) end
        Lighting.FogEnd=origLight.FogEnd; Lighting.FogStart=origLight.FogStart; Lighting.FogColor=origLight.FogColor
        Lighting.OutdoorAmbient=origLight.OutdoorAmbient; Lighting.Ambient=origLight.Ambient
        Lighting.Brightness=origLight.Brightness; Lighting.GlobalShadows=origLight.GlobalShadows
        for _, fx in ipairs(Lighting:GetChildren()) do if fx:IsA("PostEffect") then fx.Enabled=true end end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            local om = obj:FindFirstChild("NeymarGroundOrig"); local oc = obj:FindFirstChild("NeymarGroundColorOrig")
            if om and obj:IsA("BasePart") then pcall(function() obj.Material=Enum.Material[om.Value] end); om:Destroy() end
            if oc then obj.Color=oc.Value; oc:Destroy() end
        end
    end
    result:Notify({Title=enable and "Visual ON" or "Visual OFF",Content=enable and "Flat" or "Normal",Dura
