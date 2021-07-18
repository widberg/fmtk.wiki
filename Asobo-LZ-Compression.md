# Custom LZSS Compression

FUEL uses a byte-aligned, sliding window Lempel–Ziv–Storer–Szymanski (LZSS) variant with 32 bit control flags.

The same compression method is used in most Asobo games. At this time I can confirm it is used in Ratatouille and WALL-E. The WALL-E (Mac) debug symbols use the `Pack_Z::DecodeRS` and `Pack_Z::EncodeRS` method names for these functions.

```cpp
void lzss_fuel_decompress(const std::uint8_t* compressed_buffer_ptr, std::uint32_t compressed_buffer_size, std::uint8_t* decompressed_buffer_ptr, std::uint32_t decompressed_buffer_size, bool is_in_place)
{
    // Magic Numbers
    constexpr std::uint32_t WINDOW_LOG = 0xe;
    constexpr std::uint32_t WINDOW_MASK = 0x3fff;

    std::uint8_t* end_ptr = decompressed_buffer_ptr + decompressed_buffer_size;

    while (true)
    {
        std::uint32_t flag = _byteswap_ulong(*(std::uint32_t*)compressed_buffer_ptr); // read as big endian
        std::uint8_t len = flag & 0x3; // 0b11 [0-3]
        std::uint8_t temp_shift = WINDOW_LOG - len;
        std::uint32_t temp_mask = WINDOW_MASK >> len;
        compressed_buffer_ptr += 4;

        for (std::uint8_t i = 0; i < 30; ++i)
        {
            if ((flag & 0x80000000) != 0)
            {
                std::uint16_t temp = _byteswap_ushort(*(std::uint16_t*)compressed_buffer_ptr); // read as big endian
                compressed_buffer_ptr += 2;

                std::uint8_t* window_ptr = decompressed_buffer_ptr - ((temp & temp_mask) + 1);
                for (std::uint32_t length = (temp >> temp_shift) + 3; length > 0; --length)
                {
                    *(decompressed_buffer_ptr++) = *(window_ptr++);
                }
            }
            else
            {
                *(decompressed_buffer_ptr++) = *(compressed_buffer_ptr++);
            }

            if ((decompressed_buffer_ptr == end_ptr) || (is_in_place && (decompressed_buffer_ptr > compressed_buffer_ptr)))
            {
                return;
            }

            flag <<= 1;
        }
    }
}
```
```cpp
std::uint32_t lzss_fuel_compress(const std::uint8_t *uncompressed_buffer, std::uint32_t uncompressed_buffer_size, std::uint8_t *compressed_buffer, std::uint32_t compressed_buffer_size)
{
    // Coming Soon!
};
```

This alternate compression function has a better compression ratio than the original one used by Asobo.

