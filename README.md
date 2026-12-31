-- WWHub V8.8.11 - Keep this private if it contains API_TOKEN
_G.main = {"RapidNomad905", "TurboHawk7706"}
_G.afk = {"abc"}
_G.pointcap = "500"
_G.fpscap = "25"
_G.mainQEnabled = true
_G.WWHubMinPlayers = 6
_G.WWHubCloudURL = "https://wwhub-coordinator.seashoploader.workers.dev"
_G.WWHubCloudToken = "bonuschin007" -- private API token, rotate if shared
_G.WWHubCloudAutoJoin = true -- automatic leader-first grouping

--- V.8.8.11 Points and Action Diagnostics
repeat task.wait(0.1) until game:IsLoaded()

task.spawn(function()
    local ok, err = pcall(function()
        local source = game:HttpGet("https://raw.githubusercontent.com/hassanxzayn-lua/Anti-afk/main/antiafkbyhassanxzyn")
        local fn, compileError = loadstring(source)
        assert(fn, compileError)
        fn()
    end)
    if not ok then warn("[WWHub] External Anti-AFK failed: " .. tostring(err)) end
end)


local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")
local EarlyLP = Players.LocalPlayer

local MAIN_PLACE_ID = 1458767429
local AFK_WORLD_PLACE_ID = 5411459567

local HttpEarly = game:GetService("HttpService")
local envEarly = (getgenv and getgenv()) or _G
local DIAGNOSTIC_WEBHOOK = "https://discord.com/api/webhooks/1587422050044219525/GwX7Hpy5hY0GXgt0Ma34CnNgBepGudNs69TV_GneE9zeLU_cN1wNKw9Xj4_FExCVctHL"
local function placeNotice(state, detail)
    task.spawn(function()
        local ok, err = pcall(function()
            local fn = request or http_request or (syn and syn.request) or (http and http.request)
            assert(type(fn) == "function", "HTTP request unavailable")
            local response = fn({Url=DIAGNOSTIC_WEBHOOK, Method="POST", Headers={["Content-Type"]="application/json"}, Body=HttpEarly:JSONEncode({content=("WWHub | %s | %s | PlaceId: %s | JobId: %s%s"):format(EarlyLP.Name, state, tostring(game.PlaceId), tostring(game.JobId), detail and (" | " .. tostring(detail)) or "")})})
            local status = response and (response.StatusCode or response.Status)
            if status and (tonumber(status) or 0) >= 400 then error("HTTP " .. tostring(status)) end
        end)
        if not ok then warn("[WWHub Place Diagnostics] " .. tostring(err)) end
    end)
end

local function prepareTeleportRerun()
    local queueFn = queue_on_teleport or queueonteleport or (syn and syn.queue_on_teleport)
    if type(queueFn) ~= "function" then return false, "executor queue unavailable; enable auto execute" end
    local names = {"main", "afk", "pointcap", "fpscap", "mainQEnabled", "WWHubMinPlayers", "WWHubCloudURL", "WWHubCloudToken", "WWHubCloudAutoJoin"}
    local config = {}
    for _, name in ipairs(names) do
        local value = _G[name]
        if value == nil then value = envEarly[name] end
        if value == nil and type(envEarly.WWHubConfig) == "table" then value = envEarly.WWHubConfig[name] end
        if value ~= nil then config[name] = value end
    end
    local ok, result = pcall(function()
        local json = HttpEarly:JSONEncode(config)
        local url = "https://napzonehub.seashoploader.workers.dev/"
        local scriptText = ("local c=game:GetService('HttpService'):JSONDecode(%q); local e=(getgenv and getgenv()) or _G; for k,v in pairs(c) do _G[k]=v; e[k]=v end; e.WWHubConfig=c; loadstring(game:HttpGet(%q))()"):format(json, url)
        queueFn(scriptText)
    end)
    return ok, ok and "queued" or tostring(result)
end

local queued, queueStatus = prepareTeleportRerun()
placeNotice("script started", "re-execute: " .. queueStatus)
if not queued then warn("[WWHub] " .. queueStatus) end

-- Recover from ABA's separate AFK Chamber place.
-- This block runs before the farm loops and never blind-hops in the main place.
if game.PlaceId == AFK_WORLD_PLACE_ID then
	local RETRY_WAIT = 35
	local MAX_RETRIES = 3
	local failed = false
	local failureText = ""
	local connection
	connection = TeleportService.TeleportInitFailed:Connect(function(player, result, message)
		if player == EarlyLP then
			failed = true
			failureText = tostring(result) .. ": " .. tostring(message)
			warn("[WWHub AFK Recovery] TeleportInitFailed: " .. failureText)
			placeNotice("return failed", failureText)
		end
	end)

	for attempt = 1, MAX_RETRIES do
		if game.PlaceId ~= AFK_WORLD_PLACE_ID then break end
		failed = false
		failureText = ""
		warn(("[WWHub AFK Recovery] AFK Chamber detected | Public return attempt %d/%d")
			:format(attempt, MAX_RETRIES))
		placeNotice("AFK detected", "return attempt " .. attempt)
		task.wait(2)
		local ok, err = pcall(function()
			TeleportService:Teleport(MAIN_PLACE_ID, EarlyLP)
		end)
		if not ok then
			failed = true
			failureText = tostring(err)
			warn("[WWHub AFK Recovery] Teleport call failed: " .. failureText)
			placeNotice("return failed", failureText)
		end

		-- An accepted teleport changes the place; failure events can be asynchronous.
		local started = os.clock()
		while os.clock() - started < RETRY_WAIT and game.PlaceId == AFK_WORLD_PLACE_ID and not failed do
			task.wait(1)
		end
		if attempt < MAX_RETRIES and game.PlaceId == AFK_WORLD_PLACE_ID then
			task.wait(5)
		end
	end

	if connection then connection:Disconnect() end
	if game.PlaceId == AFK_WORLD_PLACE_ID then
		warn("[WWHub AFK Recovery] Could not return after 3 attempts. No rapid retry loop. Check Roblox connectivity and executor Auto Execute on Teleport.")
	end
	return
end

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VUser   = game:GetService("VirtualUser")
local VIM     = game:GetService("VirtualInputManager")
local Http    = game:GetService("HttpService")
local UIS     = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local SoundService = game:GetService("SoundService")
local LP      = Players.LocalPlayer

-- Visuals unchanged: character clothing, FX, HUD moves and sound are no longer altered.

local resetSequence = 0
local actionNoticeLabel = nil
local actionNoticeToken = 0
local lastAction = "Waiting for farm"
local lastResetReason = "No reset observed"
local lastScriptResetAt = 0
local resetHistoryLabel = nil
local function rememberReset(reason)
    lastResetReason = tostring(reason or "Unknown reason")
    lastScriptResetAt = os.clock()
    if resetHistoryLabel then resetHistoryLabel.Text = "LAST RESET: " .. lastResetReason end
end
local function notifyAction(title, message, duration)
	local msg=tostring(message or "")
	lastAction = tostring(title or "WWHub") .. " | " .. msg
	pcall(function()
		StarterGui:SetCore("SendNotification",{
			Title = title or "WWHub",
			Text = msg,
			Duration = duration or 5
		})
	end)
	warn(("[WWHub] %s | %s"):format(tostring(title or "WWHub"),msg))
	if actionNoticeLabel then
        actionNoticeLabel.Text = "LAST ACTION: " .. lastAction
    end
end

local myName = LP.Name

-- ===== Robust external config bridge =====
-- Priority:
--   1) Fresh _G values visible to this BODY
--   2) Explicit getgenv().WWHubConfig written by the loader
--   3) Legacy getgenv().main/afk fallback
-- This prevents stale getgenv() values from overriding a newly-run loader.
local ENV=(getgenv and getgenv()) or _G
local BRIDGE=(type(ENV.WWHubConfig)=="table" and ENV.WWHubConfig) or {}

local function normalizeList(value)
	local out={}

	if type(value)=="string" then
		for part in string.gmatch(value,"[^,]+") do
			local s=part:gsub("^%s+",""):gsub("%s+$","")
			if s~="" then table.insert(out,s) end
		end
		return out
	end

	if type(value)=="table" then
		for _,v in ipairs(value) do
			if type(v)=="string" then
				local s=v:gsub("^%s+",""):gsub("%s+$","")
				if s~="" then table.insert(out,s) end
			end
		end
	end

	return out
end

local function usableListValue(v)
	if type(v)=="string" then
		return v:gsub("%s+","")~=""
	end
	if type(v)=="table" then
		return next(v)~=nil
	end
	return false
end

local function chooseConfigValue(localValue,bridgeValue,envValue)
	if usableListValue(localValue) then return localValue,"_G" end
	if usableListValue(bridgeValue) then return bridgeValue,"WWHubConfig" end
	if usableListValue(envValue) then return envValue,"getgenv" end
	return nil,"EMPTY"
end

local rawMain,mainSource=chooseConfigValue(
	_G and _G.main,
	BRIDGE.main,
	ENV.main
)
local rawAfk,afkSource=chooseConfigValue(
	_G and _G.afk,
	BRIDGE.afk,
	ENV.afk
)

local mainCfg=normalizeList(rawMain)
local afkCfg=normalizeList(rawAfk)

_G.main=mainCfg
_G.afk=afkCfg
ENV.main=mainCfg
ENV.afk=afkCfg
BRIDGE.main=mainCfg
BRIDGE.afk=afkCfg
ENV.WWHubConfig=BRIDGE

