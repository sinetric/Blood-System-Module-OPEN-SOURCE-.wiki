# BLOOD SYSTEM | DOCUMENTATION | VERSION 1.0 (NEW RELEASE)

This wiki page will guide you on how you could use this system to its fullest potential, and how you could set it up yourself.

## Contents:

* [Setup](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/wiki/Home/_edit#setup)
* [Documentation](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/wiki/Home/_edit#documentation)
* [Configuration](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/wiki/Home/_edit#configuration)
* [Roblox Terms Of Service](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/wiki/Home/_edit#abiding-roblox-tos)


### SETUP:

If you haven't downloaded the [module](https://github.com/sinetric/Blood-Gore-System-Module-OPEN-SOURCE-/blob/main/Setup_BGSM_v.1.0.rbxm) already, go ahead and download it first. 

If you want to, you could open the [demo place](https://www.roblox.com/games/6992430398/Blood-System-Demonstration-OPEN-SOURCE) in studio and look at the scripts, I've also provided a short tutorial/info inside a script inside the [demo place](https://www.roblox.com/games/6992430398/Blood-System-Demonstration-OPEN-SOURCE) called "Handler" located in the Folder named "PartsFolder" stored within the workspace.


Now, when you have successfully imported the .rbxm file into the game, this should pop up in your workspace:

![Setup Folder](https://i.gyazo.com/18c48b26035d4d177865d991bc54398e.png)

Put each models into their respective services, then ungroup them. It should look like this:

![Assets on their respective services](https://i.gyazo.com/f1d8d40de7d7da326935d4f970fca2b8.png)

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

[Preview | Decapitation & Blood Emit](https://i.gyazo.com/92cc6839fd72f0e59daaa451b9d155d4.mp4)

Currently, these lines of code does emit blood effects and does decapitate the target, but we want more! Lets say we want to add an effect in which the head will constantly emit smaller blood effects per every certain amount of time, we can simply implement this!

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:Decapitate(CharacterHead, CharacterHumanoid, true) --// ARGS: module:Decapitate(CharacterHead [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ] , true [ Boolean ])

module:DropBlood(CharacterHead, 3) --// ARGS: module:DropBlood(CharacterHead [ Instance, BasePart | Blood Part Source ] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterHead" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)

module:DropSmallBloodInterval(1, 3, CharacterHead, 0.3, 50) --// ARGS: module:DropSmallBloodInterval(min [ Number Value | Minimum amount of blood parts emitted ], [ Number Value | Maximum amount of blood parts emitted ], CharacterHead [ Instance, BasePart | Blood Part Source] , 0.3 [ Number Value | | Amount of time before the next blood part emission ], 50 [ Number Value | | Amount of time blood parts will be emitted ])
```

[Preview | Decapitation, Blood Emit & Constant blood emission](https://i.gyazo.com/9cbd54c9aeef61f926174d156ef0a7dd.mp4)

Don't want to decapitate? Want to cut the limbs off of targets instead? No worries, we've got a method that does just that!

```lua
local module = require(game:GetService("ReplicatedStorage").GMV1.BleedSystem)

module:RemoveLimb(CharacterLimb, CharacterHumanoid) --// ARGS: module:RemoveLimb(CharacterLimb [ Instance, BasePart | Blood Part Source ], CharacterHumanoid [ Instance, Humanoid ])

module:DropBlood(CharacterLimb, 3) --// ARGS: module:DropBlood(CharacterLimb [ Instance, BasePart | Blood Part Source ] , 3 [ Number Value, Blood Drop Severity)  Basically, the first argument "CharacterLimb" will be the source of a Raycast that will go downwards, when this raycast hits a part, it will  emit a blood particle on the surface (currently does not follow the Raycast Normal)

module:DropSmallBloodInterval(1, 3, CharacterLimb, 0.3, 50) --// ARGS: module:DropSmallBloodInterval(min [ Number Value | Minimum amount of blood parts emitted ], [ Number Value | Maximum amount of blood parts emitted ], CharacterLimb [ Instance, BasePart | Blood Part Source] , 0.3 [ Number Value | | Amount of time before the next blood part emission ], 50 [ Number Value | | Amount of time blood parts will be emitted ])
```

[Preview | Limb removal, Blood Emit & Constant blood emission](https://i.gyazo.com/99b74dd7df26970b46865abf68125eaf.mp4)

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

To configure the module, you must open this module script first:

![Config Module](https://i.gyazo.com/52cd82afef5a183e25ec4768f5209b9f.png)

After that, you will see a dictionary full of configurations

![Configurable variables](https://i.gyazo.com/ef28d61c94e8a1a6cc183b10e8fbbbfb.png)

Here are the explain version of each configurations (as of v.1.0):

```lua
module.Config = {
	Bleeding = {
		Rate = 3, -- Bleed Damage Multiplier
		Interval = 2, -- Time before the next damage
	},
	Blood = {
		BloodDropRate = 1, -- Blood Part Emission Rate
		BloodPartMultiplier = 1.25, -- Blood Part Emission Multiplier
		StayDuration = 120, -- How long the blood part stays
		FlowSpeed = 3, -- How fast the blood flows
		BloodCap = 750, -- The maximum amount of blood
	},
	Message = {
		ModuleVersion = "v.1",
		ErrorMessage = "(Game Mechanics v.1 | Developed by Mememoxzine)"
	},
	DefaultConfig = { -- Self-Explanatory
		R6 = {
			RightArmCFR = {
				Offset = CFrame.new(-0.47, 0.5, 0),
				Rad = math.rad(-90),
			},
			LeftArmCFR = {
				Offset = CFrame.new(0.47, 0.5, 0),
				Rad = math.rad(90),
			},
			HeadCFR = {
				Offset = CFrame.new(0, 1, 0)
			}
		},
		R15 = {
			RightUpperArmCFR = {
				Offset = CFrame.new(-0.47, 0.4, 0),
				Rad = math.rad(-90),
			},
			LeftUpperArmCFR = {
				Offset = CFrame.new(0.47, 0.4, 0),
				Rad = math.rad(90),
			},
			HeadCFR = {
				Offset = CFrame.new(0, 0.9, 0)
			}
		}
	}
}
```

## Abiding Roblox ToS

To abide with the Roblox Terms Of Service, I've discussed in devforum on how I would try to make this system as appropriate as possible, me and my friend AstralNetwork have decided it's best to have these things in mind:
* Blood Toggle On/Off Feature
* This system should not be used on Xbox supported games
* Limited amount of blood generated, implementation of blood amount cap.

I have implemented a feature in which the player can toggle whether they should display blood or not, here's how the logic works:

```lua
-- Server-Side

function NewBlood(bloodPart)
  event:FireAllClients(bloodPart) -- The event is fired to all clients on the server
end

NewBlood(blood)

-- Client-Side

local bloodIsOn = false

event.OnClientEvent:Connect(function(part)
  if bloodIsOn == false then -- Checks whether the player has the option "bloodIsOn" set to false
    part:Destroy() -- If it's set to false, the blood part will then be deleted on the client
  end
end)
```

This current method I'm using works flawlessly, you could do something like this (same method, .etc) in order to abide by the Roblox ToS.

I advise you to not increase the blood cap beyond 750, the blood cap should really depend on the average amount of active players in the server. Don't set the cap to below or around 100-200 though, the blood cap is the maximum amount of blood parts generated, not blood parts displayed to each player. I also advise you to not remove this "blood toggle on/off" feature, as this is a core feature to the system.

I also do not recommend modifying the module by increasing the "goriness" (making internal organs splat out, brains explode, intestines hanging out of the body, exposed ribs, etc.), it isn't my necessarily my fault if your game/project was moderated/deleted due to intense modifications.

### Future of Blood/Gore System

I'm planning to improve the backend-side of the module, starting to organize the codes and improve the performance. Here are my current plans for **v.1.1**:

* Improvise module performance
* Debug mode for developers
* :RemoveLimb() ability to remove legs
* More configuration


### Conclusion

Thanks for using my system, I hope you have a very nice day/night, good luck on your future projects!