The [VehicleParams shared folder](https://1drv.ms/f/s!AuOJJHaxB0S3fg7Z6NF9P6T0yb8?e=OKMJjA) has some files that may help in reverse engineering VehiclesParam.tsc.

* VehiclesParam.xlsm - An Excel spreadsheet for tracking values, progress, and notes. The "Group related" note means that the parameters were used near each other. The "Unused?" note means that I wasn't able to get a breakpoint to hit for the parameter, but I can't categorically rule it out.
* FUEL.exe.c - My IDA Pro project exported as a C file. You can CTRL-f for "vp631" to find references to VehiclePP 631, for example. This can be useful for seeing how the parameter is used and which parameters are used near it.
* FUEL.exe.idb - My IDA Pro 7.5 SP3 database

The modder-facing documentation can be found in the [FMTK Read the Docs Vehicle Parameters entry](https://fmtk.readthedocs.io/en/latest/fuelvehicleparam.html).

The committed parameter buffers are stored in memory as compressed blobs; a vehicle's blob is decompressed when that vehicle is loaded. The compression used is [Asobo LZ Compression](https://github.com/widberg/fmtk/wiki/Asobo-LZ-Compression). This is presumably to save space in memory.