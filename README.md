# device_xiaomi_organ-recovery

Recovery tree for this Xiaomi device
- Xiaomi Redmi Pad 2 Pro 5G (codename: `organ`) (2025)

## Device specifications
Device                  | Redmi Pad 2 Pro 5G
:-----------------------|:-------------------------------------
SoC                     | Qualcomm Snapdragon 7s Gen 4 (SM7635-AC)
Board                   | `organ` (`volcano` platform)
CPU                     | Octa-core (1x 2.7 GHz Cortex-A720 & 3x 2.4 GHz Cortex-A720 & 4x 1.8 GHz Cortex-A520)
GPU                     | Adreno 810
Memory                  | 8/12 GB RAM
Shipped Android Version | 15.0 (HyperOS 2)
Storage                 | 128/256 GB (UFS)
MicroSD                 | Yes
Battery                 | Non-removable Li-Po 12000 mAh
Display                 | 12.1" LCD, 120Hz, 1600x2560 (16:10)

## Checklist
- [ ] ADB
- [ ] Decryption
- [ ] Touchscreen
- [ ] FastbootD
- [ ] Flashing
- [ ] Correct UI offsets
- [ ] MTP
- [ ] Sideload
- [ ] Backups
- [ ] Filesystems/Mounts
- [ ] Slot switch
- [ ] Flashlight
- [ ] Custom splash

## Firmware base
This tree is based on the `flute` (Redmi Pad 2 Pro / Poco Pad M1) recovery
tree, adapted for `organ` (Redmi Pad 2 Pro 5G) using the device's own stock
kernel, vendor blobs, firmware and configuration files.

Stock firmware base: `OS3.0.303.0.WPXINXM` (India, Android 16 / HyperOS 3.0,
kernel `6.1.157-android14-11-g78a0a76cd7b7-ab15497637`), from Xiaomi's
`organ_in_global_images_OS3.0.303.0.WPXINXM_20261012.0000.00_16.0_in_1749ef3a7c.tgz`
(5,908,823,884 bytes, MD5 `1749ef3a7cb17033ce8fee5416638b68`).

The `.C07` suffix in the reported `OS3.0.303.0.WPXINXM.C07` build string is
the `mi_ext` extension version (`ro.mi.xms.version.incremental=C07` in
`mi_ext/etc/build.prop`); the OS incremental itself is
`OS3.0.303.0.WPXINXM`, so this package matches the Indian retail firmware.

Stock parity: `prebuilt/kernel` matches the Indian stock boot kernel. All 30
files in `recovery/root/vendor/firmware_mnt/image` match Indian `NON-HLOS.bin`
(24 were already unchanged from the EEA-based tree; the three `.b08` and three
`.mdt` GUID files were refreshed). All 144 same-path stock files under
`recovery/root` that map to the EEA stock images were compared against the
Indian images and match. In addition, the VINTF manifests
`android.hardware.boot.xml` and `vendor.qti.hardware.qseecom-service.xml` are
renamed copies of Indian stock manifests (`boot-service.qti.xml` and
`vendor.qti.hardware.qseecom@1.0-service.xml`). The remaining `recovery/root`
files are authored recovery scripts, configs and rc files, the 8 vendor rc
files adjusted for recovery, and the authored
`vendor/etc/vintf/manifest.xml`.

Firmware notes:
- The Indian `vendor_boot`/`vendor_dlkm` modules use vermagic
  `6.1.115 SMP preempt mod_unload modversions aarch64` while the stock kernel
  reports `6.1.157`. This is unchanged from EEA and is expected for GKI
  `modversions` modules; do not rewrite the module vermagic.
- The Indian DTB declares the USB controller at `a600000.ssusb` and the stock
  vendor property is `vendor.usb.controller=a600000.dwc3`. `init.recovery.usb.rc`
  therefore hardcodes `a600000.dwc3`; the generic `4e00000.dwc3` value in
  `vendor_boot` bootconfig is not the controller used by this board.

## How to build
The tree builds against the OrangeFox `fox_16.0` sources; OrangeFox provides a
guide to syncing and building recovery at this page
[here](https://wiki.orangefox.tech/dev/building).
For support with building, refer to
[their discord server](https://discord.gg/GpYTArw22N) after reading the
[rules](https://wiki.orangefox.tech/telegram_rules).

Build the `twrp_organ` target:

```shell
lunch twrp_organ-bp2a-eng && mka adbd recoveryimage
```

`vendorsetup.sh` restores executable bits for the recovery scripts and
vendor binaries at `lunch` time (Windows checkouts and GitHub web uploads often
store them as `0644`), so no manual `chmod` is needed before building.

### GitHub Actions
A manual workflow is provided at `.github/workflows/recovery-build.yml`,
adapted from `chkndrp/actions-recovery-builder`. Push the contents of this
device tree directory as the root of your own GitHub repository (do not commit
the parent `organ-recovery` folder), then open **Actions -> recovery-build ->
Run workflow**. Use git or GitHub Desktop for the push; `prebuilt/kernel`
(~34 MiB) is larger than the 25 MiB GitHub web upload limit.

Defaults: `SYNC_URL=https://gitlab.com/OrangeFox/sync.git`,
`MANIFEST_BRANCH=16.0`, `DEVICE_PATH=device/xiaomi/organ`, `DEVICE_NAME=organ`,
`DEVICE_VARIANT=organ`, `MAKEFILE_NAME=twrp_organ-bp2a`,
`BUILD_TARGET=recovery`. Leave `DEVICE_TREE_URL` and `DEVICE_TREE_BRANCH` empty
to use the repository and ref the workflow runs from, or set them to build a
different device tree repository/branch. The workflow restores the same
executable bits after cloning the tree.

The build job only runs when the repository owner dispatches it. Before
publishing a release, the workflow checks that a recovery image was produced
and that it fits within the 100 MiB (`104857600` bytes) `recovery` partition.
It uploads the output images and `sha256sums.txt` to a release tagged with the
device, OrangeFox branch, date, run number and run attempt.
