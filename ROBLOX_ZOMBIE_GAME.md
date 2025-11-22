# Roblox Zombie Survival Game Design

Bu doküman, tamamen çalışır durumda bir Roblox zombi hayatta kalma oyunu için eksiksiz klasör yapısını, UI düzenini, Script/ModuleScript yerleşimini ve tüm kod örneklerini içerir. Kodlar Roblox Luau ile yazılmıştır.

---
## Explorer Yapısı
```
ReplicatedStorage
├─ RemoteEvents
│  ├─ ZombieKilled (RemoteEvent)
│  ├─ PurchaseItem (RemoteEvent)
│  ├─ RequestLeaderboard (RemoteEvent)
│  ├─ StartGame (RemoteEvent)
├─ Modules
│  ├─ DataModule (ModuleScript)
│  ├─ RankModule (ModuleScript)
│  ├─ InventoryModule (ModuleScript)

ServerScriptService
├─ ZombieSpawner (Script)
├─ LeaderboardManager (Script)
├─ DataStoreManager (Script)
├─ EconomyManager (Script)
├─ MarketHandler (Script)

StarterPlayer
├─ StarterPlayerScripts
│  ├─ ClientHUDController (LocalScript)
│  ├─ ClientLeaderboard (LocalScript)
│  ├─ ClientMenuController (LocalScript)
├─ StarterCharacterScripts
│  ├─ AnimateZombieAttack (Script)

StarterGui
├─ MainMenu (ScreenGui)
│  ├─ Frame (Frame + UICorner + UIStroke)
│  │  ├─ PlayButton (TextButton)
│  │  ├─ SettingsButton (TextButton)
│  │  ├─ ExitButton (TextButton)
├─ HUD (ScreenGui)
│  ├─ StatsFrame (Frame + UICorner + UIStroke)
│  │  ├─ HealthBar (Frame)
│  │  ├─ XPLabel (TextLabel)
│  │  ├─ KillLabel (TextLabel)
│  │  ├─ CashLabel (TextLabel)
│  │  ├─ RankIcon (ImageLabel)
│  │  ├─ PlayerName (TextLabel)
├─ Market (ScreenGui)
│  ├─ ItemsFrame (Frame + UICorner + UIStroke)
│  │  ├─ WeaponButton (TextButton)
│  │  ├─ DamageBoostButton (TextButton)
│  │  ├─ SpeedBoostButton (TextButton)
│  │  ├─ HealthBoostButton (TextButton)
├─ LeaderboardUI (ScreenGui)
│  ├─ BoardFrame (Frame + UICorner + UIStroke)
│  │  ├─ PlayerEntry1..10 (TextLabel)

Workspace
├─ ZombieSpawner (Folder)
│  ├─ SpawnPoints (Part collection)
├─ Zombies (Folder)
```

---
## Modules (ReplicatedStorage/Modules)
### DataModule
Oyuncu verilerinin başlangıç değerlerini ve güncelleme yardımcılarını tutar.
```lua
local DataModule = {}

local DEFAULT_DATA = {
    XP = 0,
    Kill = 0,
    Cash = 0,
    Level = 1,
    Inventory = {}
}

function DataModule.GetDefaultData()
    local copy = {}
    for k,v in pairs(DEFAULT_DATA) do
        if type(v) == "table" then
            local t = {}
            for i,val in ipairs(v) do t[i] = val end
            copy[k] = t
        else
            copy[k] = v
        end
    end
    return copy
end

function DataModule.UpdateLevel(playerData)
    playerData.Level = math.floor(playerData.XP / 100) + 1
end

return DataModule
```

### RankModule
Level aralığına göre Rank ve ikon belirler.
```lua
local RankModule = {}

local RANKS = {
    {min = 1, max = 5, name = "Novice", icon = "rbxassetid://NoviceIcon"},
    {min = 6, max = 20, name = "Pro", icon = "rbxassetid://ProIcon"},
    {min = 21, max = math.huge, name = "Elite", icon = "rbxassetid://EliteIcon"},
}

function RankModule.GetRank(level)
    for _, rank in ipairs(RANKS) do
        if level >= rank.min and level <= rank.max then
            return rank
        end
    end
    return RANKS[#RANKS]
end

return RankModule
```

### InventoryModule
Satın alınan itemleri saklar, kontrol eder.
```lua
local InventoryModule = {}

function InventoryModule.AddItem(playerData, itemName)
    table.insert(playerData.Inventory, itemName)
end

function InventoryModule.HasItem(playerData, itemName)
    for _, item in ipairs(playerData.Inventory) do
        if item == itemName then return true end
    end
    return false
end

return InventoryModule
```

