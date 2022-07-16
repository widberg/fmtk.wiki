Asobo uses Arithmetic Coding (AC) to compress save game data. RTTI indicates that the AC implementation in FUEL is a modification of the one presented at the end of "[Arithmetic Coding revealed - A guided tour from theory to praxis](https://www.researchgate.net/publication/236980434_Arithmetic_Coding_revealed_-_A_guided_tour_from_theory_to_praxis)". Both Order 0 and Order 1 AC are present in the binary; however, the Order 0 model appears to be unused as the value which selects between the two when saving and loading is hardcoded to use the Order 1 model.

There are several major differences between Asobo's implementation and the one presented in "Arithmetic Coding revealed - A guided tour from theory to praxis". The most notable of which is that the paper only implements the Order 0 model. Less notably, Asobo does not use a sentinel symbol to represent the end of the input. Instead, the compressed data is prefixed with the decompressed size and execution completes when that number of bytes has been written to the output. However, the sentinel check is still present in the decoder even though the encoder never writes it. This is potentially a holdover from the paper's implementation. Other minor differences include different constant values for the ranges and multiple frequency count arrays.

## Implementation

This section will contain a link to a GitHub repository containing a minimal C++ implementation of Asobo's Arithmetic Coding Compression in the future.

## Acknowledgements

* https://www.researchgate.net/publication/236980434_Arithmetic_Coding_revealed_-_A_guided_tour_from_theory_to_praxis