# open tasks

* change the mounts from recursive to only
  * /dev
  * /sys
  * /proc
  * /sys/firmware/efi/efivars
  * /run
  * /var/tmp
* dracut runs 2x in the installer
  * from kernel post-install
  * from dracut post-install
* add a [progressbar](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/progress) to the GUI 
* use systemd-nspawn instead of manual bind-mounts and chroots - see https://github.com/quantarion/debian-installer-script/blob/main/my_installer.sh
* allow download of LUKS key file
* add (configurable) CORS to the backend so that the frontend can be run from the web (e.g. github pages)
* run all scripts through [shellcheck](https://packages.debian.org/trixie/shellcheck)
* selection between systemd-networkd and network manager
* internationalization of the GUI
* save network manager configuration from the live system to the installed system to have wifi connected after the installation

## flatpack
from https://github.com/Anonymo/debian-installer/blob/master/installer-zfs-native-encryption.sh#L611C1-L629C3

    # Install Flatpak if requested
    if [ "${ENABLE_FLATPAK}" == "true" ]; then
        notify "Installing Flatpak"
        chroot ${target} apt-get install -y flatpak || exit 1
        if [ "${DESKTOP_ENVIRONMENT}" != "minimal" ]; then
            # Add Flathub repository
            chroot ${target} flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo || true
            
            # Install appropriate plugin for desktop environment
            case "${DESKTOP_ENVIRONMENT}" in
                "gnome")
                    chroot ${target} apt-get install -y gnome-software-plugin-flatpak || true
                    ;;
                "kde")
                    chroot ${target} apt-get install -y plasma-discover-backend-flatpak || true
                    ;;
            esac
        fi
    fi


