# Creating Biome Info
Create a new **Data Table** with structure of **F_Biome**. Or just copy a DT_Biome_... (DT_Biome_Earth etc.)

This is a info of a biome called Desert.


<img width="591" height="842" alt="image" src="https://github.com/user-attachments/assets/2cbd4b67-31b8-403e-b4af-4d813417c988" />

* Biome Color
    - For debug purposes.

* Ground Block Handle
    -  You can select any F_Block data table and any block as a **surface** block.

* Underground Block Handle
    -  This is for underground blocks. Under the surface. And if system puts water / liquid while generating the world, this blocks covers the surface there.

* Underground Layers_Rows
    -  For optimization purposes, i couldn't manage to add cave system for now. (January 05 2026) There is underground layer system instead. This setting represents every layer of the underground.

* Underground Layers_StartBlocks
    -  This setting determines which block starts which depth. For example, this array may be 5 10 15 70. And previous array may be Sand, Stone, Dirt, Bedrock.

* Foliage Rows
    -  This entry can be filled by F_BlockInfo or F_ProceduralInfoContainer
    - If you select a F_BlockInfo data table: it works. But if you select F_ProceduralInfoContainer, you must start the name with "Tree_" keyword. For example: Tree_Snow_1, Tree_2 etc.
    - You can follow these tutorials: [How to Add a Tree In BetterCraft](https://youtu.be/DbhLc2DpucY?si=K3vbQGDP44zh2aEH) and [In-Game Structure Build](https://youtu.be/Ib20iQB3yjs?si=prxt1bGcOl17vllR)

* Foliage Spawn Density
    -  These numbers are added together, and each is given one spawn opportunity equal to the space it occupies in the pool of numbers.

* Mobs_Rows
    -  Calculating the mobs to spawn in a chunk, its NOT WORKING at the moment.

* Mobs Spawn In Chunk Possibility
    -  1 Means spawn in every chunk. 0 means no spawn.

* Biome Foliage Density
    -  Determines how many foliage will be placed. 0 Means no foliage, 1 means fully covered with foliage.

* Biome Spawn Rate
    -  Determines which biome will be more, or less. Calculating like the foliage.

* Dont Play Default Musics
    -  Prevents to play the default musics on this biome. Default musics determined by AC_PlayerComponent's DEFAULT_MUSICS variable.

* Biome Musics
    -  Adds these musics to playlist. If "Dont Play Default Musics" is true, and this list is empty, then no music plays at this biome.

* Ambient Sound
    -  Ambient sound plays in a loop when the player in this biome.

* Override Post Process
    -  Overrides the post process with the next Post Process settings variable.

* Biome PostProcess
    -  If "Override Post Process" is true, the system uses this post process in the world's post process volume.