# Steps

1. Find Ubuntu kernel with the same base version in https://code.launchpad.net/~ubuntu-kernel
2. Rebase all the Asahi changes on top of that
3. Copy debian.asahi-arm directory from old ubuntu asahi kernel to this newly merged one
4. Update config as described in https://discourse.ubuntu.com/t/kernel-configuration-in-ubuntu/35857
5. Update debian/debian.env to point to debian.asahi-arm
6. Build, see https://discourse.ubuntu.com/t/how-to-build-your-own-ubuntu-concept-x-elite-kernel/49941 for some discussion ob building kernels and config management