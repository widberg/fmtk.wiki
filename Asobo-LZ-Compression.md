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
#include <cstdint>
#include <algorithm>
#include <intrin.h>
#include <stdio.h>
#include <stdlib.h>

struct packet
{
  int match_length;
  int total_length;
  int match_num;
  int field_C;
  int length;
  char field_14[116];
  int min_match_length;
  char field_8C[116];
};

struct Match
{
  const std::uint8_t *ptr;
  Match *prev;
  Match *next;
};

struct Pack_Z
{
public:
  std::uint32_t Pack_Z::EncodePacket(const std::uint8_t *uncompressed_buffer_ptr, packet *pPacket);
  std::uint32_t Pack_Z::EncodeRS(const std::uint8_t *uncompressed_buffer, std::uint8_t *compressed_buffer, std::uint32_t uncompressed_buffer_size, std::uint32_t compressed_buffer_size);
private:
  Match *window_buffer;
  Match *matches;
  Match match_root;
  Match *window_ptr;
  packet packets[4];
  const std::uint8_t *uncompressed_buffer;
  const std::uint8_t *uncompressed_buffer_end;
  std::uint8_t *compressed_buffer;
  std::uint32_t uncompressed_buffer_size;
  int compressed_size;
};

std::uint32_t Pack_Z::EncodePacket(const std::uint8_t *uncompressed_buffer_ptr, packet *pPacket)
{
  Match *window_ptr = this->window_ptr;
  std::uint32_t v4 = (1 << pPacket->match_length) + 2;
  std::uint32_t v20 = 0x10000 >> pPacket->match_length;
  packet *pPacket_1 = pPacket;
  std::uint32_t total_length = pPacket->total_length;
  for (std::uint32_t i = 0; i != 30; ++i)
  {
    Match *v19;

    const std::uint8_t *v5 = this->uncompressed_buffer;
    if (&uncompressed_buffer_ptr[-v20] >= v5)
      v5 = &uncompressed_buffer_ptr[-v20];
    const std::uint8_t *v15 = v5;
    Match *v6 = window_ptr->prev;
    const std::uint8_t *v7 = this->uncompressed_buffer_end;
    if (&uncompressed_buffer_ptr[v4] >= v7)
      v4 = v7 - uncompressed_buffer_ptr;
    if (v4 <= 2)
    {
    LABEL_21:
      pPacket->total_length = ++total_length;
      pPacket_1->length = -1;
      pPacket_1->min_match_length = *uncompressed_buffer_ptr++;
      v19 = window_ptr + 1;
    }
    else
    {
      const std::uint8_t *v17;

      std::uint32_t match_length = 2;
      while (1)
      {
        const std::uint8_t *v10 = v6->ptr;
        if (v15 > v6->ptr)
          break;
        if (uncompressed_buffer_ptr[2] == v10[2])
        {
          std::uint32_t v8;
          std::uint32_t j;
          for (j = 3;; ++j)
          {
            if (v10[j] != uncompressed_buffer_ptr[j])
            {
              v8 = j;
              goto LABEL_15;
            }
            if (v4 == j)
              break;
          }
          v8 = v4;
        LABEL_15:
          if (match_length < v8)
          {
            if (v4 == v8)
            {
              v17 = v6->ptr;
              match_length = v4;
              goto LABEL_23;
            }
            match_length = j;
            v17 = v6->ptr;
          }
        }
        v6 = v6->prev;
      }
      if (match_length == 2)
        goto LABEL_21;
    LABEL_23:
      total_length += match_length;
      pPacket->total_length = total_length;
      pPacket_1->length = match_length - 3;
      pPacket_1->min_match_length = uncompressed_buffer_ptr - v17;
      uncompressed_buffer_ptr += match_length;
      v19 = &window_ptr[match_length];
    }
    window_ptr = v19 - 0x8000;
    if (v19 < &this->window_buffer[0x8000])
      window_ptr = v19;
    if (uncompressed_buffer_ptr == this->uncompressed_buffer_end)
    {
      pPacket->match_num = i + 1;
      return 0;
    }
    pPacket_1 = (packet *)((char *)pPacket_1 + 4);
  }
  pPacket->match_num = 30;
  return 1;
}

