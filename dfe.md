The `dfe` file found in the root game directory is used by SecuROM, the copy protection the game uses. It is purportedly an encrypted archive of game data that is only accessible upon successfully authenticating ownership of the game.

The game itself does not appear to open the `dfe` file. `SecuLauncher.exe` has a string `%s\data_dfe_%08x%08x%08x%08x` which matches the [Tron: Evolution Mod Documentation on SecuROM's dfe files](https://tem.nekz.me/reversed/securom.html#data-file-encryption-dfe) but no files of this form are ever created. The game will launch and run fine without these files or `dfe`.

`SecuLauncher.exe` contains signatures for `zinflate_lengthStarts`, `zinflate_distanceStarts`, and `TEA encryption/decryption`, which matches the claims of [Hanzhiyun's (汉之云的) "CD-free", a victory for pirates?](https://blog.csdn.net/vbvan/article/details/2017780). It has the same decryption algorithm as on the [TEA Wikipedia page](https://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm), including the same constants. The string "inflate 1.2.2 Copyright 1995-2004 Mark Adler" is also in the binary.

DFA appears to be a different but related format. The [sokie/OpenDFA](https://github.com/sokie/OpenDFA) project is an open-source re-implementation of DFA.dll, compatible with DFA.dll version 2.1.0.3. Might be interesting, if not useful.

See also: [SecuROM](SecuROM)

## Decryption

A pure Python re-implementation of the `dfe` decryption code found in FUEL's `SecuLauncher.exe` is available as [`dfe_decrypt.py`](https://gist.github.com/widberg/5ee4639d11e3157500406139add0ba65#file-dfe_decrypt-py). It may work with other games, but I would expect that the `derive_dfe_record` function and various seed constants change per game/SecuROM version. I used this script to extract [FUEL's `dfe` contents](https://gist.github.com/widberg/5ee4639d11e3157500406139add0ba65). The contents are 6 TSC files. Some contain references to WALL-E, and some are alternate versions of TSC files found elsewhere in FUEL's game files.

Notably, there is no extra layer of encryption on the `data_dfe_*` files decrypted from `dfe` in FUEL. The [Tron: Evolution Mod's SecuROM page's Data File Encryption (DFE) section](https://tem.nekz.me/reversed/securom.html#data-file-encryption-dfe) claims that these `data_dfe_*` files are encrypted. I suspect that either the Tron game has added its own layer of encryption or this is a SecuROM version difference.

Writing the script itself took some doing, thanks to SecuROM virtualizing and obfuscating key pieces of functionality. I have a ton of notes on this, but it's really noisy right now and probably not worth cleaning up to publish anywhere since a lot has already been written about SecuROM by smarter people than I. If you really have a burning need for more SecuROM knowledge, I could be convinced to make a `securom-research` repository.

## More `dfe` Resources

### [Hanzhiyun's (汉之云的) "CD-free", a victory for pirates?](https://blog.csdn.net/vbvan/article/details/2017780)

[Xuan-Yuan Sword: The Cloud of Han](https://store.steampowered.com/app/1870140/XuanYuan_Sword_The_Cloud_of_Han/)  
[Xuanyuan Sword: Han Zhiyun](https://zh.wikipedia.org/zh-hans/%E8%BB%92%E8%BD%85%E5%8A%8D%E5%A4%96%E5%82%B3_%E6%BC%A2%E4%B9%8B%E9%9B%B2)  

The encrypted data of SecuRom is stored in dfe. It is first compressed using zlib, then encrypted using [TEA](https://en.wikipedia.org/wiki/Tiny_Encryption_Algorithm) ([Tencent QQ (腾讯QQ)](https://im.qq.com/index/) uses this algorithm to encrypt local message files), and finally a simple algorithm XOR is used. The dfe in Hanzhiyun contains 194 pieces of data, which totals 16979441 bytes after decompression.

### [Tron: Evolution Mod Documentation on SecuROM](https://tem.nekz.me/reversed/securom.html#data-file-encryption-dfe)

Check what SecuROM does with these files. They could just be useless garbage as they also seem to appear in different games with the exact same size.

### [neolurk wiki SecuROM](https://neolurk.org/wiki/SecuROM)

The dfe or dfa file are used to decrypt game data.

### [SecuRom Italian Error 9000](http://www.securom.com/message.asp?m=module&c=9000&l=it)

Error initializing DFE

### [Red Alert 3 Forum Error 9000](https://www.bleepingcomputer.com/forums/t/289907/ra3-error-9000-cant-run-it/)



### [SecuRom Technical Information & Features](http://www.vmicd.nl/library/SecuROM_PC_Technical_Facts_V3.2E.pdf)

Data Files  
SecuROMTM (version 7 or higher) also offers a security feature for data files. DFE (Data File Encryption) gives you the
opportunity to wrap several data files into one DFE container. These files then can only be accessed if the encrypted
executable file has been launched successfully. 
