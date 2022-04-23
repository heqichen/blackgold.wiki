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

Make sure CONFIG_EXPORT=y

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12 menuconfig
# Select RT mode
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12 prepare
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j12
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=/home/q518489/heqichen/project/epc/output/v5.10.78.2-rt/modules/ modules_install -j12
```


## Build for nanopineo2 (H5) 
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12 prepare
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12 menuconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j12
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_MOD_PATH=/home/q518489/heqichen/project/epc/output/v5.10.78.2-rt/modules/ modules_install -j12






 IG_CC_VERSION_TEXT="arm-linux-gnueabihf-gcc (GNU Toolchain for the A-profil



# 2. Flash image into TF card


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