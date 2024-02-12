The [VehicleParams shared folder](https://1drv.ms/f/s!AuOJJHaxB0S3fg7Z6NF9P6T0yb8?e=OKMJjA) has some files that may help in reverse engineering VehicleParams.tsc.

* VehiclesParam.xlsm - An Excel spreadsheet for tracking values, progress, and notes.
* FUEL.exe.c - My IDA Pro project exported as a C file. You can CTRL-f for vp631 to find references to VehiclePP 631 for example.
* FUEL.exe.idb - My IDA Pro 7.5 SP3 database

The modder-facing documentation can be found in the [FMTK Read the Docs Vehicle Parameters entry](https://fmtk.readthedocs.io/en/latest/fuelvehicleparam.html).