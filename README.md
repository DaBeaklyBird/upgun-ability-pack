# UpGun Mods

A **mod loader** for UpGun, with the **Ability Pack** as the recommended modpack.

54 new abilities, **five new maps**, the "Swap picks" mutator and **Ultra graphics** for **private** UpGun matches with friends. The new abilities show up as cards in the normal "Choose a skill" screen.

![Pirate ships, toy room, skyline and moon base](maps.png)

## Install
1. Download [UpGunMods.exe](../../releases/latest/download/UpGunMods.exe).
2. Open it and press **INSTALL** (or **Only the loader**, if you just want your own mods). Windows may say it doesn't know the app: click **More info**, then **Run anyway**.
3. From then on, start the game with the **UpGun Mods** icon on your desktop. It gets new versions by itself.

**Still opening an old launcher from Downloads?** Press PLAY once. After that, the same file is the new launcher.

Starting UpGun from Steam gives you the normal game without mods, so use that for public matches.

**Launcher gone, or blocked by Windows Defender?** Since December 25, 2026 Defender guesses that the launcher of versions 4 to 6 is a virus ("Bearfoos.A!ml"). That is a false alarm. The new launcher that came with version 7 is not flagged: download it above and open it. It puts itself and the icon back, your mods and keys stay.

## The launcher
![The launcher](launcher.jpg)

- **Play**: one slider for how it looks (Normal, Smooth, Ultra, Cinematic) and a big button. "Only graphics, no mods" starts the normal UpGun, just prettier.
- **Mods**: your own mods next to the Ability Pack, each with its own switch.
- **Friends**: your Steam friends, who is in UpGun, and a **JOIN** button. You can also type a lobby code. It only reads your friends list from the Steam that runs on your PC. Nothing is sent anywhere, and no password is needed.
- **Graphics**: Cinematic, DLSS, DLSS 5 and frame generation, with a line you can drag to compare. Big downloads continue where they stopped.
- **Maps** and **Abilities**: pictures of everything, and a key for each of the 54 abilities.
- **Stats**: how long you played, your FPS on every map, and what you use. It stays on your computer. **COPY STATS** lets you show it to somebody.
- **Settings** (the little wheel): repair, reset your keys, start without mods, or remove everything.

**Joining a friend**: your friend must be in a lobby. Press **JOIN**, and UpGun starts and brings you there. If it is already open, go to its main menu.

## Your own mods
![The Mods page](mods.jpg)

*The three mods under "Your own mods" are only examples.*

- **Add one**: drop a `.zip`, a `.pak` or a modpack on the launcher, or press **ADD A MOD**. Switch each one on or off, then press **PLAY WITH MODS**.
- **Modpacks**: **MAKE A MODPACK** puts every mod that is switched on into one `.upgunpack` file. Friends drop it on their launcher and have the same mods.
- **Without the Ability Pack**: switch it off on the same page, and only your own mods start.
- **Make one with AI**: press **NEW MOD**. You get a small mod that already works (F6 makes you jump) with a guide in its folder. Open that folder with Claude or Codex and say what you want. Or press **COPY GUIDE FOR AI** and paste it into any AI chat. The same text is in [GUIDE.md](GUIDE.md).
- Mods can be Lua scripts for UE4SS (`Scripts/main.lua`) or `.pak` files made with Unreal Engine 4.26. The launcher refuses programs like `.exe` and `.dll`. **A mod is still code that runs on your PC, so only add mods from people you trust.**
- For private matches only. If a mod changes the match, everybody in it should have it.

## Play
- Everyone in the match needs the mod. Versions 18 and newer work together. The launcher gets the newest one every time you open it, so just start UpGun again if you played while an update came out. If someone doesn't have it, you only get normal cards.
- Every ability you pick gets its own key by itself, shown at the bottom of the screen. Press **F2** to change them: click an ability, then press any key or mouse button. Your choices are remembered.
- When you die, all your abilities are ready again.
- Swap picks: the host ticks it under Mutators in the lobby. You choose the other player's skill and they choose yours.

