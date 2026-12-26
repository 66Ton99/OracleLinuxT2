# OracleLinuxT2

Out-of-tree Apple T2 support for Oracle Linux, assembled from open-source
components and tested on a 2019 16-inch MacBook Pro (`MacBookPro16,1`). The
project keeps its driver work in separate repositories and pins each one here
as a Git submodule.

## Project goals

- Make the built-in keyboard available early enough to enter an encrypted
  disk password.
- Support the Touch Bar display and backlight.
- Restore Wi-Fi with the Apple BCM4364 firmware.
- Provide usable pointer movement and physical clicks from the J152F trackpad.
- Keep the working **Oracle Linux T2 Experimental (modules only)** boot entry
  as a recovery option.
- Use loadable, out-of-tree modules. This project does not patch or replace
  the Linux kernel.

## Hardware and kernel status

The current target is the Intel MacBook Pro 16-inch 2019. Other T2 Mac models
have not been validated by this project.

| Component | Current state |
| --- | --- |
| Built-in keyboard | T2 BCE input modules are included. Keyboard input has been confirmed on the target machine. The bundle also documents the early-initramfs path needed for an encrypted disk prompt. |
| Touch Bar display and backlight | The `appletbdrm` and T2 Touch Bar modules are included. Sources compile against the listed kernels. Touch Bar gestures are not provided. |
| Wi-Fi | Uses the in-kernel `brcmfmac` driver and Apple BCM4364 firmware. The firmware extraction helper is included; firmware blobs are not stored in these repositories. Wi-Fi was confirmed working after firmware installation. |
| J152F trackpad | The working test path reads USB interface 02, endpoint `0x83`, and emits pointer and physical click events. A live test recorded 664 pointer-motion events and 16 button events. Multitouch gestures are not implemented. |
| J152F interface 00 path | Remains experimental and did not produce live pointer input in the recorded test. It is not the documented working pointer path. |

Module builds were checked against these installed Oracle Linux x86_64 kernel
trees:

- UEK `6.12.0-209.119.7.4.el10uek.x86_64`
- `6.12.0-264.29.1.el10_3.x86_64`

The existing **Oracle Linux T2 Experimental (modules only)** entry is kept as
the known-good backup. The endpoint `0x83` test worked on UEK. Its persistent
installer and future-kernel hook have been prepared, but have not yet been
run on the machine; persistent boot behavior therefore still needs validation.

## Repositories

| Submodule | Purpose | Pinned source |
| --- | --- | --- |
| [`components/KaiT2en-Fedora`](https://github.com/66Ton99/KaiT2en-Fedora/tree/codex/bcm4364-rom-ble-fix) | T2 BCE input, Touch Bar HID, and related T2 module sources | `codex/bcm4364-rom-ble-fix` at `d7d82f27b34e9a019c9db26d22473d492c909d6b` |
| [`components/appletbdrm`](https://github.com/66Ton99/appletbdrm) | Touch Bar DRM display module | `master` at `10ce156d5016954b87f66ab1a18331f72bdc6c08` |
| [`components/t2-experimental-drivers`](https://github.com/66Ton99/t2-experimental-drivers/tree/codex/oraclelinux-t2) | Oracle Linux build and install integration, firmware helper, and J152F endpoint `0x83` module | `codex/oraclelinux-t2` at `18743509ae30d615a7f43cdfd8b1e9ef579e7e65` |

The source forks retain their own commit history. The Oracle Linux integration
repository records the work in separate commits for the initial bundle,
interface diagnostics, the direct endpoint driver, its install hooks, and
documentation.

## Clone

Clone this repository together with the pinned component revisions:

```bash
git clone --recurse-submodules https://github.com/66Ton99/OracleLinuxT2.git
cd OracleLinuxT2
```

If the repository was cloned without submodules, initialize them with:

```bash
git submodule update --init --recursive
```

The submodule entries pin exact commits, so a clone gets the revisions
documented above instead of silently following a moving branch.

## Use on Oracle Linux

Read the component guide before installing system-wide modules:

```text
components/t2-experimental-drivers/README.md
```

The T2 bundle's `install.sh` builds out-of-tree modules for the available
kernel development trees and prepares its separate experimental boot entry.
It leaves the current default boot entry in place. The bundle also documents
Wi-Fi firmware extraction and the early keyboard path.

To test the J152F interface 02 pointer path without making it persistent:

```bash
cd components/t2-experimental-drivers
sudo ./helpers/test-j152f-interface2.sh
```

To install the endpoint `0x83` module for installed kernels and register its
future-kernel hook and normal-boot service, see the helper's instructions:

```bash
sudo ./helpers/install-j152f-endpoint83.sh
```

That helper is designed to leave GRUB and initramfs files untouched and to
skip the experimental backup entry. Its persistent behavior has not yet been
verified on the target machine. Remove the installation with:

```bash
sudo ./helpers/install-j152f-endpoint83.sh --remove
```

## Source and licensing

This aggregator contains documentation and Git submodule references; driver
source stays in the component repositories. Each component keeps its own
license and notices. Review the license files in each submodule before
redistributing a component. Apple firmware is not included; obtain it through
the documented Linux Recovery extraction workflow.

## Known limits

- Only `MacBookPro16,1` has been exercised so far.
- The endpoint `0x83` module provides pointer movement and physical clicks,
  not multitouch gestures.
- The endpoint `0x83` persistent install and future-kernel hook still need a
  live boot test.
- Bluetooth's optional `hci_bcm4377` module is not present in the tested
  Oracle Linux kernel; its absence does not prevent BCM4364 Wi-Fi operation.
