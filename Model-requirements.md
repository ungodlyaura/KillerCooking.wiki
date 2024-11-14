### Model Export rules/guidlines


-Models needed to be converted into cm 

-Models exported into fbx 

-Smoothing groups and smooth mesh on

-Try to keep the models middle-sized poly

-Below is an image showing all the specifics

![Modelling Export](https://github.com/ungodlyaura/KillerCooking/assets/163966672/f9a1d9d1-5795-4846-816d-1d50069dd239)




### Textures
-Source textures are imported at 2k/1k, but scaled down in engine. Below lists the scaled res in-game.

-Character textures 1k resolution textures each, as they show up close during customer ordering

-Other asset texture sizes are 256x


### Collision Meshes
-The collision meshes we may need are for the rat and for the items. The rat will have a basic box collision and the items will use box collisions, unless if a model-accurate collision complexity is needed.

### Physics
-Ghost uses cloth physics with wind simulation for a wavy-like effect


### Poly Counts For Assets
Polys are further reduced in engine as the algorithm is quite good.

-Characters are modelled under 10k tris. Scaled to around 3k in-game

-Ingredients are modelled upto 2k, most being under 1k. Scaled to around 500 in-game

-Accessories are modelled upto 2k. Scaled to around 500 in-game

-Attacks modelled upto 1k. Scaled to around 200-500 in-game.

-Other assets/blocks are modelled upto 2k. Scaled to upto 500 in-game.

-Larger/complex blocks (cookers and barrels) are modelled upto 5k. Scaled to around 2-3k in-game.
