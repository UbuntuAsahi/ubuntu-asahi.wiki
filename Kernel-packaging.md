# Steps

1. Find Ubuntu kernel with the same base version in https://code.launchpad.net/~ubuntu-kernel
2. Rebase all the Asahi changes on top of that
3. Copy debian.asahi-arm directory from old ubuntu asahi kernel to this newly merged one
4. Update config as described in https://discourse.ubuntu.com/t/kernel-configuration-in-ubuntu/35857
5. Update debian/debian.env to point to debian.asahi-arm
6. Build, see https://discourse.ubuntu.com/t/how-to-build-your-own-ubuntu-concept-x-elite-kernel/49941 for some discussion on building kernels and config management

## WIP for tag [asahi-6.18.15-1](https://github.com/AsahiLinux/linux/releases/tag/asahi-6.18.15-1)

1. Find Ubuntu kernel with version 6.18.x in https://code.launchpad.net/~ubuntu-kernel  
   There is the "bridge-next" branch for resolute, which is based on 6.18.5:
   ```
   git clone --single-branch -b bridge-next https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute linux-ubuntu-resolute-bridge-next-6.18
   ```
2. Rebase all the Asahi changes on top of that:
   ```
   cd linux-ubuntu-resolute-bridge-next-6.18
   git remote add asahi https://github.com/AsahiLinux/linux.git
   git fetch asahi
   git checkout -b ubuntu-asahi-6.18.15-1 asahi-6.18.15-1
   git rebase -X ours bridge-next
   ```
3. Copy debian.asahi-arm directory from old ubuntu asahi kernel to this newly merged one:
   ```
   cd ..
   pull-ppa-source --ppa vpeixoto/asahi linux-asahi-arm noble
   cd ../linux-ubuntu-resolute-bridge-next-6.18
   cp -av ../linux-asahi-arm-6.17.0/debian.asahi-arm .
   ```
4. Update debian/debian.env to point to debian.asahi-arm:
   ```
   DEBIAN=debian.asahi-arm
   ```
5. Update config as described in https://discourse.ubuntu.com/t/kernel-configuration-in-ubuntu/35857
   ```
   fakeroot debian/rules clean updateconfigs
   ```
6. Build, see https://discourse.ubuntu.com/t/how-to-build-your-own-ubuntu-concept-x-elite-kernel/49941 for some discussion on building kernels and config management
   ```
   sudo apt install libtraceevent-dev libtracefs-dev libbpf-dev libpci-dev
   fakeroot ./debian/rules clean
   ./debian/rules updateconfigs
   fakeroot ./debian/rules binary-arm64-asahi-arm
   
   ```
