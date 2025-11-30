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

