# Custom LZ Compression

```cpp
enum
{
    winlog = 14,
    winsize = (1 << winlog),
    winmask = (1 << winlog) - 1
};

std::vector<std::uint8_t> unLZ(const std::vector<std::uint8_t>& data)
{
    std::uint8_t win[winsize];
    std::uint32_t c, d, r, l, i, j, flag, flagmask, flagbit, pos, lenbits = 2;


    const std::uint8_t* dp = data.data() + 4;

    std::vector<std::uint8_t> decompressed;

    for (i = 0; i < winsize; i++)
        win[i] = 0;

    l = *(std::uint32_t*)dp;
    dp += sizeof(l);

    std::uint32_t len = *(std::uint32_t*)(data.data() + 4);
    std::uint32_t decompLen = *(std::uint32_t*)(data.data());

    flagbit = 0;

    for (pos = 0;;)
    {

        if (flagbit <= 1)
        {
            flagmask = *(dp++) << 24;
            flagmask |= *(dp++) << 16;
            flagmask |= *(dp++) << 8;
            flagmask |= *(dp++);
            flagbit = 32 - 1;
            lenbits = winlog - (flagmask & 3);
        }

        flag = (flagmask >> flagbit) & 1;
        flagbit--;

        c = *(dp++);
        if (decompLen == decompressed.size())
            break;

        if (flag == 0)
        {
            // literal

            win[(pos++) & winmask] = c;
            decompressed.push_back(c);
        }
        else
        {
            // match

            d = *(dp++);
            j = (c << 8) + d;

            l = (j >> lenbits) + 3;
            d = (j & ((1 << lenbits) - 1)) + 1;

            for (j = 0; j < l; j++)
            {
                c = win[(pos - d) & winmask];
                win[(pos++) & winmask] = c;
                decompressed.push_back(c);
            }
        }
    }

    return decompressed;
}
```