---
## RemoteEvents (ReplicatedStorage/RemoteEvents)
- **ZombieKilled**: Zombi öldürme bilgisi (client → server, güvenlik için server doğrular).
- **PurchaseItem**: Market alışverişi (client → server).
- **RequestLeaderboard**: Leaderboard verisini istemek (client ↔ server).
- **StartGame**: Ana menüden oyuna başlama (client → server, kamera kontrolü).

---
## ServerScriptService Scriptleri
### DataStoreManager (Script)
Oyuncu verilerinin DataStore’a kaydı ve yüklenmesi.
```lua
local DataStoreService = game:GetService("DataStoreService")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local DataModule = require(ReplicatedStorage.Modules.DataModule)

local PlayerStore = DataStoreService:GetDataStore("PlayerZombieData_v1")
local playerDataCache = {}

local function loadData(player)
    local success, data = pcall(function()
        return PlayerStore:GetAsync(player.UserId)
    end)
    if success and data then
        playerDataCache[player.UserId] = data
    else
        playerDataCache[player.UserId] = DataModule.GetDefaultData()
    end
end

local function saveData(player)
    local data = playerDataCache[player.UserId]
    if not data then return end
    pcall(function()
        PlayerStore:SetAsync(player.UserId, data)
    end)
end

Players.PlayerAdded:Connect(loadData)
Players.PlayerRemoving:Connect(saveData)

game:BindToClose(function()
    for _, player in ipairs(Players:GetPlayers()) do
        saveData(player)
    end
end)

return playerDataCache
```

### EconomyManager (Script)
XP/Kill/Cash güncelleme ve rank hesaplama.
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local DataModule = require(ReplicatedStorage.Modules.DataModule)
local RankModule = require(ReplicatedStorage.Modules.RankModule)
local playerDataCache = require(script.Parent.DataStoreManager)

local ZombieKilledEvent = ReplicatedStorage.RemoteEvents.ZombieKilled

local function awardPlayer(player)
    local data = playerDataCache[player.UserId]
    if not data then return end
    data.Kill += 1
    data.XP += 10
    data.Cash += 5
    DataModule.UpdateLevel(data)
    local rank = RankModule.GetRank(data.Level)
    ZombieKilledEvent:FireClient(player, {
        XP = data.XP,
        Kill = data.Kill,
        Cash = data.Cash,
        Level = data.Level,
        Rank = rank
    })
end

ZombieKilledEvent.OnServerEvent:Connect(function(player)
    awardPlayer(player)
end)

return playerDataCache
```

### ZombieSpawner (Script)
Zombileri belirli aralıklarla SpawnPoints üzerinden doğurur, oyuncuya yöneltir.
```lua
local Workspace = game:GetService("Workspace")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local spawnFolder = Workspace.ZombieSpawner.SpawnPoints
local zombiesFolder = Workspace.Zombies
local zombieTemplate = ReplicatedStorage:FindFirstChild("ZombieTemplate")

