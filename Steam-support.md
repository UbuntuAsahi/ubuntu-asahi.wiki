# Introduction

The instructions below are based on https://kernelpanik.net/vulkan_and_steam_on_ubuntu_asahi/ and should work on both 24.04 (noble) and 25.10 (plucky).
The page has been moved here in order to allow contribution from others.

# Updates

* 2025-11-30: The RootFS tarball includes Mesa 25.3.0 from kisak's PPA: https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa . Make sure to install Mesa from the same PPA locally in order to have the same version.
* 2025-11-14: The RootFS tarball includes Mesa 25.2.7 from kisak's PPA: https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa . Make sure to install Mesa from the same PPA locally in order to have the same version.
* 2025-11-03: The RootFS tarball has been updated to Ubuntu 25.10 (questing), which also works if the host system is Ubuntu 24.04. The RootFS tarball includes Mesa 25.2.6 from kisak's PPA: https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa . Make sure to install Mesa from the same PPA locally in order to have the same version.
* 2025-09-15: The following packages have been updated:
  * libkrun 1.15.1
  * virglrenderer 1.2.0

  The asahi & honeykrisp drivers are in upstream Mesa now. But existing Mesa packages in the Ubuntu default package repositories are still using older versions.

  The RootFS tarball includes Mesa 25.2.2 from kisak's PPA: https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa
Make sure to install Mesa from the same PPA locally in order to have the same version.
* 2025-07-21: FEX release 2507.1 fixes a regression in 2507 that caused Steam to not start anymore: https://github.com/FEX-Emu/FEX/releases/tag/FEX-2507.1

  The following packages have been updated:
  * libkrunfw 4.10.0
  * libkrun 1.14.0
  * muvm 0.4.1

  Ubuntu 25.04 (plucky) is supported now. All required packages have been released for plucky as well.
The RootFS tarball has been updated to Ubuntu 25.04, which also works if the host system is Ubuntu 24.04.
* 2025-06-26: FEX release 2506 seems to fix the problems with muvm / Steam of version 2502 and higher. You can unblock updates via "apt-mark unhold fex-emu-armv8.4".
* 2025-05-05: The following packages have been updated:
  * libkrun 1.11.2
  * muvm 0.4.1
  * passt 0.0~git20250217.a1e48a0-1asahi1.24.04

  Please note that FEX releases newer than 2502 don't work properly with muvm / Steam. I had to block updates via "apt-mark hold fex-emu-armv8.4"
2025-03-31: The following packages have been updated:
  * mesa 25.0.0~pre20250221
  * libxshmfence 1.3.3
  * libkrunfw 4.9.0
  * libkrun 1.10.1
  * muvm 0.3.1
  * steam 0.13-2
* 2024-12-17: Mesa 25.0.0~pre20241211-1asahi0.24.04 packages are available in the Ubuntu Asahi PPA now.
* 2024-12-13: In case you installed hidpipe and sommelier previously, you can remove both packages now.
hidpipe has been integrated into muvm and muvm defaults to x11bridge, not depending on sommelier anymore.

  For the FEX root filesystem you can download a prepared tarball here or build your own.

# Updated OpenGL & Vulkan drivers

To get an up to date Mesa version on Ubuntu 24.04 (noble) and 25.04 (plucky), you need to add kisak's Mesa PPA sudo add-apt-repository ppa:kisak/kisak-mesa && sudo apt update && sudo apt upgrade and should get:
"Mesa 25.2.6 - kisak-mesa PPA"

If new packages are not shown, then create /etc/apt/preferences.d/kisak with the following contents:
```
Package: *
Pin: release o=LP-PPA-kisak-kisak-mesa
Pin-Priority: 1001
```
On Ubuntu 25.10 (questing) Mesa has already been updated to 25.2.2, so you can choose to skip this. If you want to have the latest bugfixes from Mesa stable releases, you can also install Mesa from this PPA.

vulkaninfo should show Vulkan API and conformance version 1.4.x:
```
$ vulkaninfo --summary
...
Devices:
========
GPU0:
	apiVersion         = 1.4.318
	driverVersion      = 25.2.6
	vendorID           = 0x10005
	deviceID           = 0x0000
	deviceType         = PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU
	deviceName         = Apple M2 Pro (G14S B1)
	driverID           = DRIVER_ID_MESA_AGXV
	driverName         = Honeykrisp
	driverInfo         = Mesa 25.2.6 - kisak-mesa PPA
	conformanceVersion = 1.4.0.0
	deviceUUID         = 3707413d-f533-836a-de77-be4a659c5xxx
	driverUUID         = 2c451509-2027-7133-95b1-5274a701bxxx
...
```

# Ubuntu Asahi Gaming PPA

The packages for Steam, muvm and dependencies are not uploaded to the main Ubuntu Asahi PPA yet, so we'll have to add mine as well.
```
sudo add-apt-repository ppa:kaazoo/ubuntu-asahi-gaming
```
In order to make sure the newer packages are preferred, we'll also have to increase the priority of the PPA in /etc/apt/preferences.d/kaazoo:
```
Package: *
Pin: release o=LP-PPA-kaazoo-ubuntu-asahi-gaming
Pin-Priority: 1001
```

## Install Steam and dependencies
Installation from Ubuntu packages

Install steam, along with all dependencies:
```
$ sudo apt install steam
```

# FEX

Install FEX from their PPA:
```
$ sudo add-apt-repository ppa:fex-emu/fex
$ sudo apt install fex-emu-armv8.4
```

# FEX root fileystem

FEX needs a root filesystem based on the same Ubuntu release that is running locally, but with i386 and amd64 packages, in order to support 32 and 64 bit applications.
It's based on Ubuntu 25.10, which works on both 24.04 and 25.10 as host system.

You can download a tarball that I created or you build your own.

## Use prepared tarball

Last update: 2025-11-03

```
$ cd ~/Downloads
$ wget https://kernelpanik.net/content/images/Stage2_ubuntu-base-25.10-base-amd64.tar.gz
$ mkdir -p ~/.fex-emu/RootFS/Ubuntu_25_10
$ tar -xvzf Stage2_ubuntu-base-25.10-base-amd64.tar.gz -C ~/.fex-emu/RootFS/Ubuntu_25_10
```
Afterwards, run FEXConfig and select Ubuntu_25_10 as root FS.

## Build your own

A FEX root fs can be created with https://github.com/FEX-Emu/RootFS but needs to few customizations, in order to have the same mesa version in the VM as locally.

```
$ cd ~/Downloads
$ git clone https://github.com/kaazoo/RootFS.git
$ cd RootFS
$ ./build_image.py Configs/Ubuntu_25_10_asahi.json cache_dir rootfs_dir
$ rsync -av rootfs_dir/Stage1_RootFS/ ~/.fex-emu/RootFS/Ubuntu_25_10
```
Afterwards, run FEXConfig and select Ubuntu_25_10 as root FS.

# Launch Steam

Run a Python wrapper to start FEXBash inside muvm and execute Steam's launch script at ~/.local/share/fex-steam/steam-launcher/bin_steam.sh
```
$ steam
```
