# Guide for making UpGun mods (for Claude, Codex or any other AI, and for people)

You are helping someone make their own mod for the game **UpGun** (Steam). It is loaded by the launcher "UpGun Mods". Read all of this before writing code.

## The setup
- UpGun is made with **Unreal Engine 4.26.2** (Windows, DirectX 11). Mods are written in **Lua 5.4** and run by **UE4SS v4** (an experimental build).
- The mod you work on is in `UpGun\UpGun Mods\mods\MyMod1`. All mods of this person are in `UpGun\UpGun Mods\mods`. Only change files in the folder of this mod.
- Testing: save the files, close UpGun, then press PLAY in the launcher. The launcher copies the mod into the game at every start. Mods do not reload while the game runs.
- What the mod prints, and every error, is in `UpGun\UpGun\Binaries\Win64\ue4ss\UE4SS.log`. After a test, read the lines with the mod's name and lines with "Error".

## What a mod looks like
```
MyMod/
  mod.txt              name=, about=, author=, version=   (one per line; the launcher shows them)
  Scripts/main.lua     starts when the game starts
  Scripts/other.lua    more files: local other = require("other")
```
Allowed files: .lua .txt .md .json .ini .csv .cfg .toml .xml .png .jpg .ogg .wav .pak. Programs (.exe, .dll, .bat ...) are refused by the launcher.
A mod can also be just a `.pak` made with Unreal Engine 4.26 (new models, sounds, materials). Unreal Engine 5 files do not work in UpGun. One .pak must be smaller than UpGun's own (about 766 MB), otherwise the game crashes at the start. The launcher adds the signature file by itself.

## A pattern that works
```lua
local function valid(o) return o and o:IsValid() end
local function me()
  local engine = FindFirstOf("GameEngine")
  local all = valid(engine) and valid(engine.GameInstance) and engine.GameInstance.LocalPlayers or {}
  local pc = #all > 0 and valid(all[1]) and all[1].PlayerController or nil      -- the first one is you; with the Bots mod there are more
  return valid(pc) and pc or nil
end
LoopInGameThreadAfterFrames(1, function()      -- every frame
  local ok, why = pcall(function()
    local pc = me()
    if not pc then return end
    -- your code
  end)
  if not ok then print("[MyMod] ERROR " .. tostring(why) .. "\n") end
end)
```
Useful:
- Key: `pc:WasInputKeyJustPressed({ KeyName = FName("F6") })`. Key names are Unreal's: One, Two, F6, ThumbMouseButton, LeftShift ...
- Later: `ExecuteInGameThreadWithDelay(1000, function() ... end)`. Repeating: `LoopInGameThreadWithDelay(250, function() ... end)`.
- Your character: `pc.Pawn`; walking: `pc.Pawn.CharacterMovement`; place: `pc.Pawn:K2_GetActorLocation()`; teleport: `pc.Pawn:K2_SetActorLocation({X=,Y=,Z=}, false, {}, true)`; push: `pc.Pawn:LaunchCharacter({X=,Y=,Z=}, true, true)`.
- Everybody: `pc:GetWorld().GameState.PlayerArray:ForEach(function(_, e) local ps = e:get() ... end)`. Characters in a match: `FindAllOf("UpGunBaseCharacter")` (skip dead ones: `bIsDead`).
- Are you the host? `valid(pc:GetWorld().AuthorityGameMode)`. Only the host can change things for others: places, damage, rules. Everyone else only changes what they see themselves.
- Library functions: `StaticFindObject("/Script/Engine.Default__KismetSystemLibrary")`, `...Default__GameplayStatics`, `...Default__KismetMathLibrary`.
- Console settings: `KismetSystemLibrary:ExecuteConsoleCommand(pc, "r.Fog 0", pc)`.
- Text on the screen: build a `UserWidget` with `StaticConstructObject(StaticFindObject("/Script/UMG.UserWidget"), pc)`, give it a `WidgetTree` with a root widget, then `AddToViewport(10)`.

## Things that crash UpGun. Do not do them
- `LoopAsync`, `ExecuteWithDelay` and `RegisterKeyBind`: they run outside of the game's thread. Use the functions with `InGameThread` in their name.
- Keeping objects for later without asking `IsValid()` again. Players, characters and actors disappear at every death and every map change. Look them up fresh, and never touch them after a map change (`RegisterLoadMapPreHook` tells you when).
- `Font`, `Brush` and other structs taken from one object and kept.
- Creating a lobby from Lua. Raising the world's KillZ.
- Drawing instanced meshes in the same frame they are created in.
- Writing Health or Shield directly on UpGun's attributes: the game loses track of who is alive.
- Whole numbers where Unreal wants decimals can overflow: write `1500.0`.

## Rules
- Private matches with friends only. Everybody in the match should know about the mod. Do not make aimbots, wallhacks or anything that gives a hidden advantage, and nothing that works in public matches or in someone else's game against their will.
- If a mod changes the match for everyone, all players need the same mod and version. If it only changes your own picture or sounds, nobody else needs it.
- No downloads, no programs, no reading of files outside of the mod's own folder.

## How to work
1. Ask what the mod should do if it is not clear, then make the smallest version that works.
2. Test it, read the log, fix it, and only then add more.
3. Fill in `mod.txt`, so the launcher shows a good name and one sentence about it.
4. To share it: MODS page, MAKE A MODPACK, and send the file. Friends add it with ADD A MOD.