## Maps
The host picks them in the lobby under Arenas, at the end of the list. If someone doesn't have this version, you play the Airsoft map instead.
- **747**: the cabin, the hold, the wings and the roof of a plane in the air. Don't fall off.
- **Pirate ships**: two ships side by side, with gun decks, crow's nests, planks and a rope bridge between the masts.
- **Toy room**: you are as small as a toy. Climb the bookcase, the desk and the dollhouse, or run the race track along the wall.
- **Skyline**: three skyscrapers at night, joined by bridges and a crane: an office, a building site and a hotel with a pool and a club.
- **Moon base**: low gravity, so you jump high and far. Domes, a rocket, a crashed UFO and caves under a deep crack.

## Ultra graphics
![Normal on the left, Ultra on the right](ultra.jpg)

Real grass, sky, water, light and shadows on every map, day and night. Move the **Graphics** slider in the launcher, or press **F2** in the game. If you want nothing but the look, use **Only graphics, no mods**.
- It only changes your own picture. Your friends don't need to use it.
- It needs a good graphics card: an RTX 5060 Ti makes about 110 frames per second at 2560x1440, instead of about 330. If your game gets too slow, Ultra makes itself simpler.
- After switching it off in the game, UpGun's own graphics options may need a restart before changes count.

## Smooth graphics
For an RTX 3050 and similar cards: the new sky, light, water and grass in their lightest form, with DLSS in a light version. On an RTX 5060 Ti at 1440p it cost about 7% of the FPS on the farm map (360 without, 334 with). It has not been tried on a real RTX 3050 yet. When there is a lot of room, it gets prettier by itself.

## Cinematic graphics
![Ultra on the left, Cinematic on the right](cinematic.jpg)

A different looking game. Every map gets its own real surfaces: brick, planks, concrete, plaster, rusty steel, tiles and stone, all scanned from real ones. On top of Ultra there are also
- trees, bushes and lawns with real leaves and grass, a photo-like sky with clouds, a sun that glows, stars and the Milky Way at night,
- flocks of birds, butterflies and drifting leaves, and dirt that flies up when somebody runs,
- ray-traced light and reflections, sun rays, round shapes instead of blocky ones, steel robots and guns.

It is an extra download (about 0.8 GB) on the **Graphics** page of the launcher and needs a very strong graphics card.
- **NVIDIA DLSS** (GeForce RTX cards only): a sharper picture, and more pictures per second if you choose quality or fast in the **F2** menu.
- **DLSS 5** (made for GeForce RTX 50 and newer) has one switch in the launcher and in the **F2** menu. It makes light and materials look more real and costs some pictures per second. NVIDIA's file for it is not in this mod: it is used from War Thunder (free on Steam) if you have that installed. On RTX 20, 30 and 40 cards there is a switch to try it anyway; that is not tested.
- Only you see the difference, just like with Ultra.

## Frame generation
More pictures per second on your screen, with every look, also Normal. A small download on the **Graphics** page, then a slider there and in the **F2** menu.
- **GeForce RTX 50**: up to 6 times as many (NVIDIA DLSS). **All other cards**: 2 times (NVIDIA on RTX 40, AMD FidelityFX on the rest). Tested on an RTX 5060 Ti only.
- The pictures in between are worked out, so it looks smoother but the mouse does not react faster. It is best from about 60 real pictures per second.
- It never makes more than your screen can show, and it pauses while Steam's overlay is open.

## Remove
Open UpGun Mods, go to **Settings** and click **Remove the mods**.

Real surfaces and plants from [ambientCG](https://ambientcg.com) and [Poly Haven](https://polyhaven.com) (CC0). Star map and moon: NASA's Scientific Visualization Studio.

Unofficial fan mod, not made by the UpGun developers. Uses [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) 4.0.0 (MIT licence, included).
NVIDIA, NVIDIA DLSS and GeForce RTX are trademarks of NVIDIA Corporation. The DLSS files are NVIDIA's own and the FidelityFX file is AMD's own, all unchanged, with their licenses next to them. Not made or approved by NVIDIA, AMD or Valve.
