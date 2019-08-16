# Frequently Asked Questions
Follow the fixes in order, and if it doesn't work, [open an issue](https://github.com/InfinityGhost/TabletDriver/issues/new).

### I get the error "MSVCP140.dll and VCRUNTIME140.dll not found"
* Follow the first step of the [installation instructions](https://github.com/hawku/TabletDriver/blob/master/README.md#installation).

### The console displays "Can't open VMulti device!"
* Install the [VMulti drivers](https://1drv.ms/u/s!AqVZH0zSvgHkhNZjZUb-rm2I8OT3Mg?e=OrB8bN).
* Exit XP Pen driver (Pentabletservice.exe) if it exists.

### It detects my tablet but does not react to tablet inputs
* Restart the driver.
* Make sure that other Tablet drivers are not active while TabletDriver is open.
* Try reinstalling the VMulti drivers:
   1. Exit TabletDriver
   2. Download and extract [VMulti.zip](https://1drv.ms/u/s!AqVZH0zSvgHkhNZjZUb-rm2I8OT3Mg?e=OrB8bN)
   3. Run `remove_vmulti_driver.bat`
   4. Once that completes, run `install_vmulti_driver.bat`