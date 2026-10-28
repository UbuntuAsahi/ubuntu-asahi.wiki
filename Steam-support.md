# Introduction

The instructions below are based on https://kernelpanik.net/vulkan_and_steam_on_ubuntu_asahi/ and should work on 26.04 (resolute), 25.10 (questing) and 24.04 (noble).
The page has been moved here in order to allow contribution from others.

**Note:** As of 2026-06-07 new package versions will only be provided for 26.04 (resolute), as it's lots of extra effort to satisfy the build dependencies on older Ubuntu releases.

# Updates
* 2026-10-28: The following packages have been updated:
  * libkrunfw 5.6.2
  * libkrun 1.19.7
  * muvm 0.7.0
  * steam-arm64 0.03
* 2026-08-28: The following packages have been updated:
  * libkrunfw 5.5.0
  * libkrun 1.19.4
* 2026-07-21: A new package "steam-arm64" has been added, which is based on the arm64 variant of Steam.  
Can be installed in parallel to the previous "steam" package. Run Steam with "steam-arm64" command.  
On first run GE-Proton arm64 version 11-1 will be installed and should be selected in game settings for compatibility. It also bundles FEX, so you don't necessarily need to install FEX yourself anymore.
* 2026-07-05: The RootFS tarball includes Mesa 26.1.4 from kisak's PPA.
* 2026-06-07: The following packages have been updated:
  * muvm 0.6.0
* 2026-05-31: The RootFS tarball has been updated to Ubuntu 26.04 (resolute) and Mesa 26.1.1 from kisak's PPA.
* 2026-05-01: The RootFS tarball includes Mesa 26.0.6 from kisak's PPA.
* 2026-03-01: The RootFS tarball includes Mesa 26.0.1 from kisak's PPA.
* 2026-02-11: The RootFS tarball includes Mesa 25.3.5 from kisak's PPA.
* 2026-02-09: The following packages have been updated:
  * libkrunfw 5.2.0
  * libkrun 1.17.2
  * muvm 0.5.0
* 2025-11-30: The RootFS tarball includes Mesa 25.3.0 from kisak's PPA.
* 2025-11-14: The RootFS tarball includes Mesa 25.2.7 from kisak's PPA.
* 2025-11-03: The RootFS tarball has been updated to Ubuntu 25.10 (questing), which also works if the host system is Ubuntu 24.04 (noble).

  The RootFS tarball includes Mesa 25.2.6 from kisak's PPA.
* 2025-09-15: The following packages have been updated:
  * libkrun 1.15.1
  * virglrenderer 1.2.0

  The asahi & honeykrisp drivers are in upstream Mesa now. But existing Mesa packages in the Ubuntu default package repositories are still using older versions.

  The RootFS tarball includes Mesa 25.2.2 from kisak's PPA.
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
* 2025-03-31: The following packages have been updated:
  * mesa 25.0.0~pre20250221
  * libxshmfence 1.3.3
  * libkrunfw 4.9.0
  * libkrun 1.10.1
  * muvm 0.3.1
  * steam 0.13-2

# Updated OpenGL & Vulkan drivers

To get an up to date Mesa version on Ubuntu 24.04 (noble), you need to add kisak's Mesa PPA:
```
$ sudo add-apt-repository ppa:kisak/kisak-mesa
$ sudo apt update
$ sudo apt upgrade
```

If new packages are not shown, then create `/etc/apt/preferences.d/kisak` with the following contents:
```
Package: *
Pin: release o=LP-PPA-kisak-kisak-mesa
Pin-Priority: 1001
```
On Ubuntu 25.10 (questing) Mesa has already been updated to 25.2.2, which offers already GPU support for M1 and M2, so you can choose to skip this. If you want to have the latest bugfixes from Mesa stable releases, you should install Mesa from this PPA.

vulkaninfo should show Vulkan API and conformance version 1.4.x:
```
$ vulkaninfo --summary
...
Devices:
========
GPU0:
	apiVersion         = 1.4.328
	driverVersion      = 25.3.0
	vendorID           = 0x10005
	deviceID           = 0x0000
	deviceType         = PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU
	deviceName         = Apple M2 Pro (G14S B1)
	driverID           = DRIVER_ID_MESA_AGXV
	driverName         = Honeykrisp
	driverInfo         = Mesa 25.3.0 - kisak-mesa PPA
	conformanceVersion = 1.4.0.0
	deviceUUID         = 3707413d-f533-836a-de77-be4a659c5xxx
	driverUUID         = 2c451509-2027-7133-95b1-5274a701bxxx
...
```

# Ubuntu Asahi Gaming PPA

The packages for Steam, muvm and dependencies are not uploaded to the main Ubuntu Asahi PPA yet, so we'll have to add the Ubuntu Asahi Gaming PPA as well:
```
$ sudo add-apt-repository ppa:kaazoo/ubuntu-asahi-gaming
```
In order to make sure the newer packages are preferred, we'll also have to increase the priority of the PPA in `/etc/apt/preferences.d/kaazoo`:
```
Package: *
Pin: release o=LP-PPA-kaazoo-ubuntu-asahi-gaming
Pin-Priority: 1001
```

## Install Steam and dependencies

Install steam, along with all dependencies:
```
$ sudo apt install steam socat
```

# FEX

FEX is an emulator that can run x86 software on arm64 hardware.

Install FEX from their PPA:
```
$ sudo add-apt-repository ppa:fex-emu/fex
$ sudo apt install fex-emu-armv8.4
```

# FEX root fileystem

FEX needs a root filesystem based on the same Ubuntu release that is running locally, but with i386 and amd64 packages, in order to support 32 and 64 bit applications.
It's based on Ubuntu 26.04, which works on 24.04, 25.10 and 26.04 as host system.

You can download a tarball that I created or you build your own.

## Use prepared tarball

```
$ cd ~/Downloads
$ wget https://kernelpanik.net/content/images/Stage2_ubuntu-base-26.04-base-amd64.tar.gz
$ mkdir -p ~/.fex-emu/RootFS/Ubuntu_26_04
$ tar -xvzf Stage2_ubuntu-base-26.04-base-amd64.tar.gz -C ~/.fex-emu/RootFS/Ubuntu_26_04
```
Afterwards, run FEXConfig and select `Ubuntu_26_04` as root FS.

## Build your own

A FEX root fs can be created with https://github.com/FEX-Emu/RootFS but needs to few customizations, in order to have the same mesa version in the VM as locally.

```
$ cd ~/Downloads
$ git clone https://github.com/kaazoo/RootFS.git
$ cd RootFS
$ ./build_image.py -disable-kvm Configs/Ubuntu_26_04_asahi.json cache_dir rootfs_dir
$ rsync -av rootfs_dir/Stage1_RootFS/ ~/.fex-emu/RootFS/Ubuntu_26_04
```
Afterwards, run FEXConfig and select `Ubuntu_26_04` as root FS.

# Launch Steam

The `steam` command is actually a Python wrapper to start FEXBash inside muvm and execute Steam's launch script at ~/.local/share/fex-steam/steam-launcher/bin_steam.sh
```
$ steam
```
