### 1. Restarting the Script can cause Problems
* It has been noted that Restarting this Script in-game can cause certain things in this script to break. No known fix for this.

### 2. When going into the Circle nothing pops up or its not working correctly
* Make sure that you load the scripts in the Correct order. This Script should be started after any Vehicle Shop & Property Script.

### 3. How to create a vehicle_names.lua
(There are Multiple ways to set this up but i have it setup like this)
* Step 1. Create a new file in your Addon Vehicles Folder called `vehicle_names.lua` 
  * ![](https://i.imgur.com/0jGRSnp.png)
* Step 2. Add the following code to that `vehicle_names.lua` 
```lua
function AddTextEntry(key, value)
	Citizen.InvokeNative(GetHashKey("ADD_TEXT_ENTRY"), key, value)
end

Citizen.CreateThread(function()
	--Example: AddTextEntry('16charger', '2016 Dodge Charger')
	AddTextEntry('SPAWNNAME', 'VEHICLENAME')
end)
```
* Step 3. Change SPAWNNAME to the Spawn Name of the Vehicle & Change VEHICLENAME to Whatever you want. Use the Example above for help
* Step 4. In the `fxmanifest.lua` add `client_script 'vehicle_names.lua'`
* If you have anymore problems please check here
  * [Search FiveM](https://forum.fivem.net/search?q=vehicle_names.lua)

### 4. Vehicle Names showing up as NULL
* Setup the vehicle_names.lua or set Config.UseVehicleNamesLua to false

### 5. Storing vehicles in Garage but can't pull Vehicles out of Garage or Impound. 
(Says i don't Own any Vehicles)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/8)
* [Take a look at the Vehicle Shop Fix](https://github.com/HumanTree92/esx_advancedgarage/blob/master/esx_vehicleshop_fix.sql)
* Here is my owned_vehicles table if you want to compare.
  * ![](https://i.imgur.com/SK8lgCe.png)

### 6. Not able to Store Vehicles. 
(This is a weird one as this doesn't work for me but works for some others)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/7)
* Go into server/main.lua & change
* Delete or Comment out lines 6-18
* Add the code below.
```lua
AddEventHandler('onMySQLReady', function()
	MySQL.Sync.execute("UPDATE owned_vehicles SET stored=true WHERE stored=false", {})
end)
```

### 7. Error ShowHelpNotification
(Another weird one that works for me but not for some others)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/3)
* Some people have problems with ESX.ShowHelpNotification(CurrentActionMsg)
* You can either Comment out that line or Replace that line with the fix below
```lua
                        SetTextComponentFormat('STRING')
			AddTextComponentString(CurrentActionMsg)
			DisplayHelpTextFromStringLabel(0, 0, 1, -1)
```

### 8. Vehicles coming out Broken/Damaged
(Should have been fixed in an previous update: [Here](https://github.com/HumanTree92/esx_advancedgarage/commit/6b5a8ce46b7ce7599c00453f1034dc7f9890e971) )
* Go to es_extended/client/functions.lua
* Do the following (Lines 735-741)
```lua
	if props.bodyHealth ~= nil then
		--SetVehicleBodyHealth(vehicle, props.bodyHealth + 0.0)
	end

	if props.engineHealth ~= nil then
		--SetVehicleEngineHealth(vehicle, props.engineHealth + 0.0)
	end
```
or you can revert the changes by doing (Lines 646-647)
```lua
		health            = GetEntityHealth(vehicle),
		--bodyHealth        = ESX.Math.Round(GetVehicleBodyHealth(vehicle), 1),
		--engineHealth      = ESX.Math.Round(GetVehicleEngineHealth(vehicle), 1),
```
&
```lua
	if props.health ~= nil then
		SetEntityHealth(vehicle, props.health)
	end

	--if props.bodyHealth ~= nil then
		--SetVehicleBodyHealth(vehicle, props.bodyHealth + 0.0)
	--end

	--if props.engineHealth ~= nil then
		--SetVehicleEngineHealth(vehicle, props.engineHealth + 0.0)
	--end
```