std::uint32_t Pack_Z::EncodeRS(const std::uint8_t *uncompressed_buffer, std::uint8_t *compressed_buffer, std::uint32_t uncompressed_buffer_size, std::uint32_t compressed_buffer_size)
{
  this->compressed_buffer = compressed_buffer;
  this->uncompressed_buffer_size = uncompressed_buffer_size;
  this->window_buffer = (Match *)malloc(0x60000u);
  this->matches = (Match *)malloc(0xC0000u);

  *reinterpret_cast<std::uint32_t *>(compressed_buffer) = uncompressed_buffer_size;
  std::uint8_t *compressed_buffer_ptr = compressed_buffer + 8;

  std::uint32_t buffer_size = compressed_buffer_size ? std::min(uncompressed_buffer_size, compressed_buffer_size) : uncompressed_buffer_size;

  for (; uncompressed_buffer_size > 0; uncompressed_buffer_size -= buffer_size, uncompressed_buffer += buffer_size)
  {
    this->uncompressed_buffer = uncompressed_buffer;
    this->uncompressed_buffer_end = &uncompressed_buffer[buffer_size];
    this->packets[0].match_length = 2;
    this->packets[1].match_length = 3;
    this->packets[2].match_length = 4;
    this->packets[3].match_length = 5;
    this->packets[0].field_C = 0;
    this->packets[1].field_C = 0;
    this->packets[2].field_C = 0;
    this->packets[3].field_C = 0;
    this->match_root.ptr = 0;
    this->match_root.prev = 0;
    this->match_root.next = 0;

    Match *root = &this->match_root;
    for (std::uint32_t i = 0; i != 0x10000; ++i)
    {
      this->matches[i].prev = root;
      this->matches[i].ptr = 0;
      this->matches[i].next = 0;
    }

    this->window_ptr = this->window_buffer;
    std::uint32_t window_size = std::min(buffer_size, 0x8000U);

    for (std::uint32_t i = 0; i < window_size; ++i)
    {
      const std::uint8_t *ptr = &this->uncompressed_buffer[i];
      std::uint32_t match_index = _byteswap_ushort(*reinterpret_cast<const std::uint16_t *>(ptr));
      Match *current = &this->window_buffer[i];
      Match *next = &this->matches[match_index];
      current->ptr = ptr;
      current->prev = next->prev;
      current->next = next;
      current->prev->next = current;
      next->prev = current;
    }

    const std::uint8_t *uncompressed_buffer_ptr = uncompressed_buffer;
    std::uint32_t buffer_size_2 = 0x8000;
    std::int32_t k = 0x7000;
    while (uncompressed_buffer_ptr < this->uncompressed_buffer_end)
    {
      std::uint8_t len;

      this->packets[3].total_length = 0;
      this->packets[2].total_length = 0;
      this->packets[1].total_length = 0;
      this->packets[0].total_length = 0;

      if (Pack_Z::EncodePacket(uncompressed_buffer_ptr, &this->packets[3]) && this->packets[3].total_length <= 540)
      {
        if (Pack_Z::EncodePacket(uncompressed_buffer_ptr, &this->packets[2]))
        {
          len = (this->packets[2].total_length <= this->packets[3].total_length) + 2;
          if (this->packets[len].total_length <= 300)
          {
            if (Pack_Z::EncodePacket(uncompressed_buffer_ptr, &this->packets[1]))
            {
              if (this->packets[1].total_length > this->packets[len].total_length)
                len = 1;

              if (this->packets[len].total_length <= 180)
              {
                Pack_Z::EncodePacket(uncompressed_buffer_ptr, &this->packets[0]);
                if (this->packets[0].total_length >= this->packets[len].total_length)
                  len = 0;
              }
            }
            else
            {
              len = 1;
            }
          }
        }
        else
        {
          len = 2;
        }
      }
      else
      {
        len = 3;
      }

      packet *v17 = &this->packets[len];
      ++v17->field_C;
      packet *v18 = v17;
      std::uint32_t flag = 0;
      for (std::uint32_t i = 0; i < v17->match_num; ++i)
      {
        if (v18->length >= 0)
          flag |= 0x80000000 >> i;
        v18 = (packet *)((char *)v18 + 4);
      }

      *reinterpret_cast<std::uint32_t *>(compressed_buffer_ptr) = _byteswap_ulong(flag | len);
      compressed_buffer_ptr += 4;

      packet *currentPacket = &this->packets[len];
      packet *pPacket = &this->packets[len];
      for (std::uint32_t i = 0; i < currentPacket->match_num; ++i)
      {
        if (pPacket->length == -1)
        {
          *compressed_buffer_ptr++ = pPacket->min_match_length;
        }
        else
        {
          *reinterpret_cast<std::uint16_t *>(compressed_buffer_ptr) = _byteswap_ushort(pPacket->min_match_length + (pPacket->length << (0xE - len)) - 1);
          compressed_buffer_ptr = compressed_buffer_ptr + 2;
        }
        pPacket = (packet *)((char *)pPacket + 4);
      }

      uncompressed_buffer_ptr += currentPacket->total_length;
      this->window_ptr = &this->window_ptr[currentPacket->total_length];
      if (this->window_ptr >= &this->window_buffer[0x8000])
        this->window_ptr = this->window_ptr - 0x8000;
      k -= currentPacket->total_length;
      if (k < 0)
      {
        std::uint32_t buffer_size_1 = std::min(buffer_size, buffer_size_2 + 0x1000U);
        for (std::uint32_t i = buffer_size_2; i < buffer_size_1; ++i)
        {
          const std::uint8_t *ptr = &this->uncompressed_buffer[i];
          std::uint32_t match_index = _byteswap_ushort(*reinterpret_cast<const std::uint16_t *>(ptr));
          Match *current = &this->window_buffer[i & 0x7FFF];
          Match *next = &this->matches[match_index];
          current->next->prev = root;
          current->ptr = ptr;
          current->prev = next->prev;
          current->next = next;
          current->prev->next = current;
          next->prev = current;
        }
        k += 0x1000;
        buffer_size_2 = buffer_size_1;
      }
    }
  }

  free(this->window_buffer);
  free(this->matches);

  this->compressed_size = compressed_buffer_ptr - compressed_buffer;
  *reinterpret_cast<std::uint32_t *>(&compressed_buffer[4]) = this->compressed_size;
  return this->compressed_size;
}

