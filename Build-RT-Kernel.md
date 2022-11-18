# 1. download armbian image

-- NanoPI Neo --

https://www.armbian.com/nanopi-neo/

-- NanoPI Neo 2 --

https://www.armbian.com/nanopi-neo-2/

Since Linux kernel 5.10 is LTS, I download  [https://armbian.hosthatch.com/archive/nanopineo/archive/Armbian_20.11.10_Nanopineo_focal_current_5.10.4.img.xz](https://armbian.hosthatch.com/archive/nanopineo/archive/Armbian_20.11.10_Nanopineo_focal_current_5.10.4.img.xz)

# 2. Prepare source code
1. Armbian source

[https://github.com/armbian/build.git](https://github.com/armbian/build.git)

2. Linux Kernel source

[https://mirrors.bfsu.edu.cn/git/linux-stable.git](https://mirrors.bfsu.edu.cn/git/linux-stable.git)

3. Preemption RT Patch

[https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/)


# 3. Building Kernel
All work will based on Linux kernel Version 5.10.78

## Checkout linux source code
```
> cd linux-stable
> git checkout tags/v5.10.78 -b v5.10.78
```

## Apply the patch
Copy ```patch/kernel/archive/sunxi-5.10/``` from armbian build folder.

Be careful, apply series.conf first, then patch other patches, and finally apply RT patch

## copy the config file
from image or from ```config/kernel/linux-sunxi-legacy.config``` to liunx-stable/.config for H3

from image or from ```config/kernel/linux-sunxi64-legacy.config``` to linux-stable/.config for H5

## Build for nanopineo (H3)

Make sure ```CONFIG_EXPORT=y``` in ```.config```

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12 menuconfig
# Select RT mode
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12 prepare
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=/home/heqichen/heqichen/projects/epc/output/nanopineo/mod/ modules_install -j12
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_HDR_PATH=/home/heqichen/heqichen/projects/epc/output/nanopineo/header/ headers_install -j12
```
```zImage``` will generated at linux-stable/arch/arm/boot
```System.map``` will generated at linux-stable/

## Build for nanopineo2 (H5) 
Make sure ```CONFIG_EXPORT=y``` in ```.config```
```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12 menuconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12 prepare
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_MOD_PATH=/home/heqichen/heqichen/projects/epc/output/nanopineo2/mod/ modules_install -j12
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_HDR_PATH=/home/heqichen/heqichen/projects/epc/output/nanopineo2/header/ headers_install -j12
```

Increase I2C clock frequency to 400kHz. (Default freq is 100kHz which is too slow for my application)

Modify ```arch/arm/boot/dts/sunxi-h3-h5.dtsi```: in ```i2c0: i2c@1c2ac00``` section, add one line below:
```
clock-frequency = <0x61A80>;
or
clock-frequency = <400000>;
```
then re-compile the dtbs
```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- dtbs
```
replace the ```arch/arm64/boot/dts/allwinner/sun50i-h5-nanopi-neo2-v1.1.dtb``` in /boot in image



# 4. Flash the SD card
then, using this SDCARD boot or resize the partition. or the file is too large for the partition

copy linux image, system.map and modules to corresponding folder. 

modules to '''/lib/modules/'''

headers to '''/usr/include/'''


Now the RT patch is finished.


edit ```/boot/armbianEnv.txt```

modify ```overlays``` to 
```
overlays=usbhost1 usbhost2 spi-spidev i2c0 i2c1
```

add a new line for ```param_spidev_spi_bus```
```
param_spidev_spi_bus=0
```








# Reference

| Linux Distribution | Version | Code |
|--------------------|---------|------|
| Ubuntu | 20.04 LTS | Focal Fossa |
| Ubuntu | 18.04 LTS | Bionic Beaver |
| Debian | 3.0 | Woody |
| Debian | 3.1 | Sarge |
| Debian | 4.0 | Etch |
| Debian | 5.0 | Lenny |
| Debian | 6.0 | Squeeze |
| Debian | 7 | Wheezy |
| Debian | 8 | Jessie |
| Debian | 9 | Stretch |
| Debian | 10 | Buster |
| Debian | 11 | Bullseye |
| Debian | 12 | Bookworm |


## Testing
[https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start#installation](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start#installation)

[https://rt.wiki.kernel.org/index.php/RT_PREEMPT_HOWTO](https://rt.wiki.kernel.org/index.php/RT_PREEMPT_HOWTO)