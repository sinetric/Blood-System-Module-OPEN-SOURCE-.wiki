# BLOOD/GORE SYSTEM | DOCUMENTATION | VERSION 1.0 (NEW RELEASE)

This wiki page will guide you on how you could use this system to its fullest potential, and how you could set it up yourself.

## Contents:



### SETUP:

If you haven't downloaded the [module](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/blob/main/Setup_BGSM_v.1.0.rbxm) already, go ahead and download it first. 

You should download the [test place](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/blob/main/BGS_DEMO%20Test%20Place%20v.1.0.rbxl) if you want to demonstrate the system (or you could play it [here](https://www.roblox.com/games/6992430398/Blood-System-Demonstration-OPEN-SOURCE)), I've also provided a short tutorial/info regarding the [module](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/blob/main/Setup_BGSM_v.1.0.rbxm) inside the PartsFolder Handler script.


Now, when you have successfully imported the .rbxm file into the game, this should pop up in your workspace:

![Setup Folder](https://i.gyazo.com/43ff230055c45857805bed403d638de0.png)

Put each models into their respective services, then ungroup them. It should look like this:

![Assets on their respective services](https://i.gyazo.com/195f533995098b5c6f449970b3e9ddcd.png)

Boom! You're pretty much done! Next step:




### DOCUMENTATION


**BLOOD/GORE SECTION**

* Decapitation

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:Decapitate(CharacterHead, CharacterHumanoid, true) --// ARGS: module:Decapitate(CharacterHead [ Instance, BasePart ], CharacterHumanoid [ Instance, Humanoid ] , true [ Boolean ])
```

These lines of code do not emit blood effects, however, we can simply add another line of code to make it look much more spicy.

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:Decapitate(CharacterHead, CharacterHumanoid, true) --// ARGS: module:Decapitate(CharacterHead [ Instance, BasePart ], CharacterHumanoid [ Instance, Humanoid ] , true [ Boolean ])

module:DropBlood(CharacterHead, 3) --// ARGS: module:DropBlood(CharacterHead [ Instance, BasePart] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterHead" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)
```

Currently, these lines of code does emit blood effects and does decapitate the target, but we want more! Lets say we want to add an effect in which the head will constantly emit smaller blood effects per every certain amount of time, we can simply implement this!

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:Decapitate(CharacterHead, CharacterHumanoid, true) --// ARGS: module:Decapitate(CharacterHead [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ] , true [ Boolean ])

module:DropBlood(CharacterHead, 3) --// ARGS: module:DropBlood(CharacterHead [ Instance, BasePart | Blood Part Source ] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterHead" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)

module:DropSmallBloodInterval(1, 3, CharacterHead, 0.3, 50) --// ARGS: module:DropSmallBloodInterval(min [ Number Value | Minimum amount of blood parts emitted ], [ Number Value | Maximum amount of blood parts emitted ], CharacterHead [ Instance, BasePart | Blood Part Source] , 0.3 [ Number Value | | Amount of time before the next blood part emission ], 50 [ Number Value | | Amount of time blood parts will be emitted ])
```

Don't want to decapitate? Want to cut the limbs off of targets instead? No worries, we've got a method that does just that!

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:RemoveLimb(CharacterLimb, CharacterHumanoid) --// ARGS: module:RemoveLimb(CharacterLimb [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ])

module:DropBlood(CharacterLimb, 3) --// ARGS: module:DropBlood(CharacterLimb [ Instance, BasePart | Blood Part Source ] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterLimb" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)

module:DropSmallBloodInterval(1, 3, CharacterLimb, 0.3, 50) --// ARGS: module:DropSmallBloodInterval(min [ Number Value | Minimum amount of blood parts emitted ], [ Number Value | Maximum amount of blood parts emitted ], CharacterLimb [ Instance, BasePart | Blood Part Source] , 0.3 [ Number Value | | Amount of time before the next blood part emission ], 50 [ Number Value | | Amount of time blood parts will be emitted ])
```

Additional notes for the M:RemoveLimb() function: For R15 characters, please specify the first argument (CharacterLimb) as the Upper Part of the limb, ex: "LeftUpperArm" or "RightUpperArm". Also, you cannot cut legs off (applies to all rigtype) as of version 1.0 (i'm planning to add this in the upcoming versions of the system)




## Full Documentation:

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:Decapitate(CharacterHead, CharacterHumanoid, true) --// ARGS: module:Decapitate(CharacterHead [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ] , true [ Boolean ])

module:DropBlood(CharacterBodyPart, 3) --// ARGS: module:DropBlood(CharacterBodyPart [ Instance, BasePart | Blood Part Source ] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterBodyPart" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)

module:DropSmallBloodInterval(1, 3, CharacterBodyPart, 0.3, 50) --// ARGS: module:DropSmallBloodInterval(min [ Number Value | Minimum amount of blood parts emitted ], [ Number Value | Maximum amount of blood parts emitted ], CharacterBodyPart [ Instance, BasePart | Blood Part Source] , 0.3 [ Number Value | | Amount of time before the next blood part emission ], 50 [ Number Value | | Amount of time blood parts will be emitted ])

module:RemoveLimb(CharacterLimb, CharacterHumanoid) --// ARGS: module:RemoveLimb(CharacterLimb [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ])

module:DropSmallBlood(1, 3, CharacterBodyPart) --// ARGS: module:DropSmallBlood(1 [ Number Value | Minimum value of blood parts,], 3 [ Number Value | Maximum value of blood parts ], CharacterBodyPart [ Instance, BasePart | Blood Part Source ])

module:Bleed(3, CharacterHumanoid, 5) --// ARGS: module:Bleed(3 [ Number Value | Tier (1 - 3), CharacterHumanoid [ Instance, Humanoid ], 5 [ Amount of times the player will be damaged ]) | Bleeding deals damage to the character humanoid, the expected damage could be calculated with this formula ((Tier * Rate) * Times)
```

Currently, these are the only things you could do with the module, any suggestions are appreciated (contact my main: Mememoxzine#9290)

## Configuration



## Abiding Roblox ToS

