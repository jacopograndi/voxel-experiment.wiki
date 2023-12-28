Main structs used to store Universe information (no lighting considered). Just like Minecraft, this is based on **block coordinates assuming each block is 1m side**. There are multiple systems of coordinates to have in mind at any moment:
- **Entity coordinates**
    - Minecraft-like absolute fractional entity (player) coordinates (granularity TBD)
    - Orientation is cartesian-plane like:
        - N -> positive y
        - S -> negative y
        - E -> positive x
        - W -> negative x
        - Bottom -> negative z
        - Top -> positive z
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
A (`CHUNK_SIDE`x`CHUNK_SIDE`x`CHUNK_SIDE`) cube of Block, where currently `CHUNK_SIDE=32`. Contains a rw-thread-safe linearized buffer of (32x32x32) blocks and a "properties" `FlagBank`.

### Constructors
`empty` for an empty chunk (filled with default blocks, that is air)
`filled`for a chunk full of default solid block (stone)

TO REDUCE TO A PARAMETRIC ONE (filled(BlockId)) OR ONE THAT RECEIVES BUFFER (for external generator)

### Behaviour
Buffer is handled externally as if it were a Map from position vector to block, but in reality conversion to/from the linearized buffer index is handled with `_xyz2idx` and `_idx2xyz`, while `clone_blocks` copies the buffer.

`read_block` and `set_block` to respectively get a copy of a block in a given abstracted block-in-chunk position or set it to another block. 

In order to modify the block buffer, `get_w_ref` is used to acquire a writable reference. (INELEGANT)

### Flags
`ChunkFlag` enum is defined for describing the position and meaning of each flag in the `properties: FlagBank`:
- `ChunkFlags::Dirty` -> For flagging the chunk among the ones to be re-rendered (because blocks in them changed)

# Block
### Equivalent to
Minecraft "Block".

### Description
A struct containing a private `_id: u8` and a public `properties: FlagBank`.

### Constructor
`new` with input a `BlockType`, an enum containing all legal named id values CONSIDER CHANGING THIS TO A SIMPLE LIST OF NAMES FROM BLOCKINFO, it returns an instance of `Block` with all default info for that `BlockType` as read from `BLOCK_INFO`.

### Behaviour
`is` is used to check if a block has `id` corresponding to a certain `BlockType`

`set_id` MUST BE REMOVED OR CHANGED TO SOMETHING LIKE SET_DEFAULT(BLOCKTYPE)

### Flags
`BlockFlag` enum is defined for describing the position and meaning of each flag in the `properties: FlagBank`:
- `BlockFlag::Collidable` -> For collision detection
- `BlockFlag::Opaque` -> For light calculations

# Helper Structures
## BLOCK_INFO
A static variable created at startup from reading a RON file, which contains all the default information (id, flags...) for a `BlockType`.

## FlagBank
A struct wrapping a single `u8` for containing up to 8 flags. It has three methods
- `set` for setting the flag to 1
- `unset` for setting the flag to 0
- `check` for returning true if the flag is 1, false if 0

Which flag?
**Each of the above method take a u8-intoable generic intended for enum, detailing the index of the flag to consider.**

So far, only `Block` and `Chunk` contain a `FlagBank`, called `properties` in both cases. `BlockFlag` and `ChunkFlag` are the respective enums detailing the flag positions inside each `properties: FlagBank`. The inteded way of using these are:
- `block_instance.properties.set(BlockFlag::SOLID)`
- `chunk_instance.properties.unset(ChunkFlag::DIRTY)`
- `chunk_instance.properties.check(ChunkFlag::DIRTY)`

FIND A SAFER WAY TO ONLY INPUT THE CORRECT FLAG TO THE CORRECT INSTANCE SINCE AS OF NOW `chunk.properties.set(BlockFlag::SOLID)` would be possible, setting obviously the wrong flag.

