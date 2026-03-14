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
1. Rebase all the Asahi changes on top of that:
   ```
   cd linux-ubuntu-resolute-bridge-next-6.18
   git remote add asahi https://github.com/AsahiLinux/linux.git
   git fetch asahi
   git checkout -b ubuntu-asahi-6.18.15-1 asahi-6.18.15-1
   git rebase -X ours bridge-next
   ```
1. Fix `security/apparmor/lsm.c`:
   ```
   diff --git a/security/apparmor/lsm.c b/security/apparmor/lsm.c
   index 8d2ba2beaa62..fc4e4a3ca7c6 100644
   --- a/security/apparmor/lsm.c
   +++ b/security/apparmor/lsm.c
   @@ -697,6 +697,7 @@ static int common_file_perm(const char *op, struct file *file, u32 mask)
    {
           struct aa_label *label;
           int error = 0;
   +       bool needput;
 
           label = __begin_current_label_crit_section(&needput);
           error = aa_file_perm(op, current_cred(), label, file, mask, false);
   @@ -712,7 +713,7 @@ static int apparmor_file_receive(struct file *file)
 
    static int apparmor_file_permission(struct file *file, int mask)
    {
   -       return common_file_perm(OP_FPERM, file, mask, true);
   +       return common_file_perm(OP_FPERM, file, mask);
    }
 
    static int apparmor_file_lock(struct file *file, unsigned int cmd)
   ```
1. Copy `debian.asahi-arm` directory from old Ubuntu Asahi kernel to this newly merged one:
   ```
   cd ..
   pull-ppa-source --ppa vpeixoto/asahi linux-asahi-arm noble
   cd ../linux-ubuntu-resolute-bridge-next-6.18
   cp -av ../linux-asahi-arm-6.17.0/debian.asahi-arm .
   ```
1. Update `debian/debian.env` to point to `debian.asahi-arm`:
   ```
   DEBIAN=debian.asahi-arm
   ```
1. Update kernel major version in `debian.asahi-arm/variants`:
   ```
   -6.18
   ```
1. Update config as described in https://discourse.ubuntu.com/t/kernel-configuration-in-ubuntu/35857
   ```
   fakeroot debian/rules clean updateconfigs
   ```
1. Add changelog entry in `debian.asahi-arm/changelog`:
   ```
   linux-asahi-arm (6.18.0-1001.1) noble; urgency=medium

     * Bump to asahi-6.18.15-1
     * Build for noble

    -- Andreas Schröder <andreas@kernelpanik.net>  Wed, 12 Mar 2026 00:18:00 +0100
   ```
1. Build, see https://discourse.ubuntu.com/t/how-to-build-your-own-ubuntu-concept-x-elite-kernel/49941 for some discussion on building kernels and config management
   ```
   sudo apt install libtraceevent-dev libtracefs-dev libbpf-dev libpci-dev libaudit-dev libcap-dev libdebuginfod-dev libiberty-dev libnewt-dev libnuma-dev libunwind8-dev pahole bindgen-0.71 rust-1.89-all rust-1.89-src
   export PATH=/lib/bindgen-0.71/bin:/usr/lib/rust-1.89/bin:$PATH
   fakeroot make rustavailable
   fakeroot ./debian/rules clean
   ./debian/rules updateconfigs
   fakeroot ./debian/rules binary-asahi-arm
   ```
1. Install packages and test booting the new kernel:
   ```
   sudo apt install ../linux-buildinfo-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb ../linux-image-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb ../linux-modules-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb
   ```
1. Investigate why headers and tools can't be installed:
   ```
   sudo apt install ../linux-headers-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb ../linux-tools-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb
   Reading package lists... Done
   Building dependency tree... Done
   Reading state information... Done
   Note, selecting 'linux-headers-6.18.0-1001-asahi-arm' instead of '../linux-headers-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb'
   Note, selecting 'linux-tools-6.18.0-1001-asahi-arm' instead of '../linux-tools-6.18.0-1001-asahi-arm_6.18.0-1001.1_arm64.deb'
   Some packages could not be installed. This may mean that you have
   requested an impossible situation or if you are using the unstable
   distribution that some required packages have not yet been created
   or been moved out of Incoming.
   The following information may help to resolve the situation:

   The following packages have unmet dependencies:
    linux-headers-6.18.0-1001-asahi-arm : Depends: linux-asahi-arm-headers-6.18.0-1001 but it is not installable
    linux-tools-6.18.0-1001-asahi-arm : Depends: linux-asahi-arm-tools-6.18.0-1001 but it is not installable
   E: Unable to correct problems, you have held broken packages.
   ```