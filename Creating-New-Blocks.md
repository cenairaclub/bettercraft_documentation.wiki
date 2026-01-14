This is the info of the Dirt. I will explain all the sections in the Data Tables for the Blocks.

<img width="546" height="813" alt="image" src="https://github.com/user-attachments/assets/a2bd052e-3f57-425f-a74f-dab5b09ca146" />


***

* Actor Class Optional
  - This skips the default mesh (HISM) things and spawns an actor for the block. Currently WIP (Work in progress)

* SM (Static Mesh)
  - This is the Static Mesh for the block.
  - Mesh's pivot should be in bottom-center. Like this:
<img width="387" height="359" alt="image" src="https://github.com/user-attachments/assets/300144cf-1d9c-4098-bef0-9ed39bdc68ca" />

* Material
  - Materials for the mesh. Indexes are ordered. First material for first material slot, etc.
  - All the materials must have this setting: (Used with Instanced Static Meshes) (You can edit this in the parent material's settings)

<img width="576" height="96" alt="image" src="https://github.com/user-attachments/assets/46b621fc-4ba3-4eb9-9f46-ed53980e9bc9" />


* Foliage Scale Range
  - This two numbers represents the **minimum** and **maximum** scale for the foliage meshes. Grass, cactus, flower etc.

* Collision Enabled
  - Collision setting of the mesh.
  - Options are the default unreal engine options:
<img width="381" height="117" alt="image" src="https://github.com/user-attachments/assets/924f297e-7ef0-4f0a-9fa7-385d04a064d7" />

* Collision Response to Channel
  - Collision responses to channels.
  - For example if you want your mesh not to collide with the player:
<img width="544" height="264" alt="image" src="https://github.com/user-attachments/assets/29a4d988-961b-4984-9136-cfd79f6ebfc1" />

* Collision Object Type
<img width="130" height="194" alt="image" src="https://github.com/user-attachments/assets/b43cc507-0b6f-42b5-92d3-284c4a859a91" />

* Sound While Break
  - Sound Base option for breaking, digging sound. System plays sound every 0.25 seconds. You can change it in **AC_PlayerComponent -> DurationBetweenHits**
  - If you want to give a time longer than 0.9, then you have to change the **Turn Into Instance Delay** in the **BP_IndividualEntity**. Or you can't break any blocks 😄 

* Sound When Broke
  - Spawns this sound as an **extra** for the last hit.

* Sound Loot
  - System spawns a BP_Loot when you break a block. And if you collect a BP_Loot, then you hear this sound.

* Sound Footstep
  - Footstep sound when you walk on this block. I didn't use Physics Material and Surface Type. Because it has a **limit** and its not so easy to work with.

* Item Health
  - It effects the breaking time.
  - You can calculate **breaking time** according to these values:
  - Default value -> Each hit: health point -1
  - Player can hit per 0.25 seconds (1 second = 4 hits)
  - 2.5 health -> 3 hit

* Items On Hand & Item on Hand Breaks infos of
  - This two variables determines the brekaing infos according to items that player holds.
<img width="430" height="337" alt="image" src="https://github.com/user-attachments/assets/2b736f16-cd81-4483-86e3-60d7f2e85762" />

  - If you add 1 (or more) break info to the list, the system takes the first element for anything that doesnt exist in the list, so it will be the default info. So, you can leave first "Items on Hand" entry empty.
  - If you don't add any elements to the list, the structure's (F_BreakInfo) defaults will be used. So if you want to change the defaults for All the blocks, search for F_BreakInfo in the content browser, and change the defaults.
  - If you just want to change default (for some blocks), you don't need to add "Items on Hand" item, just leave the array empty

    - Can Break
      - Is this block breakable with holding this item? (For example , 7th "Items on Hand" is golden pickaxe, then 7th break info belongs to it.)
    - Loot Drop
      - Can drop a loot?
    - Loot Drop Self
      - Drops iteslf as loot.
    - Add Item Health To Each Damage
      - Overrides the default damage.
    - Loot Types & Drop Rates
      - Loot drops and percentage as drop rate. 100 -> Always drop, 0 -> Never drop

* Particle Material MAX 6 Elements
    - This setting overrides the material of the particle mesh. Material must have this setting: (Used with Niagara Mesh Particles)

<img width="566" height="72" alt="image" src="https://github.com/user-attachments/assets/51f94b6d-4159-46f4-b264-fe5fcdb09efb" />

* Particle Mesh Override
    - If this is empty, the system uses the Static Mesh (SM) entry of this block / item. If SM is empty too, then uses SM_Mesh_Block mesh as default.

* Item Icon
    - The icon of the item 😄  If it doesnt exist, system writes the name on the item slot.

* Block Name To Show
    - Translatable name of the block.

* Liquid Info
    - I forgot this setting. I have to dig the system. **TODO - LIQUID**

* Can Liquid Break
    - If a liquid wants to step on this block, can it break this block? Like a grass etc.

* Custom Stencil
    - If this is -1, means Render Custom Depth disabled. A Setting for post processing.
    - In the dreamland biome, i added two post processing materials, and i made the blocks's custom stencil 1, so it looks very different.