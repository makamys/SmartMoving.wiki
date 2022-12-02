> Note: this page is a collection of reports from various people.

### Legend

| Symbol | Meaning |
| --- | --- |
| ✔️ | Compatible with no special workarounds needed |
| 🔨 | Compatible if using [RenderPlayerAPIEnhancer](http://web.archive.org/web/20180927134942/https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1283669-render-player-api) (but not otherwise) |
| ✨ | Compatible if using this fork of SmartMoving, up to [4dd7112](https://github.com/makamys/SmartMoving/commit/4dd711288a6a2de82cbae1f69f9f411fed36e698) (but not otherwise) |
| 🔧 | Compatible with other workaround (but not otherwise) |
| ❌ | Not compatible, no known workaround yet |
| ❔ | Unknown |

## Mods with gameplay issues

| Compatibility | Name | Notes
| --- | --- | --- |
| ❌ | StarMiner | SmartMoving ignores the player rotation and makes you fall sideways or upside down |
| ❌ | Backlytra |  |
| ❌ | BetterSprinting | Crash on startup: `Better Sprinting failed modifying EntityPlayerSP`. Happens because PlayerAPI completely overwrites `EntityPlayerSP#onLivingUpdate` with a call to `ClientPlayerAPI#onLivingUpdate`. Fixing this would require forking PlayerAPI to use less aggressive patching. |
| ❌ | Betweenlands |  |
| ❌ | DQRmod | Can't super jump. |
| ❌ | Et Futurum Requiem | <p>Crash on startup. Fixed by disabling skin backport (`enablePlayerSkinOverlay` in `functions.cfg`) <p>Elytra is incompatible with PlayerAPI. |
| ❌ | OpenBlocks | Glider moves more slowly than usual. |
| ❌ | Simple Flight |  |

## Mods with performance issues

| Compatibility | Name | Notes
| --- | --- | --- |
| 🔧 | Aether II | Huge performance drop in third person view, or in third person view if Realistic First Person Render or OptiFine with shaders is present. Fixed by [BugTorch](https://github.com/jss2a98aj/BugTorch). |

## Mods with visual issues

Mods that render player accessories usually do it by rendering a `ModelBiped` subclass. This causes issues with SmartMoving. Most typically, the accessory model always being rendered as facing south regardless of player rotation.

| Compatibility | Name | Notes
| --- | --- | --- |
| 🔨 | Thaumcraft | Thaumostatic Harness is still broken ([issue](https://github.com/makamys/SmartMoving/issues/1)) |
| ✨(,1.2.2)<br>❌(1.2.3+) | Ears | Causes a crash if RenderPlayerAPI is present. With version [4dd7112](https://github.com/makamys/SmartMoving/commit/4dd711288a6a2de82cbae1f69f9f411fed36e698) of this fork, 1.2.2 worked correctly, but 1.2.3 has an extra pair of arms visible |
| ❌ | Aether Legacy | Strangely, the ModelBiped it uses follows the player rotation with a small delay. Changing it to use ModelPlayer instances instead doesn't fix it |
| ❌ | Aether II | |
| ❌ | BetterStorage | Backpacks are broken. RenderPlayerAPIEnhancer fixes them, but screws up the player textures |
| ❌ | Tinkers' Construct | RenderPlayerAPIEnhancer with [1] fixes all the accessories other than the wing, but screws up the player textures |
| ❌ | Backpack (by Eydamos) | RenderPlayerAPIEnhancer with [1] doesn't fix it and just adds additional artifacts to the player model |
| ❌ | Botania | Smart moving has a very glaring issue with Botania's armor being completely static and janky on a moving model (to the point where I have to use Armorer's Workshop to disable its rendering since it's so horribly janky, even with the enhanced render api) [(issue)](https://github.com/makamys/RenderPlayerAPIEnhancer/issues/1) |
| ❌ | Replay Mod | Smart Moving animations are not captured in the replay. Probably caused by animation packets not getting echoed from the integrated server to the client? |
| ❌ | Mekanism | Equipment doesn't render [(issue)](https://github.com/makamys/RenderPlayerAPIEnhancer/issues/1) |

[1] Add `(?i).*model.*(?<!modelplayer)` to `render_player_api_enhancer_classnamepatterns.txt`

## Mods that work correctly

| Compatibility | Name | Notes
| --- | --- | --- |
| ✔️ | [Satchels](https://github.com/makamys/Satchels) | Compatible since 1.0.2 |
| ✔️ | [Skinport](https://www.curseforge.com/minecraft/mc-mods/skinport) | Needs RenderPlayerAPI, otherwise special animations (e.g. crawling) don't render correctly |

## Additional info required

| Compatibility | Name | Notes
| --- | --- | --- |
| ❔ | The Betweenlands (not sure) | |
| ❔ | Baubles and other related mods | |
| ❔ | Hats (not sure) | |
| ❔ | Armourer's Workshop | |
| ❔ | Other mods with a 3D armor | |
| ❔ | Some backpack mods that have a backpack on your back | |
| ❔ | Backtools | |
| ❔ | Witchery | |