# done
* ✓ select packages from backports individually - do not try to use pinning, just run apt install with -t *-backports [b296fe1c](https://github.com/r0b0/debian-installer/commit/b296fe1c5187e8e5317064620af267a25f655d76)
* ✓ make TPM optional - [897b861b](https://github.com/r0b0/debian-installer/commit/897b861be9349f078ef88ac533d61a776e94f588)
* ✓ use wayland in the installer - default in trixie
* ✓ `The CJS build of Vite's Node API is deprecated. See https://vite.dev/guide/troubleshooting.html#vite-cjs-node-api-deprecated for more details.` https://vueschool.io/articles/vuejs-tutorials/the-cjs-build-of-vites-node-api-is-deprecated/ - [1d0290a4](https://github.com/r0b0/debian-installer/commit/1d0290a45971e9216ea606d2d0a3f18eb4ca060c)
* ~~switch to python3-flask-sockets (included in debian) from flask-sock~~ maybe not, looks like it sucks
* ✓ use venv to install python dependencies  - [530384be](https://github.com/r0b0/debian-installer/commit/530384be0de34ff39996a3cc39739a5e26ea1cbd)
* ✓ switch to use same password for everything - [d78102d9](https://github.com/r0b0/debian-installer/commit/d78102d9a5a6d4f50b0127cd550db78af0d51bc3)
* ✓ error checking in installer.sh - [7d254ade](https://github.com/r0b0/debian-installer/commit/7d254ade2df98ee8f0997f65cd554f52f08fd281)
* ✓ use [mountpoint](https://man7.org/linux/man-pages/man1/mountpoint.1.html) to check if dir is mounted instead of grep /proc/mounts - [c70b7c42](https://github.com/r0b0/debian-installer/commit/c70b7c42419b07d4873fa9afe51ab39147d22136)
* ✓ review list of firmware packages; remove if not needed for installation; add if new was added to debian archives - [f8d2e478](https://github.com/r0b0/debian-installer/commit/f8d2e478da0e469f4bd11bc4b085f7a5f46ac9a2)
* ✓ use 19 as compression level - [1d0290a4](https://github.com/r0b0/debian-installer/commit/1d0290a45971e9216ea606d2d0a3f18eb4ca060c)
* ✓ ~~disable/~~ configure plasma 6 welcome center https://invent.kde.org/plasma/plasma-welcome#for-live-distributions - [1d0290a4](https://github.com/r0b0/debian-installer/commit/1d0290a45971e9216ea606d2d0a3f18eb4ca060c)
* ✓ instruct the user to shutdown, remove installation USB drive after the installation is finished successfully ~~(add a shutdown button to the GUI?)~~ - [772c2115](https://github.com/r0b0/debian-installer/commit/772c211530e6492818023f4fd9b0592b59ddad3d)
* ✓ use [deb822](https://manpages.debian.org/unstable/apt/sources.list.5.en.html) sources list - [ce59a085](https://github.com/r0b0/debian-installer/commit/ce59a085496272a24551e99f5c9ce31adb05583a)
* ✓ add [btrfsmaintenance](https://packages.debian.org/trixie/btrfsmaintenance) - [ce59a085](https://github.com/r0b0/debian-installer/commit/ce59a085496272a24551e99f5c9ce31adb05583a)
* ✓ support [nvidia-driver](https://wiki.debian.org/NvidiaGraphicsDrivers#Debian_12_.22Bookworm.22) [7cb503ee](https://github.com/r0b0/debian-installer/commit/7cb503ee6778d316f5de9d100cf858b97c10d023), [75022b5c](https://github.com/r0b0/debian-installer/commit/75022b5c51b9409806c8732096efcbfab59adc58)
* ✓ `dpkg --add-architecture i386` - [75022b5c](https://github.com/r0b0/debian-installer/commit/75022b5c51b9409806c8732096efcbfab59adc58)
* ✓ use apt autoremove - [45b6e921](https://github.com/r0b0/debian-installer/commit/45b6e921f770292ed9751fe550cd4308f49ab371)
* ✓ use [popcon](https://packages.debian.org/trixie/popularity-contest) - [34efe55c](https://github.com/r0b0/debian-installer/commit/34efe55c92f429b3fe651bf8afce3d490ffa40e7)
* ✓ `dracut[E]: Module 'systemd-cryptsetup' depends on module 'dm', which can't be installed` in make_image_2.sh [545ad2c1](https://github.com/r0b0/debian-installer/commit/545ad2c1d3eb58ea03a5dd5318622731733d5294)
* ✓ `BTRFS error (device vdb3): balance: mixed groups data and metadata options must be the same` in make_image_2.sh [545ad2c1](https://github.com/r0b0/debian-installer/commit/545ad2c1d3eb58ea03a5dd5318622731733d5294)
* ✓ rewrite the http backend from python to golang [c4dc6c16](https://github.com/r0b0/debian-installer/commit/c4dc6c16e745b3c272e68bfdfa483e8de576b212)
* ✓ add "device already encrypted" switch which would skip the luks encryption
* ✓ use btrfs send/receive instead of dd [18d0590c](https://github.com/r0b0/debian-installer/commit/18d0590c0b8cc1bd6c9eb7ac079eed213d6f819f)
* ✓ add instructions to set Swap Size to 0 to disable swap - [c99829be](https://github.com/r0b0/debian-installer/commit/c99829be9f5a33c671381c68d35b47e1391e6bd7)
* ✓ use [systemd-firstboot](https://www.freedesktop.org/software/systemd/man/latest/systemd-firstboot.html#) to set up basic stuff instead of trying to invent all the wheels - [ceaea26a](https://github.com/r0b0/debian-installer/commit/ceaea26a1181d0f46e9309ea00aaf007ffb46a9f)
* ✓ use [systemd-repart](https://www.freedesktop.org/software/systemd/man/latest/systemd-repart.html) ([file format](https://www.freedesktop.org/software/systemd/man/latest/repart.d.html)) instead of fdisk shenanigans - [e0183888](https://github.com/r0b0/debian-installer/commit/e0183888a41a10ac83e587bb2cd97e44f5e9a6e9)
* ✓ use [systemd-growfs](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html#x-systemd.growfs) instead of custom grow_installer_filesystem.service - [e0183888](https://github.com/r0b0/debian-installer/commit/e0183888a41a10ac83e587bb2cd97e44f5e9a6e9)
* ✓ do not assume partition numbering in make_installer_image*.sh
* ✓ locales
* ✓ hosts file
* ✓ switch to Unified Kernel Images
  * https://copyninja.in/blog/enable_ukify_debian.html
  * https://gist.github.com/volschin/cde92c5cbfc845abedfcec141df5e541
* ✓ **bug:** both `dracut` and `zz-systemd-boot` in `/etc/kernel/postinst.d` end up calling dracut so it runs 2x
  * https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1095646
* ✓ check why grub is installed and remove it - https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1086714
  * from the [debian wiki](https://wiki.debian.org/SecureBoot#Secure_Boot_setup_with_systemd-boot)