local function chooseScalar(localValue,bridgeValue,envValue,defaultValue)
	if localValue~=nil then return localValue end
	if bridgeValue~=nil then return bridgeValue end
	if envValue~=nil then return envValue end
	return defaultValue
end

local externalCap=tonumber(chooseScalar(
	_G and _G.pointcap,
	BRIDGE.pointcap,
	ENV.pointcap,
	1000
)) or 1000
_G.pointcap=externalCap
ENV.pointcap=externalCap
BRIDGE.pointcap=externalCap

local externalFpsCap=math.max(1,math.floor(tonumber(chooseScalar(
	_G and _G.fpscap,
	BRIDGE.fpscap,
	ENV.fpscap,
	20
)) or 20))
_G.fpscap=externalFpsCap
ENV.fpscap=externalFpsCap
BRIDGE.fpscap=externalFpsCap

-- MAIN Q remote is optional; farming and TP remain active when disabled.
local mainQEnabled=chooseScalar(
    _G and _G.mainQEnabled,
    BRIDGE.mainQEnabled,
    ENV.mainQEnabled,
    true
) ~= false
_G.mainQEnabled=mainQEnabled
ENV.mainQEnabled=mainQEnabled
BRIDGE.mainQEnabled=mainQEnabled

local antiAfkJumpSec=math.max(60,math.floor(tonumber(chooseScalar(
	_G and _G.antiAfkJumpSec,
	BRIDGE.antiAfkJumpSec,
	ENV.antiAfkJumpSec,
	300
)) or 300))
_G.antiAfkJumpSec=antiAfkJumpSec
ENV.antiAfkJumpSec=antiAfkJumpSec
BRIDGE.antiAfkJumpSec=antiAfkJumpSec

pcall(function()
	if setfpscap then setfpscap(externalFpsCap) end
end)

warn("[WWHub] Config source MAIN="..tostring(mainSource).." AFK="..tostring(afkSource))

local function sameUser(a,b)
	a=tostring(a or ""):gsub("^%s+",""):gsub("%s+$",""):lower()
	b=tostring(b or ""):gsub("^%s+",""):gsub("%s+$",""):lower()
	return a~="" and a==b
end

local IS_MAIN=false
local IS_AFK=false

for _,n in ipairs(_G.main) do
	if sameUser(n,myName) then IS_MAIN=true break end
end

for _,n in ipairs(_G.afk) do
	if sameUser(n,myName) and not IS_MAIN then IS_AFK=true break end
end

local IS_FARMER=IS_MAIN or IS_AFK
local FARM_ROLE=IS_AFK and "AFK" or (IS_MAIN and "MAIN" or "UNLISTED")
local manualOverride=false
local lastStartMode=IS_FARMER and "AUTO" or "MANUAL"
local autoStartAttempts=0

