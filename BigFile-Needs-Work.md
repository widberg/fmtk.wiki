Questions I still want answers to:

# General

* When does an object get compressed?
  - Size?
  - Type?
  - Ratio? - anything bellow or equal to 20%/25% is not compressed floor the ratio before the comparison ✅
  - The first object in a block is rarely compressed. This is to minimize the offset.

* How are the fields with `// NEEDS WORK` calculated?

# Header

# Block Sector

* How is the number of blocks determined?
  - All of the objects may safely be placed into a single block or moved between any number of blocks. ✔️
  - Seem to be split to have a similar size so that loading doesn't stall too long on a single block
* How is the order of blocks determined?
  - The blocks may occur in any order so long as blockWorkingBufferCapacityEven and blockWorkingBufferCapacityOdd are appropriate. ✔️
  - Maybe related to the lexicographical order of the path strings before hashing?
* How is the order of objects in a block determined?
  - The objects may occur in any order so long as the block offset is appropriate. ✔️
  - Maybe related to the lexicographical order of the path strings before hashing?
  - Maybe ordered to reduce the block offset?
  - Maybe ordered by dependency excluding duplicates?
  - Maybe an unordered_map-like container was used and it’s effectively random?
  - Maybe ordered by the hash value signed/unsigned/string? NO.
  - In P_MOTO.DPC and P_BUGGY.DPC the objects are ordered by dependency with the root of the dependency graph being first.

# Pool Sector

* When is an object bumped to the pool?
  - References?
  - Size? NO.
  - Type?
  - Is it mandatory or an optimization? It is an optional optimization.
  - Other DPCs share the object? NO.
* Why are there duplicate objects in the pool?
  - Something to do with the references needing continuous intervals ✅
  - Locality on disk for console BigFiles
* When does an object reference another?
  - CRC used in objects data?
  - CRC used in base class object header?
  - Whenever LoadLinkID is used to read the field ✅
* How are the associative arrays in the pool manifest generated?
  - Maybe an unordered_map-like container was used and it’s effectively random?
  - Maybe related to the lexicographical order of the path strings before hashing?
