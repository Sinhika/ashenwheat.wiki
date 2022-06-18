# Ashenwheat - four new crops for Minecraft
##     plus 3 more crops and some odds and ends from Wuppy29's Peaceful Pack

![Ashenwheat crops & blocks](http://www.mediafire.com/convkey/f7b7/yc230e4ij2cpd2vfg.jpg)

## What is it?

This is a small farming mod, adding four utility crops:
 
* [[Ashenwheat]] \(a fuel, and can make charcoal\), 
* [[Ossidroot]] \(can make Bonemeal\), 
* [[Thundergrass]] \(can make gunpowder\), 
* and [[Scintillawheat]] \(can make Glowstone Dust\). 

For those that use Forestry, Calcified Ash \(smelted Ossid Root\) is registered as "dustAsh" to the Ore Dictionary, and should work as Ash in that mod's recipes. More modern versions have Calcified Ash tagged as "dust/ash".

![Ashenwheat items](http://www.mediafire.com/convkey/6569/icsd6e1aer60w4gfg.jpg)

## Configuration

The configuration file to Ashenwheat, contains many Boolean variables. To begin, there is seed generation. Section "xx seeds in chests" is set to true by default. This allows seeds, and rarely some items, to appear in chests. This can be disabled.

Section "wild grass drops" has one entry per crop \(four total\), allowing each to enable dropping of [[Ashenwheat]] crop seeds on breaking of wild grass. All but Scintilla Wheat are set to true by default (recent change!); earlier versions defaulted to 'false' and must be set to true to have the crops appear from random grass drops. The probabilities for grass drops are all quite low. [[Ashenwheat]] is roughly 4% (a little less than wheat), [[Ossidroot]] is 3%, [[Thundergrass]] is 2%, and [[Scintillawheat]] is 1% per broken grass if dropped seed is enabled.

Ashenwheat client config has several particle effects, all set to false by default. [[Ashenwheat]] crop can be set to flame, and the bales can be set to flame and smoke. Similarly, [[Scintillawheat]] crops and bales can separately be set to sparkle. [[Ossidroot]] crop can be set to "gloom", as can the Ossidroot Lanterns (not root blocks, only lanterns). [[Thundergrass]] can be set to smoke.

With lighting, none of the crops should be bright enough to affect monster generation (pre-1.17), or enable crop growth on their own. Scintillawheat is the brightest, and should not affect mushrooms. The bales, and Ossid Lanterns, have the same light value as a Jack-O-Lantern \(1.000\).

## Mod Combatibility

- Mine Factory Reloaded for 1.7.10
- AgriCraft for 1.7.10

## Brief History

Ashenwheat was actually one of the first mods **akkamaddi** attempted, though there were minor setbacks, and his focus was diverted to Simple Ores. It is now finished, and at a point where it could grow.

**akkamaddi** originally created this mod, which adds four "utility" crops. He could no longer maintain it, and gave permission for anyone to port his code [here](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/wip-mods/1444937-akkamaddis-additions-to-simple-ores-2?comment=480) and [here](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/wip-mods/1444937-akkamaddis-additions-to-simple-ores-2?comment=485). 

I ported "Ashenwheat" to 1.7.10. Thanks to **TheOldOne822**, we were able to add MFR planter and harvester compatibility to the mod. I have also ported this mod to 1.8.9; however, as of this writing, there is no MFR for 1.8.9, so there is no MFR compatibility in Ashenwheat for 1.8.9. I have also ported this mod to later versions of Minecraft, from 1.9.4 to 1.18.2 so far. Late in 1.18.2, I added my favorite bits of Wuppy29's Peaceful Pack.
