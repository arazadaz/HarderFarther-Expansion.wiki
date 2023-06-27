For the most part, all region files(_Mobs.properties, Ores.properties, Structures.properties, and Biomes.properties_) can be defined in the same way.

The only exception to this is Biomes which have an additional part that I'll explain [here](https://github.com/arazadaz/HarderFarther-Fabric/wiki/biomes)

This is based off a whitelist, so if you want to define a region, you have to put in everything you want in that region specifically.

***


By default they all have one region defined as **Section_1=>0:""** When nothing is between the quotes, everything is allowed in that category.




Section 1 stands for the region you've defined. The number zero stands for the difficulty level. The difficulty level goes from 0 to 100. 0 being the easiest(_start of spawn/outpost_), and 100 being the hardest(_distance = to maxBoostDistance in primary config_)
***


***
# Adding new Regions

Say you want to only allow hostile mobs to spawn in a new region that is over 20 percent difficulty. This can be done in the following way in the mobs.properties config.

Section_2=>20:"minecraft:zombie,minecraft:skeleton,minecraft:spider,minecraft:enderman"


Assuming you didn't modify Section 1, section 1 will spawn everything until you reach section 2(at 20 percent difficulty or higher), in which case it will only spawn hostile mobs

***
# What else should I know
You should know that it will take only the last region selection into consideration. This is evident in my last example. 

With that said, you can define as many regions as you want from difficulty 0 to 100. 

It might be a little hard to know the exact names of everything in game, so I implemented a little registry dump which will contain every ore, structure, biome, and entity(_You will have to sort out non-mob entities though such as arrows_) in the game.