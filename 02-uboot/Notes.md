# Notes

## Task 1.1
A full clone downloads the entire history, which we don't need just to build one release. The shallow clone "--depth=1" with "--branch v2024.10" downloads only that one version, which saves time and disk space. A full clone matters when a newer commit breaks the system, and switching between older versions helps in debugging and identifying the problem.

## Task 1.2
Board architecture = 64 bit
defconfig = rpi_4_defconfig/rpi_arm64_defconfig

## Task 1.3 
The RPi4 needs the ARM64 toolchain because we chose a 64-bit U-Boot, and its Cortex-A72 CPU supports 64-bit mode. 
A 32-bit build would need the ARM32 toolchain instead.

I used the Bootlin toolchain (GCC 13.3.0, prefix aarch64-linux-). 
U-Boot runs without an operating system, so it only needs an AArch64 compiler. 

## Task 1.4 
make O=build rpi_arm64_defconfig expands the defconfig into a full .config inside build/. 
The source tree stays clean. 
Error encountered: typed 0=build instead  o=build, so the config landed in the source tree; fixed with "make mrproper".

## Task 1.5
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
saved it in "env.sh" so that i can esily source it in the terminal easily. 

## Task 1.6
The first part (bcm2711) is the Broadcom SoC used on the board: the chip containing the CPU, GPU and peripherals.
The second part (rpi-4-b) is the board model. RaspberryPi(rpi) + Model number(4) + Variant (b)
for Raspberry Pi 2b the dtb file "bcm2836-rpi-2-b.dtb" should be used. 

## Task 2.1
git clone --depth=1 --branch=master https://github.com/raspberrypi/firmware.git

## Task 2.2 
boot/:
bcm2711-rpi-4-b.dtb  fixup4.dat  overlays  start4.elf  u-boot.bin

boot/overlays:
disable-bt.dtbo

"bootcode.bin" is not necessary for RaspberryPi 4 because its job, the second-stage bootloader, is done by firmware stored in the on-board SPI EEPROM. Older models need the bootcode.bin

## Task 2.3
enable_uart=1           - Enabling the uart communication 
kernel=u-boot.bin       - Pointing to the file to load and start in the cores. 
arm_64bit=1             - Tells the CPU which mode to start in as it supports both 32/64 bit
dtoverlay=disable-bt    - disabling the bluetooth

## Task 2.4
/dev/sdb
## Task 2.5
Sync forces the data in ram to be written to the SD card
## Task 2.6
CMD: picocom -b 115200 /dev/ttyUSB0 --logfile uboot-boot.log
refer to uboot-boot.log for serial output



 
## Problem encountered and solved 
1. "make mrproper" must be run in the source tree whenever it has been "polluted" by an in-tree configure or build. That's a common real-world problem worth listing under problems solved.