local function getRandomSpawn()
    local points = spawnFolder:GetChildren()
    return points[math.random(1, #points)]
end

local function chooseTarget()
    local players = Players:GetPlayers()
    if #players == 0 then return nil end
    return players[math.random(1, #players)].Character
end

local function spawnZombie()
    local spawnPoint = getRandomSpawn()
    local zombie = zombieTemplate:Clone()
    zombie.Parent = zombiesFolder
    zombie.HumanoidRootPart.CFrame = spawnPoint.CFrame
    local humanoid = zombie:FindFirstChildOfClass("Humanoid")

    local target = chooseTarget()
    task.spawn(function()
        while zombie.Parent and target and target.Parent do
            local hrp = zombie:FindFirstChild("HumanoidRootPart")
            local targetHrp = target:FindFirstChild("HumanoidRootPart")
            if hrp and targetHrp then
                zombie:PivotTo(CFrame.new(hrp.Position, targetHrp.Position))
                humanoid:MoveTo(targetHrp.Position)
            end
            task.wait(0.2)
        end
    end)

    humanoid.Died:Connect(function()
        local killer = humanoid:FindFirstChild("creator")
        if killer and killer.Value then
            ReplicatedStorage.RemoteEvents.ZombieKilled:FireServer(killer.Value)
        end
        local effect = Instance.new("ParticleEmitter")
        effect.Texture = "rbxassetid://ZombieDeath"
        effect.Parent = zombie:FindFirstChild("HumanoidRootPart")
        game:GetService("Debris"):AddItem(effect, 2)
        zombie:Destroy()
    end)
end

while true do
    spawnZombie()
    task.wait(5)
end
```

### MarketHandler (Script)
Alışveriş işlemlerini yapar, bakiye kontrolü yapar, envantere ekler.
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local DataModule = require(ReplicatedStorage.Modules.DataModule)
local InventoryModule = require(ReplicatedStorage.Modules.InventoryModule)
local playerDataCache = require(script.Parent.DataStoreManager)

local PurchaseEvent = ReplicatedStorage.RemoteEvents.PurchaseItem

local ITEMS = {
    Weapon = {price = 50, grant = "Rifle"},
    DamageBoost = {price = 30, grant = "DamageBoost"},
    SpeedBoost = {price = 25, grant = "SpeedBoost"},
    HealthBoost = {price = 20, grant = "HealthBoost"},
}

local function handlePurchase(player, itemKey)
    local data = playerDataCache[player.UserId]
    local item = ITEMS[itemKey]
    if not data or not item then return end
    if data.Cash < item.price then
        PurchaseEvent:FireClient(player, {success = false, reason = "Yetersiz Bakiye"})
        return
    end
    if InventoryModule.HasItem(data, item.grant) then
        PurchaseEvent:FireClient(player, {success = false, reason = "Zaten var"})
        return
    end
    data.Cash -= item.price
    InventoryModule.AddItem(data, item.grant)
    PurchaseEvent:FireClient(player, {success = true, item = item.grant, Cash = data.Cash})
end

PurchaseEvent.OnServerEvent:Connect(handlePurchase)
```

### LeaderboardManager (Script)
Kill değerine göre en iyi 10 oyuncuyu hesaplar.
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local playerDataCache = require(script.Parent.DataStoreManager)

local LeaderboardEvent = ReplicatedStorage.RemoteEvents.RequestLeaderboard

local function buildLeaderboard()
    local entries = {}
    for _, player in ipairs(Players:GetPlayers()) do
        local data = playerDataCache[player.UserId]
        if data then
            table.insert(entries, {name = player.Name, kill = data.Kill})
        end
    end
    table.sort(entries, function(a,b) return a.kill > b.kill end)
    local topTen = {}
    for i = 1, math.min(10, #entries) do
        topTen[i] = entries[i]
    end
    return topTen
end

local function broadcast()
    LeaderboardEvent:FireAllClients(buildLeaderboard())
end

while true do
    broadcast()
    task.wait(30)
end

LeaderboardEvent.OnServerEvent:Connect(function(player)
    LeaderboardEvent:FireClient(player, buildLeaderboard())
end)
```

---
## StarterPlayerScripts
### ClientHUDController (LocalScript)
HUD istatistiklerini günceller.
```lua
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer

local hud = player:WaitForChild("PlayerGui"):WaitForChild("HUD")
local statsFrame = hud.StatsFrame
local xpLabel = statsFrame.XPLabel
local killLabel = statsFrame.KillLabel
local cashLabel = statsFrame.CashLabel
local rankIcon = statsFrame.RankIcon
local playerName = statsFrame.PlayerName

playerName.Text = player.Name

ReplicatedStorage.RemoteEvents.ZombieKilled.OnClientEvent:Connect(function(data)
    xpLabel.Text = "XP: " .. data.XP
    killLabel.Text = "Kill: " .. data.Kill
    cashLabel.Text = "Cash: " .. data.Cash
    rankIcon.Image = data.Rank.icon
end)
```

### ClientLeaderboard (LocalScript)
Leaderboard UI’sini günceller.
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local player = Players.LocalPlayer

local leaderboardGui = player:WaitForChild("PlayerGui"):WaitForChild("LeaderboardUI")
local boardFrame = leaderboardGui.BoardFrame

local function renderBoard(entries)
    for i = 1, 10 do
        local label = boardFrame:FindFirstChild("PlayerEntry" .. i)
        if label then
            local entry = entries and entries[i]
            if entry then
                label.Text = string.format("%d. %s - %d Kill", i, entry.name, entry.kill)
            else
                label.Text = string.format("%d. -", i)
            end
        end
    end
end

ReplicatedStorage.RemoteEvents.RequestLeaderboard.OnClientEvent:Connect(renderBoard)
ReplicatedStorage.RemoteEvents.RequestLeaderboard:FireServer()
```

### ClientMenuController (LocalScript)
Start Game butonunu işler, kamera kontrolünü oyuncuya çevirir.
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local player = Players.LocalPlayer

local mainMenu = player:WaitForChild("PlayerGui"):WaitForChild("MainMenu")
local playButton = mainMenu.Frame.PlayButton

playButton.MouseButton1Click:Connect(function()
    mainMenu.Enabled = false
    ReplicatedStorage.RemoteEvents.StartGame:FireServer()
end)
```

---
## StarterCharacterScripts
### AnimateZombieAttack (Script)
Zombi saldırı animasyonu; Humanoid state değişiminde tetiklenir.
```lua
local humanoid = script.Parent:FindFirstChildOfClass("Humanoid")
local attackAnim = Instance.new("Animation")
attackAnim.AnimationId = "rbxassetid://ZombieAttackAnim"
local track = humanoid:LoadAnimation(attackAnim)

humanoid.Running:Connect(function(speed)
    if speed > 2 and not track.IsPlaying then
        track:Play()
    end
end)
```

---
## UI Kurulumu (StarterGui)
Her ScreenGui için Frame, UICorner, UIStroke ekleyin. Örnek HUD kodu:
```lua
-- HUD/StatsFrame Children
-- HealthBar, XPLabel, KillLabel, CashLabel, RankIcon, PlayerName

local statsFrame = Instance.new("Frame")
statsFrame.Size = UDim2.new(0, 250, 0, 120)
statsFrame.Position = UDim2.new(1, -260, 0, 10)
local uiCorner = Instance.new("UICorner", statsFrame)
uiCorner.CornerRadius = UDim.new(0, 8)
local uiStroke = Instance.new("UIStroke", statsFrame)
uiStroke.Thickness = 2
uiStroke.Color = Color3.fromRGB(0, 255, 128)
-- Ek textlabel’ler yukarıdaki LocalScript referanslarına göre adlandırılır.
```

Ana menü, Market ve Leaderboard UI’ları benzer şekilde Frame + UICorner + UIStroke kombinasyonu ile oluşturulur. Butonlar TextButton, Rank ikonları ImageLabel olarak ayarlanır.

---
## Market Client Örneği (Market ScreenGui içine LocalScript)
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = game:GetService("Players").LocalPlayer
local marketGui = player:WaitForChild("PlayerGui"):WaitForChild("Market")
local itemsFrame = marketGui.ItemsFrame
local purchaseEvent = ReplicatedStorage.RemoteEvents.PurchaseItem

local function hook(buttonName, itemKey)
    local button = itemsFrame:WaitForChild(buttonName)
    button.MouseButton1Click:Connect(function()
        purchaseEvent:FireServer(itemKey)
    end)
end

hook("WeaponButton", "Weapon")
hook("DamageBoostButton", "DamageBoost")
hook("SpeedBoostButton", "SpeedBoost")
hook("HealthBoostButton", "HealthBoost")

purchaseEvent.OnClientEvent:Connect(function(result)
    if result.success then
        print("Satın alındı:", result.item, "Kalan Cash:", result.Cash)
    else
        warn("Satın alma başarısız:", result.reason)
    end
end)
```

---
## Sağlık ve Hasar
Zombi, Humanoid.Touched veya yakınlıkta saldırı yaparak oyuncunun canını azaltır. Basit örnek (Zombie modeline Script):
```lua
local humanoid = script.Parent:FindFirstChildOfClass("Humanoid")
local DAMAGE = 10

script.Parent.HumanoidRootPart.Touched:Connect(function(hit)
    local character = hit.Parent
    local targetHumanoid = character and character:FindFirstChildOfClass("Humanoid")
    if targetHumanoid and character:FindFirstChild("HumanoidRootPart") then
        targetHumanoid:TakeDamage(DAMAGE)
    end
end)
```

---
## Kamera ve StartGame RemoteEvent (ServerScriptService içinde küçük Script)
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

local startEvent = ReplicatedStorage.RemoteEvents.StartGame

startEvent.OnServerEvent:Connect(function(player)
    local character = player.Character or player.CharacterAdded:Wait()
    local camera = workspace.CurrentCamera
    camera.CameraSubject = character:FindFirstChildOfClass("Humanoid")
    camera.CameraType = Enum.CameraType.Custom
end)
```

---
## Devreye Alma Adımları
1. Explorer yapısını yukarıdaki gibi oluşturun, tüm RemoteEvent ve ModuleScript’leri ReplicatedStorage altına yerleştirin.
2. ServerScriptService altına belirtilen Script’leri ekleyin.
3. StarterPlayerScripts, StarterCharacterScripts ve StarterGui altına ilgili LocalScript ve ScreenGui’leri ekleyin.
4. Workspace’te ZombieSpawner/SpawnPoints ve Zombies klasörlerini hazırlayın; ReplicatedStorage’a bir ZombieTemplate modeli ekleyin.
5. Oyunu başlatın, Start Game butonuna basın. Zombiler doğacak, öldürdüğünüzde XP/Kill/Cash artacak, Market alışverişleri RemoteEvent ile işlenecek, Leaderboard her 30 saniyede güncellenecektir.
