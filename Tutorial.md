# Tutorial
## How to use Image World Generator ?
* Go to [curseforge.com](https://www.curseforge.com/minecraft/mc-mods/image-world-generator/files) and download the latest version of the mod for your game version.
* Install fabric mod-loader for your game version (client or server), the fabric-api for your game version then place the mod file in the /mods folder and run it.
* In your game folder a folder named config should have been created. Open imggen.json to start to configurate the mod. (more info [here]())
## How to create my world ?
### Biomes
* Image World Generator uses color codes so as to generate biomes in your world. Therefore, open your favorite image editor and draw your world biomes by using the color codes featured [here](https://github.com/28Pollux28/ImageWorldGenerator/wiki/Biomes-Color-Palette)
* Once drawn, save it (preferably in the png format) and place it in the imggen/image folder.
* Then go to the config file, and set the imageName field to your image file name. Don't forget the extension.
### Structures
* By default, the mod will generate structures using vanilla placement. To enable custom structures placement, go to the config file, then modify the `"customStructures"` field to `true`. You can let the `placeVanillaStructures`field to `true` if you want the vanilla structure placement and the custom placement.
* Unlike the biome generation, the Image for the structures has **specifics requirements** : 
  1. Each pixel corresponds to a block, the center of the image being the 0 0 coordinate of your world.
  2. The Background of the Image **MUST** be Black (0x000000 color code)
  3. To place a structure, use the corresponding [color code](https://github.com/28Pollux28/ImageWorldGenerator/wiki/Structures-Color-Palette) and change **the 1 pixel** where you want your structure to spawn.

**Not meeting those requirements could lead to numerous structures spawning at the same point**, resulting in this mess :![](https://i.imgur.com/XSUjX7d.png)
* Place the image in the same folder as the biome world map, then head toward the config file and change the `customStructureMap` field to your image file name. Don't forget the extension !
## Creating the world :
### On client versions :
* On the create world screen, cycle down the different world type option, until you find the Image Generator type. Set up your options and hit the Create New World button. Generation might be slower than normal generation. Don't worry, be patient and everything will be fine.

### On server versions :
* Go to your server.properties file and change the level-type field to `imggen`. As for client versions, generation can take more time than vanilla one.

## Troubleshooting
### My World is an normal one 
Check if you've correctly set the World Type to Image Generator (client) or the level-type in your server.properties to `imggen` (server)
### My World is only one biome
Check you've correctly place your image in the `../imggen/image` folder and correctly set its name in the config file.

### My game crashes or freezes when cycling down the World Types in the create world menu.
Check if the image you've set is not excessively big and/or your image scale is not to high too.
This is due to the mod generating cache for the biome for faster generation in the world.
You can also try to increase the total RAM available to minecraft or ~~split your image in different parts~~`coming soon`

### There are some inconsistences on biome borders :
When scaling up the image, the colors of the image may be changed on biome boundaries due to how scaling works. This is not something I can address, I highly suggest to play with the world scale and less with the image scale.