std::uint32_t flen(FILE *f)
{
  fseek(f, 0, SEEK_END);
  std::uint32_t len = ftell(f);
  fseek(f, 0, SEEK_SET);
  return len;
}

int main(int argc, char **argv)
{

  if (argc < 3)
    return 2;

  FILE *f = fopen(argv[1], "rb");
  if (f == 0)
    return 2;
  FILE *g = fopen(argv[2], "wb");
  if (g == 0)
    return 2;

  std::uint32_t inpsize = flen(f);
  std::uint8_t *inp = new std::uint8_t[inpsize];
  if (inp == 0)
    return 3;

  std::uint32_t outsize = inpsize * 2;
  std::uint8_t *out = new std::uint8_t[outsize];
  if (out == 0)
    return 3;

  inpsize = fread(inp, 1, inpsize, f);

  Pack_Z pack;
  std::uint32_t compressed_size = pack.EncodeRS(inp, out, inpsize, outsize);

  fwrite(out, 1, compressed_size, g);
}

```

```cpp
std::uint32_t lzss_fuel_compress(const std::uint8_t *uncompressed_buffer, std::uint32_t uncompressed_buffer_size, std::uint8_t *compressed_buffer, std::uint32_t compressed_buffer_size)
{
    // Coming Soon!
}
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