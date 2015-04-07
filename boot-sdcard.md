# Creating a bootable "blessed" SD card


## Generating the boot0 / boot1

**You will need three tools to generate the FEX binaries**
* **cmd/cubie-fex2bin** - Convert the FEX to a bin
* **cmd/cubie-uboot-spl** - Generate the u-boot boot0 SPL blob
* **cmd/cubie-uboot** - Generate the u-boot boot1 blob

**Copy the CubieBoard FEX _(From the SDK?)_ to the working path**
* sudo cp ../../products/cb4/cb4-debian-server/sys_config.fex .

**Generate the FEX binaries**
* sudo cmd/cubie-fex2bin sys_config.fex sys_config.bin
* sudo cmd/cubie-uboot-spl u-boot-spl.bin sys_config.bin boot0
* sudo cmd/cubie-uboot u-boot-sun9iw1p1.bin sys_config.bin boot1

**Write the FEX binaries to the SD card**
* sudo dd if=boot0 of=/dev/sdX bs=1024 seek=8
* sudo dd if=boot1 of=/dev/sdX bs=1024 seek=19096