warn("[WWHub] User: "..tostring(myName))
warn("[WWHub] Role: "..FARM_ROLE)
warn("[WWHub] Main count: "..tostring(#_G.main))
warn("[WWHub] AFK count: "..tostring(#_G.afk))
warn("[WWHub] Main config: "..table.concat(_G.main,", "))
warn("[WWHub] AFK config: "..table.concat(_G.afk,", "))
if not IS_FARMER then
	warn("[WWHub] UNLISTED diagnostic: local username did not match any loaded MAIN/AFK entry")
end

-- Preserve all original character outfits, effects, explosions and animations.

-- ===== WWHub Cloud Coordinator / Redfinger / Farm Metrics v8.8.5 =====
local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local Http = game:GetService("HttpService")
local lp = Players.LocalPlayer

local function requestHTTP(args)
    local fn = request or http_request
    if type(fn) ~= "function" then
        pcall(function() fn = syn and syn.request end)
    end
    if type(fn) ~= "function" then return nil, "Executor HTTP request unavailable" end
    local ok, res = pcall(fn, args)
    if not ok then return nil, tostring(res) end
    if type(res) ~= "table" then return nil, "No HTTP response" end
    if tonumber(res.StatusCode) ~= 200 then return nil, "HTTP " .. tostring(res.StatusCode) end
    local success, data = pcall(function() return Http:JSONDecode(res.Body) end)
    return success and data or nil, success and nil or "Invalid response JSON"
end

local function serverSnapshot()
    local result = {}
    local folder = RS:FindFirstChild("Servers")
    if not folder then return result end
    for _, server in ipairs(folder:GetChildren()) do
        if server:IsA("Folder") then
            local a = server:GetAttributes()
            local typeName = tostring(a.Type or "")
            local mode = tostring(a.Mode or "")
            local m = mode:lower()
            if typeName:lower() == "special" and (m:find("ffa", 1, true) or (m:find("kill", 1, true) and m:find("team", 1, true))) then
                local users = {}
                for _, child in ipairs(server:GetChildren()) do
                    local id = tonumber(child.Name)
                    if id then users[#users+1] = id end
                end
                result[#result+1] = {
                    jobId = server.Name, type = typeName, mode = mode,
                    playerCount = tonumber(a.PlayerCount) or #users,
                    maxPlayers = tonumber(a.MaxPlayers) or 16,
                    users = users
                }
            end
        end
    end
    return result
end

local serverTP = RS:FindFirstChild("ServerTP")
local lastJob, stableChecks = "", 0
local lastMove = 0
local moveFile = "WWHubCloudHop_" .. tostring(lp.UserId) .. ".txt"
pcall(function()
    if type(readfile)=="function" then lastMove = tonumber(readfile(moveFile)) or 0 end
end)

local cloudStatsProvider=nil
local function heartbeat()
    local url = tostring(_G.WWHubCloudURL or ""):gsub("/$", "")
    local token = tostring(_G.WWHubCloudToken or "")
    if url:find("YOUR-WORKER", 1, true) or token:find("PASTE_", 1, true) then
        return nil, "Set WWHubCloudURL and WWHubCloudToken first"
    end
    return requestHTTP({
        Url = url .. "/api/heartbeat", Method = "POST",
        Headers = { ["Content-Type"]="application/json", ["Authorization"]="Bearer " .. token },
        Body = Http:JSONEncode({
            username = lp.Name,
            userId = lp.UserId,
            jobId = tostring(workspace:GetAttribute("ServerBrowserJobId") or game.JobId),
            state = "running",
            main = _G.main,
            afk = _G.afk,
            minPlayers = tonumber(_G.WWHubMinPlayers) or 6,
            servers = serverSnapshot(),
            stats = (function()
                if type(cloudStatsProvider)~="function" then return nil end
                local ok,data=pcall(cloudStatsProvider)
                return ok and data or nil
            end)()
        })
    })
end

local smartServerText = "CLOUD: CONNECTING"
local smartMainCount = #_G.main
print("[WWHub Cloud] Starting heartbeat for " .. lp.Name)
task.spawn(function()
    local browser = RS:FindFirstChild("StaffServerList")
    if browser and browser:IsA("RemoteFunction") then
        pcall(function() browser:InvokeServer("watch") end)
    end
end)

task.spawn(function()
while task.wait(10) do
    local data, err = heartbeat()
    if not data or not data.ok then
        smartServerText = "CLOUD: OFFLINE"
        warn("[WWHub Cloud] Offline: " .. tostring(err or data and data.error))
    else
        local a = data.assignment
        smartServerText = "CLOUD: " .. tostring(data.online) .. "/" .. tostring(data.configured) .. (a and (" " .. tostring(a.kind) .. " G" .. tostring(a.groupSize)) or " WAIT")
        print(string.format("[WWHub Cloud] Online %s/%s | %s | %s", tostring(data.online), tostring(data.configured), tostring(data.reason), a and (a.kind .. " group " .. tostring(a.groupSize)) or "No assignment"))
        if a and _G.WWHubCloudAutoJoin == true then
            local current = tostring(workspace:GetAttribute("ServerBrowserJobId") or game.JobId)
            if current == a.jobId then
                lastJob, stableChecks = a.jobId, 0
            elseif a.canJoin ~= true then
                -- Followers must not teleport until the elected leader is at
                -- the destination. No random server hop on a stale assignment.
                stableChecks = 0
                smartServerText = "CLOUD: WAIT LEADER " .. tostring(a.leader or "?")
            else
                if lastJob == a.jobId then stableChecks += 1 else lastJob = a.jobId stableChecks = 1 end
                if stableChecks >= 2 and os.time()-lastMove >= 180 and serverTP then
                    lastMove = os.time()
                    pcall(function() if type(writefile)=="function" then writefile(moveFile, tostring(lastMove)) end end)
                    print("[WWHub Cloud] Group leader=" .. tostring(a.leader) .. " | Join target " .. a.jobId)
                    local ok,e = pcall(function() serverTP:FireServer(a.jobId) end)
                    if not ok then warn("[WWHub Cloud] Join error: " .. tostring(e)) end
                end
            end
        end
    end
end

end)

-- ===== Vars =====
local FARM_BASE = Vector3.new(200, 2000, 200)
local FARM_PAIR_SPACING = 0.15
local FARM_ALT_OFFSET = 0.15

local function getRoleIndex(list)
	for i,n in ipairs(list) do
		if sameUser(n,myName) then return i end
	end
	return 1
end

local farmIndex = IS_AFK and getRoleIndex(_G.afk) or getRoleIndex(_G.main)
local pairX = (farmIndex - 1) * FARM_PAIR_SPACING
local farmPos = FARM_BASE + Vector3.new(pairX, 0, IS_AFK and FARM_ALT_OFFSET or 0)
local altCFrame = CFrame.new(farmPos)
-- Stable per-account safe spot: no stacking when the round ends.
local safeIndex = IS_AFK and (#_G.main + getRoleIndex(_G.afk)) or getRoleIndex(_G.main)
local safeColumn = (safeIndex - 1) % 4
local safeRow = math.floor((safeIndex - 1) / 4)
local pauseCFrame = CFrame.new(156 + safeColumn*3.5, 1, -43 + safeRow*3.5)
local baseName    = "WWHub_BasePlate"
local tpDist      = 0.55
local safeLimit   = 8


local loopMain      = false
local starting      = false
local farmRequested = false
local farmRunToken  = 0
local selectingTeam = false
local pointsCapped  = false
local roundPaused   = false
local roundPauseReason = nil
local roundResetting   = false
local handledChar   = nil
local timerTpDone   = false
local endRoundResetDone = false
local gui           = nil
_G.pointcap = math.max(100, tonumber(_G.pointcap) or 1000)

-- ===== Gold Progress Tracking =====
local scriptStartTime = os.time()
local startGold       = nil
local farmStartTime   = nil
local farmStartGold   = nil

local WebhookURL = "https://discord.com/api/webhooks/1453628734090514533/ddACObJX5Iuv966TcspBAEmkd5Er2ZfiVCMdoHzyONWLJ1CoqlDaAn3vg9D1GiZkvPoR"
local _request
if not pcall(function() _request = request or http_request or http.request end) then
	_request = function() end
end

local avatarUrl = ""
task.spawn(function()
	pcall(function()
		local url = ("https://thumbnails.roblox.com/v1/users/avatar-headshot?userIds=%d&size=420x420&format=Png&isCircular=false"):format(LP.UserId)
		local r = Http:JSONDecode(game:HttpGet(url))
		if r and r.data and r.data[1] then avatarUrl = r.data[1].imageUrl or "" end
	end)
end)

-- capture starting Gold as soon as it's available (retry up to ~50s)
task.spawn(function()
	for _ = 1, 50 do
		local ok, v = pcall(function()
			return LP:WaitForChild("ReplicatedStats"):WaitForChild("Gold").Value
		end)
		if ok and v then startGold = v break end
		task.wait(1)
	end
	if startGold == nil then startGold = 0 end
end)

-- ===== Helpers =====
local function getChar() return LP.Character end
local function getHRP()  local c = getChar() return c and c:FindFirstChild("HumanoidRootPart") end
local function getHum()  local c = getChar() return c and c:FindFirstChildOfClass("Humanoid") end
local function getInput()
	local bp = LP:FindFirstChild("Backpack") local c = getChar()
	return (bp and bp:FindFirstChild("Input")) or (c and c:FindFirstChild("Input")) or LP:FindFirstChild("Input")
end
local function fireInput(action, data)
	local inp = getInput() if not inp then return end
	pcall(function() if data then inp:FireServer(action, data) else inp:FireServer(action) end end)
end
local function makeBase()
	local b = workspace:FindFirstChild(baseName)
	if not b then
		b = Instance.new("Part") b.Name = baseName b.Anchored = true
		b.Color = Color3.fromRGB(35,35,35) b.Material = Enum.Material.SmoothPlastic b.Parent = workspace
	end
	b.Size = Vector3.new(500, 0.4, 500)
	b.CFrame = CFrame.new(altCFrame.Position - Vector3.new(0, 3, 0))
end
local function isNearCF(cf, limit)
	local hrp = getHRP() if not hrp or not cf then return false end
	return (hrp.Position - cf.Position).Magnitude <= (limit or tpDist)
end
local function tpToCF(cf)
	if not cf then return false end makeBase()
	local hrp = getHRP() if not hrp then return false end
	pcall(function()
		hrp.AssemblyLinearVelocity  = Vector3.new(0,0,0)
		hrp.AssemblyAngularVelocity = Vector3.new(0,0,0)
		hrp.CFrame = cf
	end)
	return true
end
local function getMainCF()
	local p = altCFrame.Position
	return CFrame.lookAt(p, p + Vector3.new(0,0,1))
end
local function tpToSafeZone()
	local cf = pauseCFrame
	task.spawn(function()
		for _ = 1, 20 do
			if not gui or not gui.Parent then break end
			local hrp = getHRP()
			if hrp then
				pcall(function()
					hrp.AssemblyLinearVelocity  = Vector3.new(0,0,0)
					hrp.AssemblyAngularVelocity = Vector3.new(0,0,0)
					hrp.CFrame = cf
				end)
				task.wait(0.25) hrp = getHRP()
				if hrp and (hrp.Position - cf.Position).Magnitude <= safeLimit then break end
			end
			task.wait(0.25)
		end
	end)
end

-- ===== Bakugou Q Remote =====
local function fireBakugouQ()
	if not IS_MAIN or not mainQEnabled then return end
	local inp=getInput()
	local hrp=getHRP()
	if not inp or not hrp then return end

	pcall(function()
		inp:FireServer("dodge",{
			TagName="ExplodDodge",
			explod=Enum.KeyCode.W,
			ServerSwoosh=false,
			pos=hrp.CFrame
		})
	end)
end

local function forceFieldOff()
	fireInput("ForceFieldOff")
end

-- Anti-AFK
pcall(function()
	LP.Idled:Connect(function()
		pcall(function()
			VUser:CaptureController()
			VUser:Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
			task.wait(0.1)
			VUser:Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
		end)
	end)
end)

-- Game-level anti-AFK pulse:
-- every 5 minutes (default), send a real Space input + Humanoid jump.
-- Skip obvious team-pad selection moments so it does not knock the player off a pad.
task.spawn(function()
	while task.wait(antiAfkJumpSec) do
		if not gui or not gui.Parent then break end
		if not (farmRequested or loopMain) then continue end

		local teamPadPresent=workspace:FindFirstChild("Red Team")
			or workspace:FindFirstChild("Blue Team")
			or workspace:FindFirstChild("Green Team")
			or workspace:FindFirstChild("Yellow Team")
		if selectingTeam or teamPadPresent then
			continue
		end

		local char=LP.Character
		local hum=char and char:FindFirstChildOfClass("Humanoid")
		if hum and hum.Health>0 then
			pcall(function()
				VIM:SendKeyEvent(true,Enum.KeyCode.Space,false,game)
				hum.Jump=true
				hum:ChangeState(Enum.HumanoidStateType.Jumping)
				task.wait(0.08)
				VIM:SendKeyEvent(false,Enum.KeyCode.Space,false,game)
			end)
			warn("[WWHub] Anti-AFK jump pulse")
		end
	end
end)

-- ===== Farm Character Verify =====
local characterFixing = false

local function characterKey(name)
	return tostring(name or ""):lower():gsub("[^%w]","")
end

local function readEquippedCharacter()
	local char = LP.Character
	for _,container in ipairs({char or false,LP:FindFirstChild("ReplicatedStats") or false,LP}) do
		if container then
			for _,field in ipairs({"CharacterName","CurrentCharacter","EquippedCharacter"}) do
				local attr = container:GetAttribute(field)
				if type(attr) == "string" and attr ~= "" then return attr end
				local value = container:FindFirstChild(field)
				if value and value:IsA("StringValue") and value.Value ~= "" then return value.Value end
			end
		end
	end
	return nil
end

local function getChooseRemote()
	local bp = LP:FindFirstChild("Backpack")
	local c = LP.Character
	local st = (bp and bp:FindFirstChild("ServerTraits")) or (c and c:FindFirstChild("ServerTraits")) or LP:FindFirstChild("ServerTraits")
	return st and st:FindFirstChild("Choose")
end

local function fireSelectRemote(charName)
	local inp = getInput()
	if inp then
		local ok = pcall(function()
			inp:FireServer("CharacterButton",charName)
			task.wait(0.15)
			local fresh = getInput()
			if fresh then fresh:FireServer("ClickPlay") end
		end)
		if ok then return true end
	end

	local choose = getChooseRemote()
	if choose then
		return pcall(function()
			choose:FireServer(charName)
			task.wait(0.15)
			local fresh = getChooseRemote()
			if fresh then fresh:FireServer("PLAY") end
		end)
	end
	return false
end

local function farmCharacterName()
	return IS_MAIN and "Bakugou" or "Ichigo"
end

local function isKnownWrongFarmCharacter()
	local equipped = readEquippedCharacter()
	if not equipped then return false,nil end
	local target = farmCharacterName()
	return characterKey(equipped) ~= characterKey(target),equipped
end

local function ensureFarmCharacter(reason)
	if characterFixing then return false end
	if not farmRequested and not loopMain then return false end

	characterFixing=true
	local target=farmCharacterName()
	local equipped=readEquippedCharacter()

	if equipped and characterKey(equipped)==characterKey(target) then
		characterFixing=false
		return true
	end

	if equipped then
		notifyAction("Character Fix","Wrong character: "..tostring(equipped).." -> "..target.." | "..tostring(reason or ""),5)
	end

	-- ABA often does not expose the equipped character name.
	-- In that case don't burn 8+ seconds waiting for a value that never appears.
	if not equipped then
		local sent=false
		for _=1,2 do
			if not farmRequested and not loopMain then
				characterFixing=false
				return false
			end
			sent=fireSelectRemote(target) or sent
			pcall(function()
				local pg=LP:FindFirstChild("PlayerGui")
				local respawning=pg and pg:FindFirstChild("Respawning")
				local done=respawning and respawning:FindFirstChild("Done")
				if done then done:FireServer() end
			end)
			task.wait(0.18)
		end
		characterFixing=false
		return sent
	end

	local deadline=os.clock()+3
	while os.clock()<deadline do
		if not farmRequested and not loopMain then
			characterFixing=false
			return false
		end

		fireSelectRemote(target)
		task.wait(0.2)
		equipped=readEquippedCharacter()
		if equipped and characterKey(equipped)==characterKey(target) then
			notifyAction("Character Ready",target.." confirmed",3)
			characterFixing=false
			return true
		end
	end

	notifyAction("Character Error","Could not confirm "..target.." | observed "..tostring(readEquippedCharacter()),5)
	characterFixing=false
	return false
end

-- ===== Bakugou Auto Buy =====
local bakugouBuyTried = false

local function buyBakugou()
	if not IS_MAIN or bakugouBuyTried then return end
	local ok = pcall(function()
		local backpack = LP:WaitForChild("Backpack",10)
		local serverTraits = backpack and backpack:WaitForChild("ServerTraits",10)
		local choose = serverTraits and serverTraits:WaitForChild("Choose",10)
		if not choose then error("Choose remote missing") end
		choose:FireServer("Bakugou")
		task.wait(0.05)
		choose:FireServer("PLAY")
		task.wait(0.12)
	end)
	if ok then bakugouBuyTried = true end
end

-- ===== Character =====
local function fireRespawnDone()
	local r = LP:WaitForChild("PlayerGui"):FindFirstChild("Respawning")
	if r and r:FindFirstChild("Done") then pcall(function() r.Done:FireServer() end) end
end
local function afterCharLoaded(char)
	if not char or handledChar == char then return end
	handledChar = char
	char:WaitForChild("HumanoidRootPart",10)
	char:WaitForChild("Humanoid",10)
	task.wait(0.15)
	fireRespawnDone()
	task.wait(0.05)
	forceFieldOff()
end
local function resetChar(reason)
	if not farmRequested and not loopMain then return false end
	resetSequence+=1
	rememberReset("#"..resetSequence.." | "..tostring(reason or "Unknown reason"))
	notifyAction("WWHub Reset",("#%d | %s"):format(resetSequence,reason or "Unknown reason"),5)

	local c=getChar()
	if c then
		local h=c:FindFirstChildOfClass("Humanoid")
		if h and h.Health>0 then h.Health=0 end
	end

	pcall(function()
		game:GetService("ReplicatedStorage"):WaitForChild("Loaded"):FireServer()
	end)

	task.wait(0.35)
	if not farmRequested and not loopMain then return false end

	local nc=getChar()
	if nc then afterCharLoaded(nc) end
	return true
end

-- ===== Stats =====
local function getPoints() local ok,v = pcall(function() return LP.leaderstats.Points.Value end) return ok and v or 0 end
local function getTimerValue()
	local ok,v = pcall(function()
		local hud = LP.PlayerGui:FindFirstChild("HUD") if not hud then return 0 end
		local t = hud:FindFirstChild("Timer") if not t then return 0 end
		return (t:IsA("TextLabel") or t:IsA("TextBox")) and (tonumber(t.Text) or 0) or (tonumber(t.Value) or 0)
	end)
	return ok and v or 0
end
local lastKnownLevel = nil
local function getLevel()
	local ok,v = pcall(function()
		-- Try replicated/non-GUI values first.
		local attr = LP:GetAttribute("Level")
		if tonumber(attr) then return tonumber(attr) end

		local replicatedStats = LP:FindFirstChild("ReplicatedStats")
		local leaderstats = LP:FindFirstChild("leaderstats")
		local char = LP.Character
		local charStats = char and char:FindFirstChild("Stats")

		for _,root in ipairs({replicatedStats or false,leaderstats or false,LP,char or false,charStats or false}) do
			if root then
				local level = root:FindFirstChild("Level")
				if level and (level:IsA("IntValue") or level:IsA("NumberValue")) then
					return tonumber(level.Value)
				end
			end
		end

		for _,obj in ipairs(LP:GetDescendants()) do
			if obj.Name == "Level" and (obj:IsA("IntValue") or obj:IsA("NumberValue")) then
				return tonumber(obj.Value)
			end
		end

		-- ABA currently exposes the actual displayed level through HUD.LocalHUDScript.
		local pg = LP:FindFirstChild("PlayerGui")
		local hud = pg and pg:FindFirstChild("HUD")
		local rb = hud and hud:FindFirstChild("RightBotCorner")
		local line2 = rb and rb:FindFirstChild("Line2")
		local lvl = line2 and line2:FindFirstChild("Lvl")
		if lvl and (lvl:IsA("TextLabel") or lvl:IsA("TextBox")) then
			local n = tonumber(tostring(lvl.Text):match("[Ll]vl%.?%s*(%d+)") or tostring(lvl.Text):match("(%d+)"))
			if n then return n end
		end

		return lastKnownLevel
	end)
	if ok and tonumber(v) then lastKnownLevel = tonumber(v) end
	return lastKnownLevel
end

local PRESTIGE_POOL = {
	["Achilles"]=true,["Chiaotzu"]=true,["Deidara"]=true,["Fubuki"]=true,
	["Hercule Satan"]=true,["Mr President"]=true,["Ritsu"]=true,
	["Satsuki Kiryuin"]=true,["Shadow DIO"]=true,["Shisui"]=true,
	["Super Dummy"]=true,["Tobi"]=true,["Tokita Ohma"]=true,
	["Zamasu [Fused]"]=true,["Zenitsu"]=true
}

local function getPrestigeCount()
	local ok,count = pcall(function()
		local rs = LP:FindFirstChild("ReplicatedStats")
		local unlocked = rs and rs:FindFirstChild("Unlocked")
		if not unlocked or type(unlocked.Value) ~= "string" then return 0 end
		local data = Http:JSONDecode(unlocked.Value)
		if type(data) ~= "table" then return 0 end
		local n = 0
		for name in pairs(PRESTIGE_POOL) do
			if data[name] ~= nil then n += 1 end
		end
		return n
	end)
	return ok and tonumber(count) or 0
end

-- ===== Point Cap Visibility Safety =====
local function isFarmAccount(name)
	for _,n in ipairs(_G.main) do
		if sameUser(n,name) then return true end
	end
	for _,n in ipairs(_G.afk) do
		if sameUser(n,name) then return true end
	end
	return false
end

local function hasOutsider()
	for _, plr in ipairs(Players:GetPlayers()) do
		if not isFarmAccount(plr.Name) then
			return true
		end
	end
	return false
end

-- ===== Gold / Single Point Cap =====
local function getGold()
	local ok,v=pcall(function()
		return LP:WaitForChild("ReplicatedStats"):WaitForChild("Gold").Value
	end)
	return ok and v or 0
end

local function getEffectiveCap()
	return math.max(100,tonumber(_G.pointcap) or 1000)
end

local function adjustEffectiveCap(delta)
	_G.pointcap=math.max(100,getEffectiveCap()+delta)
	ENV.pointcap=_G.pointcap
	if getPoints()<getEffectiveCap() then
		pointsCapped=false
	end
end

-- Farm profit/time is measured from the moment a farm run actually starts.
local function markFarmStart()
	farmStartTime=os.time()
	farmStartGold=getGold()
end

local function getFarmProgress()
	local current=getGold()
	local base=farmStartGold or current
	local gained=current-base
	local elapsed=farmStartTime and math.max(0,os.time()-farmStartTime) or 0
	return gained,elapsed
end

local function getGoldProgressText()
	local gained,elapsed=getFarmProgress()
	local hh=math.floor(elapsed/3600)
	local mm=math.floor((elapsed%3600)/60)
	local sign=gained>=0 and "+" or ""
	return string.format("%s%d Gold | Farm %02d:%02d",sign,gained,hh,mm)
end

-- Stats provider is registered AFTER real farm stats functions are initialized.
-- The existing Cloud heartbeat will include metrics without a second HTTP loop.
cloudStatsProvider=function()
    local gained,elapsed=getFarmProgress()
    return {
        level=getLevel(),
        gold=getGold(),
        prestige=getPrestigeCount(),
        points=getPoints(),
        pointCap=getEffectiveCap(),
        sessionGain=farmStartTime and gained or nil,
        elapsedSeconds=farmStartTime and elapsed or nil,
        farmStartedAt=farmStartTime,
        role=FARM_ROLE,
        status=loopMain and (roundPaused and "Paused" or "Farming") or (starting and "Starting" or "Stopped")
    }
end

-- ===== Webhook =====
local function sendWebhook(label)
	task.spawn(function()
		pcall(function()
			local money, lvl, pts = "N/A","N/A","N/A"
			pcall(function()
				money = tostring(LP:WaitForChild("ReplicatedStats"):WaitForChild("Gold").Value)
				local realLevel = getLevel()
				if realLevel ~= nil then lvl = tostring(realLevel) else lvl = "?" end
				pts = tostring(LP.leaderstats.Points.Value)
			end)
			-- ถ้า level >= 100 ให้ติดตรา max level ต่อท้าย
			pcall(function()
				local lvlNum = tonumber(lvl:match("%d+"))
				if lvlNum and lvlNum >= 100 then
					lvl = lvl .. " 🟢"
				end
			end)
			local progressText = "N/A"
			pcall(function() progressText = getGoldProgressText() end)
			_request({
				Url = WebhookURL, Method = "POST",
				Headers = {["Content-Type"] = "application/json"},
				Body = Http:JSONEncode({
					username = "WW Hub", avatar_url = avatarUrl,
					embeds = {{
						title = "⚡ WWHub — "..label, color = 0x46C864,
						thumbnail = {url = avatarUrl},
						fields = {
							{name="👤 Player", value=LP.DisplayName.." (@"..LP.Name..")", inline=false},
							{name="💰 Money",  value=money, inline=true},
							{name="⭐ Level",  value=lvl,   inline=true},
							{name="🎯 Points", value=pts,   inline=true},
							{name="📈 Progress", value=progressText, inline=false},
						},
						footer    = {text = "WWHub • "..os.date("%d/%m/%Y %H:%M:%S")},
						timestamp = os.date("!%Y-%m-%dT%H:%M:%SZ")
					}}
				})
			})
		end)
	end)
end

-- ===== Blocked Mode =====
local function isVisibleGuiObject(obj)
	if not obj or not obj:IsA("GuiObject") then return false end
	if not obj.Visible then return false end
	local p = obj.Parent
	while p and p ~= LP.PlayerGui do
		if p:IsA("GuiObject") and not p.Visible then return false end
		p = p.Parent
	end
	return true
end

local function getVisibleTeamModeHint()
	local pg=LP:FindFirstChild("PlayerGui")
	if not pg then return nil end
	local function matchMode(raw)
		local tx=tostring(raw or ""):lower()
		if tx:find("team battle",1,true) then return "Team Battle" end
		if tx:find("kills team",1,true) then return "Kills Team" end
		if tx:find("3 teams",1,true) or tx:find("three teams",1,true) then return "3 Teams" end
		return nil
	end
	for _,obj in ipairs(pg:GetDescendants()) do
		if (obj:IsA("TextLabel") or obj:IsA("TextBox") or obj:IsA("TextButton")) and isVisibleGuiObject(obj) then
			local mode=matchMode(obj.Text)
			if mode then return mode end
		elseif obj:IsA("StringValue") then
			local nm=tostring(obj.Name or ""):lower()
			if nm:find("mode",1,true) or nm:find("game",1,true) then
				local mode=matchMode(obj.Value)
				if mode then return mode end
			end
		end
	end
	return nil
end

local function getBlockedMode()
	local pg = LP:FindFirstChild("PlayerGui")
	if not pg then return nil end
	local lb = pg:FindFirstChild("CustomLeaderboard")
	if not lb then return nil end
	local m = lb:FindFirstChild("Main") or lb

	-- Strong Juggernaut detection.
	for _,obj in ipairs(m:GetDescendants()) do
		local nm = tostring(obj.Name or ""):lower()
		if nm == "juggernaut" or nm:find("juggernaut",1,true) then
			return "Juggernaut"
		end
		if (obj:IsA("TextLabel") or obj:IsA("TextBox") or obj:IsA("TextButton")) and isVisibleGuiObject(obj) then
			local tx = tostring(obj.Text or ""):lower()
			if tx:find("juggernaut",1,true) then return "Juggernaut" end
		end
	end

	-- In any detected team round, generic Lives must NEVER trigger the blocked-mode reset.
	local teamMode=getVisibleTeamModeHint()
	local teamPadPresent=workspace:FindFirstChild("Red Team") or workspace:FindFirstChild("Blue Team")
		or workspace:FindFirstChild("Green Team") or workspace:FindFirstChild("Yellow Team")
	if LP.Team~=nil or teamMode or teamPadPresent then
		return nil
	end

	-- Lives must contain an actual numeric lives value, not only an object named "Lives".
	for _,obj in ipairs(m:GetDescendants()) do
		if (obj:IsA("IntValue") or obj:IsA("NumberValue")) and tostring(obj.Name or ""):lower() == "lives" then
			local n = tonumber(obj.Value)
			if n and n > 0 then return "Lives" end
		elseif (obj:IsA("TextLabel") or obj:IsA("TextBox") or obj:IsA("TextButton")) and isVisibleGuiObject(obj) then
			local tx = tostring(obj.Text or "")
			local n = tx:match("[Ll][Ii][Vv][Ee][Ss]%s*:%s*(%d+)") or tx:match("[Ll][Ii][Vv][Ee][Ss]%s+(%d+)")
			if tonumber(n) and tonumber(n) > 0 then return "Lives" end
		end
	end
	return nil
end

local function getLivesValue()
	local pg = LP:FindFirstChild("PlayerGui")
	if not pg then return nil end

	for _, obj in ipairs(pg:GetDescendants()) do
		if obj:IsA("IntValue") or obj:IsA("NumberValue") then
			if (obj.Name or ""):lower() == "lives" then
				return tonumber(obj.Value)
			end
		elseif obj:IsA("TextLabel") or obj:IsA("TextBox") or obj:IsA("TextButton") then
			local tx = tostring(obj.Text or "")
			local n = tx:match("[Ll][Ii][Vv][Ee][Ss]%s*:%s*(%d+)")
				or tx:match("[Ll][Ii][Vv][Ee][Ss]%s+(%d+)")
			if n then return tonumber(n) end
		end
	end
	return nil
end

local function waitForRespawn(oldChar, timeout)
	local started = os.clock()
	timeout = timeout or 10
	while gui and gui.Parent and loopMain and (os.clock() - started) < timeout do
		local lives = getLivesValue()
		if lives ~= nil and lives <= 0 then
			return false
		end

		local c = getChar()
		local h = c and c:FindFirstChildOfClass("Humanoid")
		local hrp = c and c:FindFirstChild("HumanoidRootPart")
		if c and c ~= oldChar and h and hrp and h.Health > 0 then
			afterCharLoaded(c)
			return true
		end
		task.wait(0.1)
	end
	return false
end

local function drainLives()
	local initialLives = getLivesValue()
	local resetCount = 0
	local missingSince = nil

	while gui and gui.Parent and loopMain and roundPaused do
		local lives = getLivesValue()
		local bm = getBlockedMode()

		if lives ~= nil then
			missingSince = nil
			if lives <= 0 then break end
		elseif not bm then
			missingSince = missingSince or os.clock()

			-- ระหว่างตาย/เกิดใหม่ UI จะหายชั่วคราว ห้ามหยุด reset ทันที
			if initialLives then
				if resetCount >= initialLives and (os.clock() - missingSince) >= 2 then
					break
				end
			elseif (os.clock() - missingSince) >= 5 then
				break
			end
		else
			missingSince = nil
		end

		local oldChar = getChar()
		local hum = oldChar and oldChar:FindFirstChildOfClass("Humanoid")
		if hum and hum.Health > 0 then
			resetCount += 1
			resetSequence += 1
			rememberReset("#"..resetSequence.." | Blocked "..tostring(bm or roundPauseReason or "Unknown").." | Lives="..tostring(lives or "?"))
			notifyAction("WWHub Reset",("#%d | Blocked %s | Lives=%s | Drain #%d"):format(
				resetSequence,tostring(bm or roundPauseReason or "Unknown"),tostring(lives or "?"),resetCount
			),6)
			pcall(function() hum.Health = 0 end)

			pcall(function()
				ReplicatedStorage:WaitForChild("Loaded"):FireServer()
			end)

			waitForRespawn(oldChar, 10)
		else
			task.wait(0.25)
		end

		task.wait(0.5)
	end
end

local function pauseFarm(reason)
	if roundPaused then return end
	roundPaused = true roundPauseReason = reason or "Blocked"
	pointsCapped = false
	notifyAction("Farm Paused","Blocked mode confirmed: "..roundPauseReason.." -> reset/drain",6)
	sendWebhook("Farm Paused — "..roundPauseReason)
	if roundResetting then return end roundResetting = true
	task.spawn(function()
		-- Juggernaut/Lives: reset repeatedly until Lives reaches 0
		drainLives()
		tpToSafeZone()

		local clear = 0
		while gui and gui.Parent and loopMain and roundPaused do
			local bm = getBlockedMode()
			if bm then
				clear = 0
				tpToSafeZone()
				task.wait(1)
			else
				clear += 1
				if clear >= 3 then break end
				task.wait(1)
			end
		end

		local last = roundPauseReason
		roundPaused=false roundPauseReason=nil roundResetting=false
		if gui and gui.Parent and loopMain then
			notifyAction("Farm Resumed","Blocked mode cleared: "..tostring(last),5)
			sendWebhook("Farm Resumed — "..last)
		end
	end)
end

-- Timer watchdog (now uses dynamic Gold-based cap)
task.spawn(function()
	while true do
		task.wait(0.3)
		if loopMain then
			local pts = getPoints() local timer = getTimerValue()
			local capNow = getEffectiveCap()

			-- No outsiders = no point cap. Re-enable automatically if an outsider joins.
			if not hasOutsider() then
				pointsCapped = false
			elseif pts >= capNow then
				pointsCapped = true
			else
				pointsCapped = false
			end
			if timer > 0 and timer <= 2 and not timerTpDone and not roundPaused then
				timerTpDone = true
				notifyAction("Farm Action","End round timer <= 2 -> TP Safe Zone",4)
				tpToSafeZone()
				if not endRoundResetDone then
					endRoundResetDone = true
					task.spawn(function()
						task.wait(0.25)
						if loopMain then
							resetChar("End round: timer <= 2")
							task.wait(0.75)
							ensureFarmCharacter("After end-round reset")
						end
					end)
				end
			end
			if timerTpDone then
				-- Re-arm only after the next round timer is clearly running again.
				-- Team pads may remain/spawn during respawn/intermission; using them here caused reset loops.
				if timer >= 10 then
					timerTpDone=false
					endRoundResetDone=false
				end
			end
		else
			pointsCapped = false timerTpDone = false
		end
	end
end)

-- startFarm
local function startFarm(source)
	if not IS_FARMER then
		notifyAction("Not Listed","Press START to run this unlisted account manually as MAIN",8)
		return false
	end

	if loopMain then
		starting=false
		return true
	end
	if starting then return false end

	farmRunToken+=1
	local myToken=farmRunToken
	farmRequested=true
	lastStartMode=source or lastStartMode or "AUTO"
	starting=true

	local function cancelled()
		return not farmRequested
			or myToken~=farmRunToken
			or not gui
			or not gui.Parent
	end

	makeBase()
	if cancelled() then
		starting=false
		return false
	end

	-- Reset round state first.
	roundPaused=false
	roundPauseReason=nil
	roundResetting=false
	timerTpDone=false
	endRoundResetDone=false
	pointsCapped=false

	-- IMPORTANT:
	-- Enter RUNNING immediately. Character purchase/select/reset is background work.
	-- This means a listed MAIN no longer waits on Backpack/ServerTraits/Respawning
	-- before the farm-position TP loop becomes active.
	loopMain=true
	starting=false
	markFarmStart()

	sendWebhook(FARM_ROLE.." Farm Started")
	notifyAction("Farm Running",FARM_ROLE.." | "..tostring(lastStartMode).." start",4)

	-- Prepare/verify the requested character without blocking farm TP.
	task.spawn(function()
		if cancelled() or not loopMain then return end

		characterFixing=true
		local target=farmCharacterName()

		local ok,err=pcall(function()
			if IS_MAIN then
				buyBakugou()
			end
			if cancelled() or not loopMain then return end

			fireSelectRemote(target)
			task.wait(0.12)
			if cancelled() or not loopMain then return end

			resetChar("Background startup character sync")
		end)

		characterFixing=false

		if not ok then
			warn("[WWHub] Background character prep error: "..tostring(err))
		end

		if not cancelled() and loopMain then
			task.spawn(function()
				ensureFarmCharacter("Background startup verify")
			end)
		end
	end)

	return true
end

-- Team selection — MAIN and AFK use opposing teams
local allTeamPads = {"Red Team", "Blue Team", "Green Team", "Yellow Team"}

local function hasAnyTeamPad()
	for _, name in ipairs(allTeamPads) do
		if workspace:FindFirstChild(name) then return true end
	end
	return false
end

local function getMyTeamPad()
	local availablePads={}
	local padCount=0

	for _,name in ipairs(allTeamPads) do
		if workspace:FindFirstChild(name) then
			padCount+=1
			availablePads[padCount]=name
		end
	end

	if padCount==0 then return nil end

	local padIndex=1
	if IS_MAIN then
		local mainIndex=getRoleIndex(_G.main)
		padIndex=((mainIndex-1)%padCount)+1
	elseif IS_AFK then
		local afkIndex=getRoleIndex(_G.afk)
		if padCount>=2 then
			-- Put each ALT on the next color from its paired MAIN.
			padIndex=(afkIndex%padCount)+1
		else
			padIndex=1
		end
	end

	local selectedName=availablePads[padIndex]
	if not selectedName then return nil end
	return workspace:FindFirstChild(selectedName)
end

local function selectTeam()
	if selectingTeam then return end
	selectingTeam = true

	local lastPadWarp=0
	while gui and gui.Parent and loopMain and not roundPaused and hasAnyTeamPad() do
		local currentPad = getMyTeamPad()
		local hrp = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")

		if currentPad and hrp then
			local pp = currentPad:IsA("BasePart") and currentPad or currentPad:FindFirstChildWhichIsA("BasePart")
			if pp then
				local target=pp.CFrame + Vector3.new(0,3,0)
				if (hrp.Position-target.Position).Magnitude>2.5 and os.clock()-lastPadWarp>=0.65 then
					lastPadWarp=os.clock()
					pcall(function()
						hrp.AssemblyLinearVelocity = Vector3.new(0,0,0)
						hrp.AssemblyAngularVelocity = Vector3.new(0,0,0)
						hrp.CFrame = target
					end)
				end
			end
		end

		task.wait(0.1)
	end

	-- Do not release farm TP until team pads are really gone.
	if gui and gui.Parent and loopMain and not roundPaused then
		task.wait(0.35)
	end
	selectingTeam = false
end

task.spawn(function()
	-- เรียง FFA ก่อน team เพื่อลด chance เจอ team mode
	local modes = {
		"Free For All",  -- 1st priority
		"Kills FFA",     -- 2nd
		"Kills Team",    -- 3rd
		"3 Teams",       -- 4th
		"Team Battle",   -- 5th
	}
	while gui.Parent do
		if loopMain and not roundPaused then
			for _, m in ipairs(modes) do fireInput("mode", m) task.wait(0.3) end
			task.wait(2)
		else task.wait(3) end
	end
end)

-- NoClip
local noClipOn = false
task.spawn(function()
	while gui and gui.Parent do
		task.wait(0.1)
		if loopMain and not roundPaused and not timerTpDone then
			if not noClipOn then noClipOn = true end
			local c = getChar()
			if c then
				for _, p in ipairs(c:GetDescendants()) do
					if p:IsA("BasePart") then p.CanCollide = false end
				end
				local hrp = getHRP()
				if hrp and hrp.Position.Y < -10 then
					pcall(function()
						hrp.CFrame = CFrame.new(hrp.Position.X, 5, hrp.Position.Z)
						hrp.AssemblyLinearVelocity = Vector3.new(0,0,0)
					end)
				end
			end
		else
			if noClipOn then
				noClipOn = false local c = getChar()
				if c then for _, p in ipairs(c:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide = true end end end
			end
		end
	end
end)


-- ===== GUI =====
gui=Instance.new("ScreenGui")
gui.Name="WWHub_GUI_v8_8_0"
gui.ResetOnSpawn=false
gui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling
gui.DisplayOrder=1000000
gui.Parent=game.CoreGui

local toggleBtn=Instance.new("TextButton")
toggleBtn.Size=UDim2.new(0,42,0,42)
toggleBtn.Position=UDim2.new(0,10,0.5,-21)
toggleBtn.BackgroundColor3=Color3.fromRGB(18,18,28)
toggleBtn.Text="⚡"
toggleBtn.TextSize=20
toggleBtn.TextColor3=Color3.fromRGB(150,70,255)
toggleBtn.Font=Enum.Font.GothamBold
toggleBtn.ZIndex=10
toggleBtn.Parent=gui
Instance.new("UICorner",toggleBtn).CornerRadius=UDim.new(0,10)
local tst=Instance.new("UIStroke",toggleBtn)
tst.Color=Color3.fromRGB(110,40,200)
tst.Thickness=2

local panel=Instance.new("Frame")
panel.Size=UDim2.new(0,310,0,582)
panel.Position=UDim2.new(0.5,-155,0.5,-291)
panel.BackgroundColor3=Color3.fromRGB(14,14,22)
panel.BorderSizePixel=0
panel.Active=true
panel.Parent=gui
Instance.new("UICorner",panel).CornerRadius=UDim.new(0,14)
local pst=Instance.new("UIStroke",panel)
pst.Color=Color3.fromRGB(100,35,190)
pst.Thickness=2

local dragging,dragStart,dragPos
panel.InputBegan:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
		dragging=true dragStart=i.Position dragPos=panel.Position
	end
end)
panel.InputEnded:Connect(function(i)
	if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dragging=false end
end)
if UIS then
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
			local d=i.Position-dragStart
			panel.Position=UDim2.new(dragPos.X.Scale,dragPos.X.Offset+d.X,dragPos.Y.Scale,dragPos.Y.Offset+d.Y)
		end
	end)
end

local header=Instance.new("Frame")
header.Size=UDim2.new(1,0,0,48)
header.BackgroundColor3=Color3.fromRGB(20,20,32)
header.BorderSizePixel=0
header.Parent=panel
Instance.new("UICorner",header).CornerRadius=UDim.new(0,14)

local titleLbl=Instance.new("TextLabel")
titleLbl.Size=UDim2.new(1,-50,1,0)
titleLbl.Position=UDim2.new(0,12,0,0)
titleLbl.BackgroundTransparency=1
titleLbl.Text="⚡ WW Hub v8.8.11"
titleLbl.TextColor3=Color3.fromRGB(155,80,255)
titleLbl.TextSize=18
titleLbl.Font=Enum.Font.GothamBold
titleLbl.TextXAlignment=Enum.TextXAlignment.Left
titleLbl.Parent=header

local closeBtn=Instance.new("TextButton")
closeBtn.Size=UDim2.new(0,32,0,32)
closeBtn.Position=UDim2.new(1,-40,0,8)
closeBtn.BackgroundColor3=Color3.fromRGB(190,35,55)
closeBtn.Text="✕"
closeBtn.TextColor3=Color3.fromRGB(255,255,255)
closeBtn.TextSize=15
closeBtn.Font=Enum.Font.GothamBold
closeBtn.Parent=header
Instance.new("UICorner",closeBtn).CornerRadius=UDim.new(0,8)

local function makeStatCard(x,title)
	local card=Instance.new("Frame")
	card.Size=UDim2.new(0,90,0,62)
	card.Position=UDim2.new(0,x,0,58)
	card.BackgroundColor3=Color3.fromRGB(22,24,38)
	card.BorderSizePixel=0
	card.Parent=panel
	Instance.new("UICorner",card).CornerRadius=UDim.new(0,10)
	local stroke=Instance.new("UIStroke",card)
	stroke.Color=Color3.fromRGB(48,52,78)
	stroke.Thickness=1

	local name=Instance.new("TextLabel")
	name.Size=UDim2.new(1,-8,0,18)
	name.Position=UDim2.new(0,4,0,6)
	name.BackgroundTransparency=1
	name.Text=title
	name.TextColor3=Color3.fromRGB(145,155,185)
	name.TextSize=10
	name.Font=Enum.Font.GothamBold
	name.Parent=card

	local value=Instance.new("TextLabel")
	value.Size=UDim2.new(1,-8,0,28)
	value.Position=UDim2.new(0,4,0,26)
	value.BackgroundTransparency=1
	value.Text="-"
	value.TextColor3=Color3.fromRGB(240,244,255)
	value.TextScaled=true
	value.Font=Enum.Font.GothamBold
	value.Parent=card
	return value
end

local lvValue=makeStatCard(10,"LEVEL")
local goldValue=makeStatCard(110,"GOLD")
local prestigeValue=makeStatCard(210,"PRESTIGE")

local progressLbl=Instance.new("TextLabel")
progressLbl.Size=UDim2.new(1,-20,0,34)
progressLbl.Position=UDim2.new(0,10,0,126)
progressLbl.BackgroundColor3=Color3.fromRGB(22,24,38)
progressLbl.Text="PROFIT +0 GOLD  |  FARM 00:00"
progressLbl.TextColor3=Color3.fromRGB(255,210,80)
progressLbl.TextSize=12
progressLbl.Font=Enum.Font.GothamBold
progressLbl.TextXAlignment=Enum.TextXAlignment.Center
progressLbl.Parent=panel
Instance.new("UICorner",progressLbl).CornerRadius=UDim.new(0,9)
local progressStroke=Instance.new("UIStroke",progressLbl)
progressStroke.Color=Color3.fromRGB(48,52,78)
progressStroke.Thickness=1

local statusLbl=Instance.new("TextLabel")
statusLbl.Size=UDim2.new(1,-20,0,42)
statusLbl.Position=UDim2.new(0,10,0,168)
statusLbl.BackgroundColor3=Color3.fromRGB(22,24,38)
statusLbl.BackgroundTransparency=0
statusLbl.Text="FARM: CHECKING CONFIG..."
statusLbl.TextColor3=Color3.fromRGB(190,200,225)
statusLbl.TextSize=12
statusLbl.Font=Enum.Font.GothamBold
statusLbl.TextWrapped=true
statusLbl.TextXAlignment=Enum.TextXAlignment.Center
statusLbl.TextYAlignment=Enum.TextYAlignment.Center
statusLbl.Parent=panel
Instance.new("UICorner",statusLbl).CornerRadius=UDim.new(0,9)
local statusStroke=Instance.new("UIStroke",statusLbl)
statusStroke.Color=Color3.fromRGB(48,52,78)
statusStroke.Thickness=1

actionNoticeLabel=Instance.new("TextLabel")
actionNoticeLabel.Size=UDim2.new(1,-20,0,40)
actionNoticeLabel.Position=UDim2.new(0,10,0,246)
actionNoticeLabel.BackgroundColor3=Color3.fromRGB(75,28,35)
actionNoticeLabel.BackgroundTransparency=0.05
actionNoticeLabel.TextColor3=Color3.fromRGB(255,225,225)
actionNoticeLabel.TextSize=10
actionNoticeLabel.Font=Enum.Font.GothamBold
actionNoticeLabel.TextWrapped=true
actionNoticeLabel.Visible=true
actionNoticeLabel.Text="LAST ACTION: " .. lastAction
actionNoticeLabel.Parent=panel
Instance.new("UICorner",actionNoticeLabel).CornerRadius=UDim.new(0,8)

local pointsLabel=Instance.new("TextLabel")
pointsLabel.Size=UDim2.new(1,-20,0,27)
pointsLabel.Position=UDim2.new(0,10,0,214)
pointsLabel.BackgroundColor3=Color3.fromRGB(22,24,38)
pointsLabel.TextColor3=Color3.fromRGB(255,210,80)
pointsLabel.TextSize=13
pointsLabel.Font=Enum.Font.GothamBold
pointsLabel.Text="POINTS: —"
pointsLabel.Parent=panel
Instance.new("UICorner",pointsLabel).CornerRadius=UDim.new(0,8)

resetHistoryLabel=Instance.new("TextLabel")
resetHistoryLabel.Size=UDim2.new(1,-20,0,40)
resetHistoryLabel.Position=UDim2.new(0,10,0,292)
resetHistoryLabel.BackgroundColor3=Color3.fromRGB(45,32,46)
resetHistoryLabel.TextColor3=Color3.fromRGB(255,222,190)
resetHistoryLabel.TextSize=10
resetHistoryLabel.Font=Enum.Font.GothamBold
resetHistoryLabel.TextWrapped=true
resetHistoryLabel.Text="LAST RESET: "..lastResetReason
resetHistoryLabel.Parent=panel
Instance.new("UICorner",resetHistoryLabel).CornerRadius=UDim.new(0,8)

local function watchCharacterDeath(character)
    task.spawn(function()
        local humanoid=character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid",10)
        if not humanoid then return end
        humanoid.Died:Connect(function()
            if os.clock()-lastScriptResetAt > 5 or lastScriptResetAt == 0 then
                lastResetReason="Character died | cause unknown (game, player, or other script)"
                if resetHistoryLabel then resetHistoryLabel.Text="LAST DEATH: "..lastResetReason end
            end
        end)
    end)
end
LP.CharacterAdded:Connect(watchCharacterDeath)
if LP.Character then watchCharacterDeath(LP.Character) end

local function mkBtn(txt,col,y,h)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(1,-20,0,h or 46)
	b.Position=UDim2.new(0,10,0,y)
	b.BackgroundColor3=col
	b.Text=txt
	b.TextColor3=Color3.fromRGB(255,255,255)
	b.TextSize=17
	b.Font=Enum.Font.GothamBold
	b.Parent=panel
	Instance.new("UICorner",b).CornerRadius=UDim.new(0,10)
	return b
end

local startBtn=mkBtn("🎮 START",Color3.fromRGB(50,185,90),340,48)
local stopBtn=mkBtn("⏹ STOP",Color3.fromRGB(190,50,50),396,48)

local capLbl=Instance.new("TextLabel")
capLbl.Size=UDim2.new(1,-95,0,26)
capLbl.Position=UDim2.new(0,10,0,452)
capLbl.BackgroundTransparency=1
capLbl.Text="🎯 Cap: "..getEffectiveCap()
capLbl.TextColor3=Color3.fromRGB(255,200,60)
capLbl.TextSize=12
capLbl.Font=Enum.Font.GothamBold
capLbl.TextXAlignment=Enum.TextXAlignment.Left
capLbl.Parent=panel

local function mkSBtn(txt,xOff)
	local b=Instance.new("TextButton")
	b.Size=UDim2.new(0,36,0,28)
	b.Position=UDim2.new(1,xOff,0,451)
	b.BackgroundColor3=Color3.fromRGB(40,40,55)
	b.Text=txt
	b.TextColor3=Color3.fromRGB(255,255,255)
	b.TextSize=16
	b.Font=Enum.Font.GothamBold
	b.Parent=panel
	Instance.new("UICorner",b).CornerRadius=UDim.new(0,7)
	return b
end
local capMinus=mkSBtn("−",-90)
local capPlus=mkSBtn("+",-48)

local renderEnabled=true
local renderBtn=mkBtn("👁 Render: ON",Color3.fromRGB(0,120,210),486,38)
renderBtn.TextSize=14

-- ===== GUI cleanup control =====
local destroyBtn=Instance.new("TextButton")
destroyBtn.Size=UDim2.new(1,-20,0,30)
destroyBtn.Position=UDim2.new(0,10,0,534)
destroyBtn.BackgroundColor3=Color3.fromRGB(35,35,50)
destroyBtn.Text="DESTROY GUI"
destroyBtn.TextColor3=Color3.fromRGB(200,200,220)
destroyBtn.TextSize=11
destroyBtn.Font=Enum.Font.GothamBold
destroyBtn.Parent=panel
Instance.new("UICorner",destroyBtn).CornerRadius=UDim.new(0,8)

local function setStatus(txt,col)
	statusLbl.Text=tostring(txt or "")
	statusLbl.TextColor3=col or Color3.fromRGB(190,200,225)
	statusLbl.Font=Enum.Font.GothamBold
end

toggleBtn.MouseButton1Click:Connect(function() panel.Visible = not panel.Visible end)
startBtn.MouseButton1Click:Connect(function()
	if not IS_FARMER then
		manualOverride=true
		IS_MAIN=true
		IS_AFK=false
		IS_FARMER=true
		FARM_ROLE="MAIN"
		farmIndex=1
		pairX=0
		farmPos=FARM_BASE
		altCFrame=CFrame.new(farmPos)
		notifyAction("Manual Farm","Unlisted account enabled manually as MAIN",5)
	end
	lastStartMode="MANUAL"
	task.spawn(function()
		local ok=startFarm("MANUAL")
		if ok and loopMain then
			startBtn.BackgroundColor3=Color3.fromRGB(40,190,100)
			startBtn.Text="⏸ RUNNING"
		end
	end)
	startBtn.BackgroundColor3=Color3.fromRGB(210,145,35)
	startBtn.Text="⏳ STARTING"
end)
stopBtn.MouseButton1Click:Connect(function()
	-- Cancel both an active farm and a STARTING sequence.
	farmRequested=false
	farmRunToken+=1
	loopMain=false
	starting=false
	selectingTeam=false
	roundPaused=false
	roundPauseReason=nil
	roundResetting=false
	pointsCapped=false
	timerTpDone=false
	endRoundResetDone=false

	startBtn.BackgroundColor3=Color3.fromRGB(50,185,90)
	startBtn.Text="🎮 START"
	setStatus("FARM: STOPPED  |  ROLE: "..FARM_ROLE,Color3.fromRGB(255,125,125))
	notifyAction("Farm Stopped","All farm loops/startup cancelled",4)
end)
capMinus.MouseButton1Click:Connect(function()
	adjustEffectiveCap(-10000)
	capLbl.Text = hasOutsider() and ("🎯 Cap: "..getEffectiveCap()) or "🎯 Cap: OFF (Private)"
end)
capPlus.MouseButton1Click:Connect(function()
	adjustEffectiveCap(10000)
	capLbl.Text = hasOutsider() and ("🎯 Cap: "..getEffectiveCap()) or "🎯 Cap: OFF (Private)"
end)
renderBtn.MouseButton1Click:Connect(function()
	renderEnabled = not renderEnabled
	game:GetService("RunService"):Set3dRenderingEnabled(renderEnabled)
	renderBtn.Text = renderEnabled and "👁 Render: ON" or "👁 Render: OFF"
	renderBtn.BackgroundColor3 = renderEnabled and Color3.fromRGB(0,120,210) or Color3.fromRGB(170,35,35)
end)
closeBtn.MouseButton1Click:Connect(function() panel.Visible = false end)
destroyBtn.MouseButton1Click:Connect(function() farmRequested=false farmRunToken+=1 loopMain=false starting=false gui:Destroy() end)

-- Auto-start: listed accounts should enter RUNNING immediately.
task.spawn(function()
	task.wait(0.35)

	if not IS_FARMER then
		warn("[WWHub] Auto-start skipped: account is not listed")
		return
	end

	lastStartMode="AUTO"

	for attempt=1,3 do
		if not gui or not gui.Parent then return end
		if loopMain then break end

		-- If STOP was pressed after a previous attempt, do not re-arm.
		if attempt>1 and not farmRequested then break end

		autoStartAttempts=attempt
		warn("[WWHub] Auto-start attempt "..attempt.." | "..FARM_ROLE.." | @"..myName)
		startBtn.BackgroundColor3=Color3.fromRGB(210,145,35)
		startBtn.Text="⏳ AUTO START "..attempt

		local ok,err=pcall(function()
			startFarm("AUTO")
		end)
		if not ok then
			warn("[WWHub] Auto-start error: "..tostring(err))
		end

		task.wait(0.65)
		if loopMain then break end
	end

	if loopMain then
		startBtn.BackgroundColor3=Color3.fromRGB(40,190,100)
		startBtn.Text="⏸ RUNNING"
	else
		startBtn.BackgroundColor3=Color3.fromRGB(190,75,55)
		startBtn.Text="🎮 START"
		notifyAction(
			"Auto Start Failed",
			"@"..myName.." matched "..FARM_ROLE.." but farm flag could not start",
			8
		)
	end
end)

-- Status sync (now shows effective/dynamic cap when capped + gold progress)
task.spawn(function()
	while gui and gui.Parent do
		local timer=getTimerValue()
        local stats=LP:FindFirstChild("leaderstats")
        local pointObject=stats and stats:FindFirstChild("Points")
        local pointValue=nil
        if pointObject then pcall(function() pointValue=tonumber(pointObject.Value) end) end
        pointsLabel.Text="POINTS: "..(pointValue and tostring(pointValue) or "N/A")..(hasOutsider() and (" / "..tostring(getEffectiveCap())) or " | CAP OFF")
		local level=getLevel()
		local gold=getGold()
		local prestige=getPrestigeCount()
		local info=" | t="..tostring(timer)
		if IS_MAIN and smartMainCount>1 then
			info=info.." | "..tostring(smartServerText)
		end
		local gained,elapsed=getFarmProgress()
		local sign=gained>=0 and "+" or ""
		local hh=math.floor(elapsed/3600)
		local mm=math.floor((elapsed%3600)/60)
		progressLbl.Text=string.format("PROFIT %s%d GOLD  |  FARM %02d:%02d",sign,gained,hh,mm)
		lvValue.Text=tostring(level or "?")
		goldValue.Text="$"..tostring(gold)
		prestigeValue.Text=tostring(prestige)
		capLbl.Text=hasOutsider() and ("🎯 Cap: "..getEffectiveCap()) or "🎯 Cap: OFF (Private)"
		if starting then
			setStatus("FARM: STARTING  |  ROLE: "..FARM_ROLE.."  |  "..tostring(lastStartMode),Color3.fromRGB(255,200,50))
		elseif roundPaused then
			setStatus("FARM: PAUSED  |  "..tostring(roundPauseReason or "Paused")..info,Color3.fromRGB(255,100,100))
		elseif selectingTeam then
            setStatus("FARM: SELECTING TEAM"..info,Color3.fromRGB(255,200,50))
        elseif characterFixing then
            setStatus("FARM: CHECKING CHARACTER"..info,Color3.fromRGB(255,200,50))
        elseif timerTpDone then
			setStatus("FARM: SAFE ZONE  |  ROLE: "..FARM_ROLE..info,Color3.fromRGB(255,165,0))
		elseif pointsCapped and hasOutsider() then
			setStatus("FARM: POINT CAP  |  "..getPoints().."/"..getEffectiveCap()..info,Color3.fromRGB(255,215,0))
		elseif loopMain then
			setStatus("FARM: RUNNING  |  ROLE: "..FARM_ROLE.."  |  "..tostring(lastStartMode)..info,Color3.fromRGB(100,220,155))
			startBtn.BackgroundColor3=Color3.fromRGB(40,190,100)
			startBtn.Text="⏸ RUNNING"
		elseif not IS_FARMER then
			setStatus(
				"FARM: IDLE | UNLISTED @"..tostring(myName).." | MAIN LIST: "..tostring(#_G.main),
				Color3.fromRGB(255,120,120)
			)
		else
			setStatus("FARM: IDLE  |  ROLE: "..FARM_ROLE.."  |  AUTO READY",Color3.fromRGB(150,175,220))
		end
		task.wait(0.5)
	end
end)

-- ===== Farm Loops =====
task.spawn(function()
	makeBase()
	while gui.Parent do
		task.wait(0.25)
		local c = LP.Character
		if c and c.Parent and c ~= handledChar then afterCharLoaded(c) end
	end
end)

task.spawn(function()
	while gui.Parent do
		task.wait(0.03)
		if not loopMain then continue end

		if hasAnyTeamPad() and not roundPaused and not timerTpDone then
			local wrong,observed = isKnownWrongFarmCharacter()
			if wrong then
				if not characterFixing then
					task.spawn(function()
						ensureFarmCharacter("Round start | observed "..tostring(observed))
					end)
				end
				continue
			end
			if not selectingTeam and not characterFixing then task.spawn(selectTeam) end
			continue
		end

		if not selectingTeam and not starting and not roundPaused and not timerTpDone then
			local mcf = getMainCF()
			if not isNearCF(mcf, tpDist) then tpToCF(mcf) end
		end
	end
end)

-- Small periodic motion while remaining near the existing farm position.
-- No Anchored=true: keep physics and respawn/team selection functioning.
task.spawn(function()
    local nextMove=os.clock()+3+(LP.UserId%4)
    local nextJump=os.clock()+16+(LP.UserId%11)
    while gui and gui.Parent do
        task.wait(0.35)
        if loopMain and not starting and not selectingTeam and not roundPaused
            and not timerTpDone and not pointsCapped and not characterFixing then
            local hum=getHum()
            local hrp=getHRP()
            if hum and hrp and hum.Health>0 and isNearCF(getMainCF(),1.3) then
                if os.clock()>=nextMove then
                    local angle=(LP.UserId%17)*0.37+os.clock()*0.45
                    pcall(function() hum:Move(Vector3.new(math.cos(angle),0,math.sin(angle)),false) end)
                    task.wait(0.15)
                    pcall(function() hum:Move(Vector3.zero,false) end)
                    nextMove=os.clock()+6+(LP.UserId%5)
                end
                if os.clock()>=nextJump then
                    pcall(function() hum.Jump=true end)
                    nextJump=os.clock()+22+(LP.UserId%9)
                end
            end
        end
    end
end)

task.spawn(function()
	while gui.Parent do
		task.wait(0.2)
		if IS_MAIN and loopMain and not starting and not selectingTeam and not roundPaused and not pointsCapped and not timerTpDone and not characterFixing then
			local wrong = isKnownWrongFarmCharacter()
			if not wrong then fireBakugouQ() end
		end
	end
end)

task.spawn(function()
	local candidate = nil
	local candidateHits = 0
	while gui.Parent do
		if loopMain and not starting and not roundPaused and not selectingTeam and not hasAnyTeamPad() then
			local bm = getBlockedMode()
			if bm then
				if candidate == bm then
					candidateHits += 1
				else
					candidate = bm
					candidateHits = 1
				end
				if candidateHits >= 3 then
					notifyAction("Mode Check","Confirmed "..bm.." 3x -> safety reset enabled",5)
					pauseFarm(bm)
					candidate = nil
					candidateHits = 0
				end
			else
				candidate = nil
				candidateHits = 0
			end
			task.wait(0.5)
		else
			candidate = nil
			candidateHits = 0
			task.wait(1)
		end
	end
end)

task.spawn(function()
	while gui.Parent do task.wait(30) if loopMain and not roundPaused then sendWebhook(FARM_ROLE.." Farm Report") end end
end)

task.spawn(function()
	while gui and gui.Parent do task.wait(60) collectgarbage("collect") end
end)
