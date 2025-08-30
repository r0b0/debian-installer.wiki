# The Situation

When booting a debian system, the following components are executed:

1. Boot loader = shim + systemd-boot
2. Kernel
3. Initrd

They are all stored unencrypted on the UEFI System Partition (ESP).

The Trusted Platform Module chip (TPM) can be used to unlock keys to decrypt the encrypted root partition.

The boot components can be validated by checking their signatures:

1. Shim is signed by a Microsoft key, trusted by the UEFI firmware
2. Systemd-boot and the Kernel are signed by a Debian key, trusted by Shim
3. Initrd is generated locally on your PC and it is not signed

The above chain of trust is called Secure Boot and can be enabled in your PC firmware settings.

# The Problem

An attacked could modify the files in initrd and use it as an access point to your system.

# The Solution

Generate your own Machine Owner Key (MOK), enroll it with the UEFI firmware so that it is trusted.
Combine the kernel and initrd to a single Unified Kernel Image (UKI) and sign the image by the MOK.

The chain of trust is now:

1. Shim is signed by a Microsoft key, trusted by the UEFI firmware
2. Systemd-boot is signed by a Debian key, trusted by Shim
3. UKI = kernel + initrd is signed by MOK, trusted by the UEFI firmware

The above is chain of trust is called Fully Authenticated Boot and is available in [Opinionated Debian Installer](https://github.com/r0b0/debian-installer), an alternative Debian installer for laptops and workstation PCs.