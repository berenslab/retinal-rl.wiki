Brief tutorial on how to create a custom scenario in ZDoom using Slade and provide links to useful external resources.  
  
# Introduction

Each scenario in ViZDoom is defined by a '.wad' file and a '.cfg' file. Briefly, the '.wad' file is the way ZDoom is run, it defines mods such as custom textures and mechanics. Executing the file while having ZDoom installed launches the modded game. The accompanying '.cfg' file is a much simpler text file that outlines how ViZDoom interacts with the '.wad' file, defining things like i/o, graphics and some reward functionality. This tutorial will focus mainly on creating custom '.wad' files, for '.cfg' see the original ViZDoom documentation ([ViZDoom Configuration Files](https://github.com/mwydmuch/ViZDoom/blob/master/doc/ConfigFile.md)).


Before getting started with the tutorial here's a list of useful tools and resources for creating custom scenarios:

Tools:
- [Slade 3](https://slade.mancubus.net/) (recommended wad editor with better scripting support and availability across platforms unlike for example [DoomBuilder]http://www.doombuilder.com/)
- [DoomCrap](http://baghead.drdteam.org/tools.xml) (used for batch image processing when importing large datasets, allows to modify doom-specific 'grAb' chunks in png files (it's an alternative to ['SetPNG'](https://zdoom.org/wiki/SetPNG) or ['grabPNG'](https://forum.zdoom.org/viewtopic.php?f=44&t=19876)))
- [Custom scripts for image dataset compatibility]() (used to programmatically reformat datasets and write 'DECORATE.txt' files)

Resources:
- [ZDoom wiki](https://zdoom.org/wiki/Main_Page) (main resource for anything related to modding, most useful for 'DECORATE.txt' and ACS script functionalities)
- [ZDoom forum](https://forum.zdoom.org/index.php) (includes a lot of useful posts from the modding community for implementing troubleshooting new functionalities)
- [ViZDoom documentation](https://github.com/mwydmuch/ViZDoom/tree/master/doc)
- [ViZDoom demo scenarios](https://github.com/mwydmuch/ViZDoom/tree/master/scenarios) (contain a lot of useful example scenarios)
- [YouTube](https://www.youtube.com/) (there are a lot of tutorials, useful for example to get familiar with using wad editor guis)
