# Overview 

The `Info` struct holds a blueprint library of blocks and ghosts.
These libraries are loaded from asset files.
This allows us to interpret the `Universe`, it's a block and ghosts "palette".

## BlockId

The `BlockId` is the unique identificator of a block. It links the `Block` id to the matching `BlockInfo`. The `VoxTextureIndex` of a `Block` is the `BlockId`.

`VoxTextureIndex` determines which texture a block/ghost has. The first ones (up to 256) are Block textures (16x16x16).

## GhostId

The `GhostId` is the unique identificator of a block. It's used to derive the `VoxTextureIndex`. It's not 


# Modding

Every mod can define it's internal unique ids, we can have a unique `BlockId` which is calculated deterministically from the internal block ids. If we want to render more that 256 types of blocks, we need to get creative with the 32 bit we have for the blocks.