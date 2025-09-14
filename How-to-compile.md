> Xerpi tutorial here https://gist.github.com/xerpi/5c60ce951caf263fcafffb48562fe50f \
> Compiled files for 3.63 https://github.com/FoolsHonor/trying-to-get-vita-linux-running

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
2. Install dependencies `sudo apt install -y build-essential git libncurses5-dev cpio unzip
3. Go to /opt dir `cd /opt`
4. Download arm toolchain `wget https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--glibc--bleeding-edge-2025.08-1.tar.xz` or go to https://toolchains.bootlin.com/, select arch armv7-eabihf and download bleeding-edge
5. Unpack toolchain `sudo tar -xf armv7-eabihf--glibc--bleeding-edge-2025.08-1.tar.xz` (check date in filename, maybe newer)
6. Update PATH `export PATH=/opt/armv7-eabihf--glibc--bleeding-edge-2025.08-1/bin:$PATH`

### Download and compile buildroot
1.Go to your working dir (e.g. home `cd ~`)
2. Download buildroot `git clone git://git.buildroot.net/buildroot && cd buildroot`
3. Set toolchain dir in buildroot if you download newer toolchain
 * make menuconfig
 * Navigate to Toolchain  --->
 * Properly set the Toolchain path, save and exit
4. Compile it make -j$(nproc)
