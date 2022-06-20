Wuppy29's original [Peaceful Pack](http://wuppy29.blogspot.com/2012/08/peacefulpack-guide.html) mod has not been updated since about 1.6.4 or before. Fortunately for posterity, Wuppy29 left their [their source code on GitHub](https://github.com/wuppy29/WuppyMods) with an LGPL 3.0 license attached. Wuppy29 indicates that they originally ported the mod authored by HogofWar, and expanded on it.
[Original fandom wiki documentation](https://wuppysmods.fandom.com/wiki/Peacefulpack)

I have added the features I liked to Ashenwheat, because they are mostly crops, plus a few odds and ends like ender clams. The overall purpose of Ashenwheat + Peaceful Pack is to provide most of the major mob drops by alternate means while playing in peaceful mode.

## What Was Added from Peaceful Pack
* [Flax](https://wuppysmods.fandom.com/wiki/Flax) - provides a source of string, leather armor, and wool that can be farmed.
* [Rotten Plant](https://wuppysmods.fandom.com/wiki/Rotten_plants) - a source of rotten flesh that can be farmed... in the dark. On stone.
* Buried Remains - a rare source of rotten flesh. Found in shallow graves (i.e., just below the grass).  
* [Blaze Trees](https://wuppysmods.fandom.com/wiki/Blaze_trees) - a source of blaze rods and a yellow-tinted, oak-like wood from the Nether. Contrary to the original documentation, it does not burn. Because a Nether tree that burned wouldn't last long. This version also provides wood and the usual wood blocks that the original did not. Grows on/planted on netherrack, so primarily found in the Nether Wastes.
* [Ender Clams](https://wuppysmods.fandom.com/wiki/Ender_clams) - a source of ender pearls. Found in oceans only (not rivers).
* Spider Eye Drops - have a chance of dropping from cobwebs if shears used.

## What Was NOT Added from Peaceful Pack
* Fossils - already added by vanilla Minecraft. In addition, vanilla composting and Ossidroot crops provide alternate sources of bone meal.
* Sulphur and Niter - source of gunpowder; redundant with thundergrass.
* Goo - it's icky. Might be added later.
* Chain - not in theme (crops & other natural things).
* Ghast Ore - added in Netherrocks mod instead. 
* Cooked Flesh - there are plenty of other foods, okay? We don't need to turn cannibal zombie.  

## Configuration Options

The Ashenwheat common configuration file has options for enabling Peaceful Pack content. First, 'enablePeacefulPack' in the General section needs to be set to 'true'. Then, individual features can be enabled (or not) and configured as desired. By default, everything except seed drops are enabled. 

`["Wuppy29's Peaceful Pack"]`  
	`#Generate Blaze Trees in the Nether`   
	`generateBlazeTrees = true`   
	`#Generate Ender Clams in the ocean`  
	`generateEnderClams = true`  
	`#Generate Buried Remains underground`  
	`generateBuriedRemains = true`  

	`["Wuppy29's Peaceful Pack".Flax]`  
		`#Enable flax recipes`  
		`enableFlaxRecipes = true`  
		`#Should flax seed drop from breaking grass?`  
		`dropFlaxSeed = false`  
		`#Relative weight of flax seeds in grass drops`  
		`#Range: 0 ~ 100`  
		`relWeightFlaxSeeds = 4`  
		`#Generate Flax in the Overworld`  
		`generateFlax = true`  

	`["Wuppy29's Peaceful Pack"."Rotten Plant"]`  
		`#Should rotten seed drop from breaking grass?`  
		`dropRottenSeeds = false`  
		`#Generate Rotten Plantes in caves`  
		`generateRottenPlants = true`  
		`#Relative weight of rotten seeds in grass drops`  
		`#Range: 0 ~ 100`  
		`relWeightRottenSeeds = 1`  

	`["Wuppy29's Peaceful Pack"."Spider Eyes"]`  
		`#Enable spider eyes dropping from cobwebs`  
		`enableSpiderEyeDrops = true`  
		`#Chance that spider eyes will drop from cobwebs`  
		`#Range: 0.0 ~ 1.0`  
		`spiderEyeDropChance = 0.5`  

