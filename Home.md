# General
All entities which have "flag" options should be able to parse flag with "," to separate flags and "!" to invert flag after it. If that doesn't work, please report that to me. Example of flags field: "mustBe,!mustBeDisabled,alsoThis"

All entities which have some "color" options should support alpha, and there should be color picker in loenn. If some entity doesn't support alpha or there is no color picker, please report that to me.

# Sequence

Each time current sequence color (of sequence group 0) changes it sets flag `DzhakeHelper_Sequence_N` where `N` is current color starting from 0.  (kept for backwards compability)  
Same also applies for all groups, but with a bit different flag: `DzhakeHelper_Sequence_G{Group}_{N}` where `{Group}` is the sequence group and `{N}` is current color in that group.  
You can set that flag yourself, to set current sequence color (may not work correctly, please report any issues with this).  
Current sequence color here will refer to "color of currently active sequence blocks".  
Current sequence color is cycled means that active color will be color after current one (looped). E.g.: 0 > 1 > 2 > 3 > 0 > 1.  

## Entities

### Sequence Block Controller (AKA Sequence Block Manager)
Must be placed in each room with any sequence stuff.

### Sequence Block
Like cassette block, but which color in now active is changed by Sequence Block Controller.

### Sequence Refill
When player dashes after collecting Sequence Refill, current sequence color is cycled.

### Sequence Touch Switch
When all touch switches from same group are activated, current sequence color is cycled.

### Sequence Switch Block
Like Vortex Helper's Color Switch, but for sequence blocks.

### Sequence <anything>
Usually means some entity which activates/deactivates with sequence blocks. Text above is guaranteed to include all *entities* which change current sequence color.


## Triggers

### Cycle Sequence Blocks Trigger
After touching, Sequence Block Controller cycles active color.

### Set Sequence Block Trigger
After touching, Sequence Block Controller sets active color to the chosen one (in entity's options).

# Entities

### Freeze Refill
Like refill but it doesn't refill dash or stamina, just gives freeze frames (you can change freeze time in freeze refill's settings)

### Custom Decal
Like decal. But custom. Includes options for custom color, rotation, flags, being hi-res, and in theory supports decal registry.
When HD/hi-res, it's always rendered above all other entities (depth only affects other custom hi-res decals).

### Void Lift
Inspired by Rogue Legacy 2, suggestion by Summi(tBadeline).  
When player dashes from any of the chosen directions, and touches void lift, madeline loses all her X speed, her Y speed sets to the chosen New Speed.

### Elephant Walk Controller
Makes Madeline walk like elephant from elephant games by jmtb02 (e.g. The Elephant Collection).
Showcase video: https://discord.com/channels/403698615446536203/908809001834274887/1285608386578354287 (the values are way too high there, you can set the angle/range and angle change speed in entity's options)

# Triggers

### Timed Kill Trigger

Kills player after some time (customizable) while player is in trigger.

# Lua

## How to use

`local dzhake = require("#Celeste.Mod.DzhakeHelper.Utils").Lua`
Creates local variable `dzhake`, refering to static C# class `Celeste.Mod.DzhakeHelper.Utils.Lua`. You can find it [here](https://github.com/Dzhake/DzhakeHelper/blob/main/Utils/Lua.cs)

## What it can do

### Break the universe

`GetPrivateMember(object obj, string name)` - Get member of an object. Member is a nerd word for "property of something". Everything you access with a single dot in lua is a member. E.g.: `Player` has private member "Dashes". You can't get it with `player.Dashes`, but you can with `dzhake.GetPrivateMember(player, "Dashes")`.

`SetPrivateMember(object obj, string name, object newValue)` - Like `GetPrivateMember()` but sets value instead.

`CallMethod(object obj, string name, LuaTable args)` - Read above. Method is cool word for "function". Like, you can't call `player.StartDash()` but you can do `dzhake.CallMethod(player, "StartDash")`. Don't use `args` if method doesn't need them. Args should look like `{"first arg", 2}.

(seriously just use c#)

### Variables

`StoreVariable(object obj, string name)` - Store variable in `Session`. This means that it'll reset if chapter restarts, but won't reset if player Save&Quits.

`GetStoredVariable(string name)` - Get varibled stored via `StoreVariable()`.

`RemoveStoredVariable(string name)` - Remove variable from stored variables.


There's also some undocumented stuff, i suggest to not use it. It was created by request for a specific person.