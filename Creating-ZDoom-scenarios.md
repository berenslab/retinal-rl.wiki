Brief tutorial on how to create a custom scenario in ZDoom using Slade and provide links to useful external resources.  
  
# Introduction

Each scenario in ViZDoom is defined by a '.wad' file and a '.cfg' file. Briefly, the '.wad' file is the way ZDoom is run, it defines mods such as custom textures and mechanics. Executing the file while having ZDoom installed launches the modded game. The accompanying '.cfg' file is a much simpler text file that outlines how ViZDoom interacts with the '.wad' file, defining things like i/o, graphics and some reward functionality. This tutorial will focus mainly on creating custom '.wad' files, for '.cfg' see the original ViZDoom documentation ([ViZDoom Configuration Files](https://github.com/mwydmuch/ViZDoom/blob/master/doc/ConfigFile.md)).


Before getting started with the tutorial here's a list of useful tools and resources for creating custom scenarios:

Tools:
- [Slade 3](https://slade.mancubus.net/) (recommended wad editor with better scripting support and availability across platforms unlike for example [DoomBuilder](http://www.doombuilder.com/))
- [DoomCrap](http://baghead.drdteam.org/tools.xml) (used for batch image processing when importing large datasets, allows to modify doom-specific 'grAb' chunks in png files (it's an alternative to ['SetPNG'](https://zdoom.org/wiki/SetPNG) or ['grabPNG'](https://forum.zdoom.org/viewtopic.php?f=44&t=19876)))
- [Custom scripts for image dataset compatibility]() (used to programmatically reformat datasets and write 'DECORATE.txt' files)

Resources:
- [ZDoom wiki](https://zdoom.org/wiki/Main_Page) (main resource for anything related to modding, most useful for 'DECORATE.txt' and ACS script functionalities)
- [ZDoom forum](https://forum.zdoom.org/index.php) (includes a lot of useful posts from the modding community for implementing troubleshooting new functionalities)
- [ViZDoom documentation](https://github.com/mwydmuch/ViZDoom/tree/master/doc)
- [ViZDoom demo scenarios](https://github.com/mwydmuch/ViZDoom/tree/master/scenarios) (contain a lot of useful example scenarios)
- [YouTube](https://www.youtube.com/) (there are a lot of tutorials, useful for example to get familiar with using wad editor guis)  

# Slade 3

As already mentioned above Slade 3 is the recommended wad editor. Additionally, when creating custom environments, it can be useful to import and modify already existing scenarios, for example from [ViZDoom](https://github.com/mwydmuch/ViZDoom/tree/master/scenarios) or [retinal-rl](https://github.com/berenslab/retinal-rl/tree/main/scenarios), since this can avoid a lot of duplication work. This is especially recommended in cases of working with MNIST or CIFAR, since importing these datasets into .wad can be quite laborious (see later sections).

Before starting modding with Slade 3 it's recommended to have a look at the tutorials on their [website](http://slade.mancubus.net/index.php?page=wiki&wikipage=Tutorials) and/or watch a few YouTube tutorials. These are especially useful for setting up ZDoom and Slade, getting familiar with the gui and learning about basic functionalities (creating maps, importing textures etc.). Since there are many resources available online, this will not be considered in this wiki. Instead we will just have a look at the most important parts of a '.wad' file, especially in the context of importing datasets such as MNIST and CIFAR.

The main section within the Slade gui in this context is the 'Entries' section, which contains scripts and graphics:
<img width="472" alt="image" src="https://user-images.githubusercontent.com/53050061/154514557-c27e60e3-6314-4670-8a50-4b8f1f580f2e.png">
The following sections will explain what is the function of each of these

## MAPINFO
