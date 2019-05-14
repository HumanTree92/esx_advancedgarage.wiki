## Restarting the Script can cause Problems
* It has been noted that Restarting this Script in-game can cause certain things in this script to break. No known fix for this.

## When going into the Circle nothing pops up or its not working correctly
* Make sure that you load the scripts in the Correct order. This Script should be started after esx_vehicleshop.

## How to create a vehicle_names.lua
* [Check this out](https://forum.fivem.net/t/can-someone-clarify-vehicle-names-lua-hash-question-for-me/161968/13)
* [Search FiveM](https://forum.fivem.net/search?q=vehicle_names.lua)

## Vehicle Names showing up as NULL
* Setup the vehicle_names.lua or set Config.UseVehicleNamesLua to false

## Storing vehicles in Garage but can't pull Vehicles out of Garage or Impound. 
(Says i don't Own any Vehicles)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/8)
* [Take a look at the Vehicle Shop Fix](https://github.com/HumanTree92/esx_advancedgarage/blob/master/vehicleshop_fix.sql)

## Not able to Store Vehicles. 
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

## Error ShowHelpNotification
(Another weird one that works for me but not for some others)
* [Noted Here](https://github.com/HumanTree92/esx_advancedgarage/issues/3)
* Some people have problems with ESX.ShowHelpNotification(CurrentActionMsg)
* You can either Comment out that line or Replace that line with the fix below
```lua
                        SetTextComponentFormat('STRING')
			AddTextComponentString(CurrentActionMsg)
			DisplayHelpTextFromStringLabel(0, 0, 1, -1)
```