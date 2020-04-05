### 1. Restarting the Script can cause Problems
* It has been noted that Restarting this Script in-game can cause certain things in this script to break. No known fix for this.

### 2. When going into the Circle nothing pops up or its not working correctly
* Make sure that you load the scripts in the Correct order. This Script should be started after any Vehicle Shop & Property Script.

### 3. How to create a vehicle_names.lua & Vehicle Names showing up as NULL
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

### 4. Saying You don't own any Vehicles / Can't pull Vehicles out of Garage or Impound.
(Says i don't Own any Vehicles)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/blob/master/README.md)
* [Take a look at the Vehicle Shop Fix](https://github.com/HumanTree92/esx_advancedgarage/blob/master/esx_vehicleshop_fix.sql)
* If you are using this with esx_vehicleshop you **MUST** do one of the following:
  * A. Delete your owned_vehicle table & upload my [esx_vehicleshop_fix.sql](https://github.com/HumanTree92/esx_advancedgarage/blob/master/esx_vehicleshop_fix.sql)
  * B. Edit your owned_vehicles table by editing column `job` to NOT NULL & DEFAULT to `As Defined:` `civ`
* Here is my owned_vehicles table if you want to compare.
  * ![](https://i.imgur.com/SK8lgCe.png)

### 5. Not able to Store Vehicles. 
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

### 6. Error ShowHelpNotification
(Another weird one that works for me but not for some others)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/3)
* Some people have problems with ESX.ShowHelpNotification(CurrentActionMsg)
* You can either Comment out that line or Replace that line with the fix below
```lua
                        SetTextComponentFormat('STRING')
			AddTextComponentString(CurrentActionMsg)
			DisplayHelpTextFromStringLabel(0, 0, 1, -1)
```

### 7. Getting this to work with `esx_property`
* Go to server/main.lua of `esx_property`
* Do the Following: 
Under
```lua
TriggerClientEvent('esx_property:setPropertyOwned', xPlayer.source, name, true, rented)
```
ADD
```lua
xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')
```
& Under
```lua
xPlayer.triggerEvent('esx_property:setPropertyOwned', name, false)
```
ADD
```lua
xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')
```
