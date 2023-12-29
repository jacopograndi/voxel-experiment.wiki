Main structs used to store Universe information (no lighting considered). Just like Minecraft, this is based on **block coordinates assuming each block is 1m side**. There are multiple systems of coordinates to have in mind at any moment:
- **Entity coordinates**
    - Minecraft-like absolute fractional entity (player) coordinates (granularity TBD)
    - Orientation is cartesian-plane like:
        - N -> negative z
        - S -> positive z
        - E -> positive x
        - W -> negative x
        - down -> negative y
        - up -> positive y
    - Blocks cannot use these coordinates as they are only placed "inside the 1m grid" 
- **Block coordinates** 
    - Minecraft-like absolute integer block coordinates
    - Approximation by floor()-ing the entity coordinates, so that 0, 0, 0 is the first SW block on the first quadrant on the xy plane and the first on the positive side of the z axis.
- **In-Block coordinates**
    - The sole fractional part (positive only) of the Entity coordinates (relative to one specific Block coordinate, oriented from its bottom-SW corner)
- **Chunk-in-Universe coordinates**
    - Visible only in code, they are the above mentioned IVec32 chunk position vector. These are numbered like blocks, so that block in absolute coordinates 0,0,0 is also 0,0,0 in the chunk 0,0,0. (TO CORRECT IN CODE, FOR SOME REASON NOW CHUNKS ARE ORDERED IN COMP-2 ORDER (2, 1, 0, -31!?) 
- **Block-in-Chunk coordinates** 
    - Visible only in code, they are the relative coordinates of blocks inside a single chunk (see below). These are positive only from the bottom-SW corner. This is an abstraction even in code, since the blocks are stored as a buffer in each chunk.

# Universe

### Equivalent to
Mincraft "World". The difference is that the Universe is infinite (very very big) in all directions.

### Description
A Map pairing Position Vector to Chunk. The position vector is IVec3, a three dimensional vector of `i32` (`i32`x`i32`x`i32`). This means each Universe is an enormous cube of (`2^32`x`2^32`x`2^32`) total Chunks.

### Behaviour
`pos_to_chunk_and_inner` 
- **Input**: the absolute block coordinates
- **Returns**: the tuple of internal _Chunk-in-Universe_ and _Block-in-Chunk_ coordinates 

`read_chunk_block` and `set_chunk_block` to respectively get a copy of a block in a given absolute block position or set it to another block. (UGLY NAMES)

# Chunk 

### Equivalent to
Mincraft "Chunk". The difference is that our chunks are cubic.

### Description
A (`CHUNK_SIDE`x`CHUNK_SIDE`x`CHUNK_SIDE`) cube of Block, where currently `CHUNK_SIDE=32`. Contains a rw-thread-safe linearized buffer of (32x32x32) blocks and a `dirty: bool`.

### Constructors
`empty` for an empty chunk (filled with default blocks, that is air)
`filled` for a chunk full of a given default solid block

### Behaviour
Buffer is handled externally as if it were a Map from position vector to block, but in reality conversion to/from the linearized buffer index is handled with `_xyz2idx` and `_idx2xyz`, while `clone_blocks` copies the buffer.

`read_block` and `set_block` to respectively get a copy of a block in a given abstracted block-in-chunk position or set it to another block. 

In order to read the block buffer, `get_ref` is used to acquire a readable reference, `get_mut` is used to acquire a writable reference. (INELEGANT)

# Block
### Equivalent to
Minecraft "Block".

### Description
A struct containing a BlockId `id: u8` and a public `properties: FlagBank`.

### Constructor
A block is constructed from a `BlockInfo`, which contains the `BlockId`, the flag bank and other properties of the block (such as texture_path, name, light level)

### Behaviour
`is` is used to check if a block has `id` corresponding to a certain `BlockType`

### Flags
`BlockFlag` enum is defined for describing the position and meaning of each flag in the `properties: FlagBank`:
- `BlockFlag::Collidable` -> For collision detection
- `BlockFlag::Opaque` -> For light calculations

## FlagBank
A struct wrapping a single `u8` for containing up to 8 flags. It has three methods
- `set` for setting the flag to 1
- `unset` for setting the flag to 0
- `check` for returning true if the flag is 1, false if 0

Which flag?
**Each of the above method take a u8-intoable generic intended for enum, detailing the index of the flag to consider.**

So far, only `Block` contains a `FlagBank`, called `properties`. `BlockFlag` is the enum detailing the flag positions inside `properties: FlagBank`. The inteded way of using these are:
- `block_instance.properties.set/unset/check(BlockFlag::SOLID)`