```cpp
std::uint32_t lzss_fuel_compress_alternate(const std::uint8_t* decompressed_buffer, std::uint32_t decompressed_buffer_size, std::uint8_t* compressed_buffer, std::uint32_t compressed_buffer_size)
{
    constexpr std::uint32_t WINDOW_LOG = 14;
    constexpr std::uint32_t WINDOW_MASK = (1 << WINDOW_LOG) - 1;
    constexpr std::uint32_t MATCH_NUM = 30;
    constexpr std::uint32_t MATCH_ITER = 4;
    constexpr std::uint32_t MIN_MATCH_LEN = 3;
    constexpr std::uint32_t MIN_DISTANCE = 1;

    std::uint32_t distances_table[MATCH_NUM][MATCH_ITER]; // distances
    std::uint32_t lengths_table[MATCH_NUM][MATCH_ITER]; // lengths

    const std::uint8_t* decompressed_buffer_ptr = decompressed_buffer;
    const std::uint8_t* decompressed_buffer_end = decompressed_buffer + decompressed_buffer_size;
    std::uint8_t* compressed_buffer_ptr = compressed_buffer;

    while (true)
    {
        if (decompressed_buffer_ptr >= decompressed_buffer_end)
        {
            break;
        }

        const std::uint8_t* decompressed_buffer_ptr_backup = decompressed_buffer_ptr;
        std::uint8_t* pflag = compressed_buffer_ptr;
        compressed_buffer_ptr += 4;
        std::uint32_t opt_flag = 0;
        double opt_rate = 0;

        for (std::uint32_t t = 0; t < MATCH_ITER; t++)
        {
            std::uint32_t flag = 0;
            std::uint32_t ulen = 0;
            std::uint32_t clen = 0;
            decompressed_buffer_ptr = decompressed_buffer_ptr_backup;
            std::uint32_t temp_wlog = WINDOW_LOG - t;
            std::uint32_t temp_mlen = (1 << (16 - temp_wlog)) - 1 + MIN_MATCH_LEN;
            std::uint32_t temp_mask = WINDOW_MASK >> t;

            for (std::uint32_t i = 0; i < MATCH_NUM; i++)
            {
                distances_table[i][t] = 0;
                lengths_table[i][t] = 1;
            }

            for (std::uint32_t i = 0; i < MATCH_NUM; i++)
            {
                if (decompressed_buffer_ptr >= decompressed_buffer_end)
                {
                    break;
                }

                std::uint32_t pos = decompressed_buffer_ptr - decompressed_buffer;
                std::uint32_t k = pos - (temp_mask + MIN_DISTANCE);
                if ((k & 0x80000000) != 0)
                {
                    k = 0;
                }
                std::uint32_t l = decompressed_buffer_end - decompressed_buffer_ptr;
                if (l > temp_mlen)
                {
                    l = temp_mlen;
                }
                std::uint32_t ml = 0; // max match len
                std::uint32_t mj = 0; // max match pos
                std::uint32_t start = pos - 1;
                std::uint32_t end = k - 1;
                std::uint32_t j = start;
                while (j != end)
                {
                    std::uint32_t rr = l;
                    for (std::uint32_t r = 0; r < l; r++)
                    {
                        if (decompressed_buffer_ptr[r] != decompressed_buffer[j + r])
                        {
                            rr = r;
                            break;
                        }
                    }
                    if (rr > ml)
                    {
                        ml = rr;
                        mj = pos - j;
                    }

                    j--;
                }

                if (ml < MIN_MATCH_LEN)
                {
                    // literal
                    ulen += 1;
                    decompressed_buffer_ptr++;
                    clen += 1;
                }
                else
                {
                    // match
                    distances_table[i][t] = mj;
                    lengths_table[i][t] = ml;
                    flag |= 1 << (31 - i);
                    ulen += ml;
                    decompressed_buffer_ptr += ml;
                    clen += 2;
                }

            } // for

            double new_rate = double(ulen) / (4 + clen);

            if (new_rate > opt_rate)
            {
                opt_rate = new_rate;
                opt_flag = flag | t;
            }
        }

        *(std::uint32_t*)pflag = _byteswap_ulong(opt_flag); // write as big endian

        std::uint32_t t = opt_flag & 3;
        decompressed_buffer_ptr = decompressed_buffer_ptr_backup;
        std::uint32_t temp_wlog = WINDOW_LOG - t;
        std::uint32_t temp_mask = WINDOW_MASK >> t;

        for (std::uint32_t i = 0; i < MATCH_NUM; i++)
        {
            if (decompressed_buffer_ptr >= decompressed_buffer_end)
            {
                break;
            }
            if (opt_flag & (1 << (31 - i)))
            {
                // match
                std::uint32_t ml = lengths_table[i][t];
                std::uint32_t mj = distances_table[i][t];
                std::uint16_t c = ((ml - MIN_MATCH_LEN) << temp_wlog) + ((mj - MIN_DISTANCE) & temp_mask);
                *(std::uint16_t*)compressed_buffer_ptr = _byteswap_ushort(c);
                compressed_buffer_ptr += 2;
                decompressed_buffer_ptr += ml;
            }
            else {
                // literal
                *compressed_buffer_ptr++ = *decompressed_buffer_ptr++;
            }
        }
    }

    return compressed_buffer_ptr - compressed_buffer;
}
```

## Acknowledgements

* https://encode.su/threads/3555-Reverse-Engineering-Asobo-Custom-LZ-Variant-With-Multiple-Known-Past-Versions
* https://encode.su/threads/3625-Derive-LZSS-Compression-Algorithm-From-Decompression-Algorithm-(Asobo-LZ-Variant)
* https://encode.su/threads/3526-Asobo-s-Ratatouille-DPC-Data-Compression
* https://encode.su/threads/3147-Reverse-Engineering-Custom-LZ-Variant