> Xerpi tutorial here https://gist.github.com/xerpi/5c60ce951caf263fcafffb48562fe50f \
> Compiled files for 3.63 https://github.com/FoolsHonor/trying-to-get-vita-linux-running \
> [Video](https://www.youtube.com/watch?v=B0CdK8iSEXE) with booting linux with weston gui on 5.13 \
> [Video](https://www.youtube.com/watch?v=fdx3jG7fQsI) with neofetch on 5.13

# How to compile
## Windows
### Setup WSL
1. Run windows terminal and write `wsl --install` (I used Ubuntu)
2. Reboot PC
3. Open Ubuntu terminal and write `nano /etc/wsl.conf`
4. Insert \
`[interop]` \
`appendWindowsPath = false` \
5. Press ctrl + S
6. Close terminal, open windows terminal and write `wsl --shutdown'

### Setup linux
1. Open Ubuntu terminal and update repositories `sudo apt update`
2. Install dependencies `sudo apt install -y build-essential git libncurses5-dev cpio unzip flex bison`
3. Go to /opt dir `cd /opt`
4. Download arm toolchain `sudo wget https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--glibc--bleeding-edge-2025.08-1.tar.xz` or go to https://toolchains.bootlin.com/, select arch armv7-eabihf and download bleeding-edge
5. Unpack toolchain `sudo tar -xf armv7-eabihf--glibc--bleeding-edge-2025.08-1.tar.xz` (check date in filename, maybe newer)
6. Update PATH `export PATH=/opt/armv7-eabihf--glibc--bleeding-edge-2025.08-1/bin:$PATH`

### Download and compile buildroot
1. Go to your working dir (e.g. home `cd ~`)
2. Download buildroot `git clone git://git.buildroot.net/buildroot && cd buildroot` or from here `https://buildroot.org/downloads/` and `tar -xzf buildroot-2023.08.tar.gz` for example
3. Copy [xerpi's config](https://gist.githubusercontent.com/xerpi/ef487ec59a8246cb2823d007f5e8dfcb/raw/478a84b7257db1a01b8dd9b9f2809cfc1d919a16/.config) or [my config file](https://gist.github.com/Kamikoto232/a52adf2e0396af4af5d6408d0348df50) to file named `.config`. Must be `/buildroot/.config`
3. Set toolchain dir in buildroot if you download newer toolchain
- `make menuconfig`
- Navigate to Toolchain  --->
- Properly set the Toolchain path, save and exit
4. Compile it make -j$(nproc)
5. You should see `>>>   Generating filesystem image rootfs.cpio` stage when compiling finished

### Download and build Linux
1. Write `cd ..` and `git clone https://github.com/Kamikoto232/linux_vita.git`
2. Move rootfs.cpio.xz to linux_vita folder `cd linux_vita && cp ../buildroot/output/images/rootfs.cpio.xz`
3. Make defconfig `make ARCH=arm vita_defconfig`
4. For tune your kernel `make ARCH=arm menuconfig`
5. Build linux `make ARCH=arm CROSS_COMPILE=arm-linux- -j` \
This will generate `arch/arm/boot/zImage` and `arch/arm/boot/dts/vita/{vita1000.dtb,vita2000.dtb,pstv.dtb}`

# Problems
If Linux wont boot and stuck on "Jumping to linux" try other usb ports, compress zImage to zip archive, send it to `ux0:/linux/zImage.zip` and decopmpress it by vitashell. Also try send archive multiple times. \
Also disable all sd2vita plugins aka YAMT, with it linux stuck on `clk: disabling unused clocks` \
If anyway stuck, try again, idk but sometimes its works \

We dont have drm driver for startup new weston \
Maybe need compile older kernel (5.4-5.15) and buildroot 2023.08 with older toolchain for use fbdev backend \
[This](https://github.com/openpvrsgx-devgroup/linux_openpvrsgx) is repo may be helpful for to be gpu working