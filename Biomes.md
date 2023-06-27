Biomes, just like any of the other regions, can be defined by following the example [here](https://github.com/arazadaz/HarderFarther-Fabric/wiki/Defining-regions)

However, there's a little niche to biomes. If you only add biomes using the method above, you may end up with ocean biomes showing up where terrain is or even cave biomes up on the surface. 


***
# Why is this?

First, understand that minecraft places biomes after the terrain is generated. So pretty much, it's just a bunch of stone with caves until the biome is placed ontop. Due to this, oceans and mountains exists even without biomes. With this in mind, you should always include some sort of hills/ocean biome for your region, but this isn't all.

Now, it's important to understand that minecraft places biomes based on several different factors such as temperature, contanentalness, erosion, depth, etc. There's a few others, but they all act together to determine what biome is placed. These are all determined by the terrain & point in the world.

Each biome has a set of these parameters known as their biome points. Minecraft tries to pick the biome that matches closest to the point in the terrain. If nothing matches, it defaults to an ocean biome(even on land), or in some cases, a cave biome on the surface

For example, if the original biome that would have generated is warm, and your region is only frozen/snowy biomes, you may just end up with a cave on the surface because it's the closest warm biome it can find matching the terrain point.


***
# What's the fix?

If you want minecraft to place that freezing snowy plains biome instead of that out of place cave biome, you need to expand the biome points of one of your cold biomes.

Now how do you do this you ask?

Well, I'll tell you. Say the snowy region you defined is as follows:

Section_3=>30:"minecraft:snowy_plains,minecraft:dripstone_caves,minecraft:ocean" - **Oh no, dripstone caves on the surface sometimes or ocean on terrain!**

### _**To the rescue, biome replacements!**_

In order to extend a biome's biome points, you can define replacements in the config. With this, you can say to place a snowy plains biome where another biome of your choice would place.

For example, you can define this as follows:

Section_3_replacements="minecraft:plains>minecraft:snowy_plains"

This extends the snowy plains biome to include the biomepoints included within the plains biome. In otherwords, it's now technically considered warm for placement and you'll solve some of your caves/oceans on the surface terrain.

For the most part, you'll have solved your issues, but if ocean or cave biome pops up where it shouldn't be, you should find out what generates there without my mod's influence, and replace that with a biome in your list.


***
# What Else?


Section replacements must always be paired with a section, even if they're empty. Otherwise the game won't load the config properly.

