# Steam OS initial guide

This guide explains the steps to flash SteamOS, and steps to build kernel
(or other recipes) for SteamOS.

## Install SteamOS

Valve has a public server hosting their weekly/monthly build here:
https://steamdeck-images.steamos.cloud/steamdeck/

Currently they have three build versions: 3.7 (Stable), 3.8 (Beta) and
3.9 (probably this is Bleeding edge).

### Hardware Requirement

- Tested with LNL. RPL doesn't work (infinite reboot loop)
- There MUST be at least one NVME.
- Running in virtual machine also works as SteamOS kernel ships with virtio drivers

Sample QEMU parameters to run SteamOS:
```
sudo qemu-system-x86_64 \
        -drive file=/usr/share/OVMF/OVMF_CODE_4M.fd,if=pflash,format=raw,unit=0,readonly=on \
        -drive file=/usr/share/OVMF/OVMF_VARS_4M.fd,if=pflash,format=raw,unit=1,snapshot=on,readonly=off \
        -machine q35 -m 16G -smp 16 -cpu host -enable-kvm -monitor stdio \
        -drive file=/path/to/raw/image,format=raw,if=none,id=drive0 -device nvme,serial=deadbeef,drive=drive0 \
        -netdev bridge,id=net0,br=br0 -device virtio-net-pci,netdev=net0 \
        -display vnc=:1
```

Above requires a bridge network named `br0` on KVM host. Adjust per your network environment.

### Find build from Valve server
We will use 3.8 at this time. It is recommended to use the build
**with repair image** in it. At the time of the writing, that build was:
https://steamdeck-images.steamos.cloud/steamdeck/20251027.1000/

There is also build ending in *1100* which was OOBE (out-of-the-box experience)
version. Ignore that for now.

You may find two types of images in these builds:
- disk raw images (**.img.zst**)
- repair images (not all builds have it. **repair-xx.img.zip**)

The difference between these two is that the repair images
flash your nvme with A/B partition disk layout, while the raw image
does not. But both of them shall boot.

### Flash image (img.zst)

For raw image, `dd` directly to an NVME (it must be an NVME,
and it must be listed as /dev/nvme0n1 on the target machine)
```
sudo apt install zstd
unzstd xxx.img.zst
sudo dd if=img of=/dev/nvme0n1 status=progress oflag=sync bs=128M

# No need to extend the file system. The image uses btrfs autogrow.
# So it takes a bit of time on first boot, and the last partition
# grows to the entire disk.
```

For repair image, `dd` to a USB stick
```
sudo dd if=img of=/dev/sdX status=progress oflag=sync bs=128M
```
Boot to USB and follow instructions to install SteamOS.

## Boot SteamOS

Depending on the image, you may boot to either Steam Big picture UI, or
desktop mode.

If you're in Steam Big Picture mode and would like to switch to desktop,
click Steam on bottom left -> Power -> Switch to desktop mode.

Desktop mode is just Arch Linux with KDE Plasma.

Known issues:
- Mouse movement in Steam Big Picture mode will blur the screen. Press
Up/Down/Left/Right key to make it normal.
- Public network is required if Steam requires you to do first-time
initialization. Internal network with proxy works after this.

### Enable SSH service

First setup passwd if you have not done so
```
passwd
```

Then
```
sudo systemctl start sshd

# Start sshd by default from next boot
sudo systemctl enable sshd
```

### Unlock SteamOS and install packages

If you'd like to install packages to SteamOS, unlock it first
```
sudo steamos-readonly disable
```

After that you may install packages using Arch Linux package
manager `pacman`:
```
sudo pacman -S <pkgname>
```

### Setup proxy for pacman

Pacman does not ship with proxy configuration.
It instead uses environment variables for proxy.

```
# Edit ~/.bashrc to append below
export http_proxy=http://child-prc.intel.com:913
export https_proxy=http://child-prc.intel.com:913
```
But above environment variables are not preserved through `sudo` command.
You can either execute with `sudo -E` to preserve environment variables,
or make it automatic:
```
sudo visudo
```
And append below line
```
Defaults env_keep += "http_proxy https_proxy"
```

## Build package for SteamOS

SteamOS packages are Arch Linux packages, and most of them are open-source
(Steam client and some 3rd party drivers are closed-source).

Arch Linux packages are built with Arch Linux package build system:
https://wiki.archlinux.org/title/Arch_build_system

SteamOS source code can be located here:
https://steamdeck-packages.steamos.cloud/archlinux-mirror/jupiter-main/os/x86_64/

### Pacman-key init

First initialize pacman-key:
```
sudo pacman-key --init
sudo pacman-key --populate archlinux holo
```

### Example: Kernel build

SteamOS can be used directly as build host. Arch Linux container can be used too
but is not verified for component that has dependencies for Steam specific packages.

Download kernel source from: https://steamdeck-packages.steamos.cloud/archlinux-mirror/jupiter-main/os/x86_64/linux-neptune-616-6.16.12.valve2-1-x86_64.pkg.tar.zst

Install necessary depencencies
```
sudo pacman -S base-devel pkgtool devtools
```

Untar
```
tar xvf xxx.tar.zst
```

And you'll get root directory of Arch Linux Package build that looked like this
```
/path/to/build/dir/+
                   +--archlinux-linux-neptune
                   +--config
                   +--config-neptune
                   \__PKGBUILD
```


- `PKGBUILD` specifies the git repo, commit, SHA256, and potentially some build instructions.
- `config` is standard Arch Linux configs which should NOT be modified.
- `config-neptune` is a kconfig overlay that modifies `config` (these configs will
- `archlinux-linux-neptune` is a bare git repo (you can think of it as a remote github mirror, that can be directly cloned by `git clone /path/to/archlinux-linux-neptune`). This
is not necessary if we'd like to build from our own source, as PKGBUILD script can fetch
from network if we specify the github link.

Adjust PKGBUILD if necessary. Then build with

```
makepkg -s
```

The output is produced as `*.pkg.tar.zst`.

To install these packages
```
sudo pacman -U xxx.pkg.tar.zst
```

### SteamOS GRUB configuration

SteamOS has a customized GRUB. Below are possible places to edit GRUB settings
- `/etc/default/grub` standard place to add kernel command lines.
- `/etc/default/grub-steamos` SteamOS specific settings
- `/etc/grub.d/00-headers` Steam Env settings

Remember to do this after editing above files to flush the change
```
sudo update-grub
```