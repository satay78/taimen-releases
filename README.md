# taimen-releases

Unofficial ROM builds for the Google Pixel 2 XL (`taimen`) only. Not for the Pixel 2 (`walleye`) or any other phone.

## LineageOS 23.2 (Android 16)

Downloads: [Releases](https://github.com/satay78/taimen-releases/releases) (mirror: [SourceForge](https://sourceforge.net/projects/android-revival/files/taimen/lineage-23.2/))

SourceForge files for Pixel 2 XL:

- [ROM ZIP](https://sourceforge.net/projects/android-revival/files/taimen/lineage-23.2/lineage-23.2-20261227-UNOFFICIAL-satay78-taimen.zip/download)
- [SHA256SUMS](https://sourceforge.net/projects/android-revival/files/taimen/lineage-23.2/SHA256SUMS/download)

Do not use the project-wide Download Latest Version button. It can select a build for another device.

**Working:** Wi-Fi, Bluetooth (scanning, audio and pairing via Settings), camera (photo and video), audio (speaker and microphone), GPS, SMS (send and receive), mobile data and Active Edge

Outgoing call connected; incoming call answered with the screen locked.

**Not verified:** Call audio (including Bluetooth), VoLTE, NFC tags and fingerprint enrolment

**Known issues:**
- Fingerprint setup: PIN may not save. Check that unlocking requires your PIN before relying on it.
- Incoming call with the screen unlocked: no answer controls.
- Settings may freeze.
- Quick Settings > Add new device is unresponsive. Use Settings > Connected devices > Pair new device.

### Install (clean flash)

This erases the phone. Before any firmware, bootloader, recovery, wipe or repartition steps, follow these preparations. If the phone is managed by an organization, follow its administrator's instructions.

1. Back up your data off the phone and verify that you can access or restore the data from that backup.
2. Verify that you can sign in to each Google account from another device and use a second factor or recovery method without this phone.

If you cannot verify the backup or alternate account access, stop without removing accounts or proceeding. Once both are verified, remove the Google accounts from the phone.

Download the ROM ZIP, SHA256SUMS and the boot image into the same directory. Run `sha256sum -c SHA256SUMS` and verify that each file reports `OK` before flashing. The command may report missing files listed in SHA256SUMS that you do not need.

Before you start:

- Install the latest stock Android 11 firmware first, as the [LineageOS install guide](https://wiki.lineageos.org/devices/taimen/install/) requires (our phone ran `RP1A.201005.004.A1`).
- Unlock the bootloader. Unlocking erases the phone. Leave it unlocked: locking it again is not supported.
- The phone needs the AR Project Studio `repartition-taimen-v14` partition table. If it does not have it yet, follow the Repartition part of the [author's guide](https://github.com/AR-Project-Studio/instalation_guide_wahoo/blob/main/taimen/taimen.md#repartition), which uses TWRP and erases the phone. Get [`repartition-taimen-v14.zip`](https://github.com/AR-Project-Studio/repartition_device_google_wahoo/releases/download/v14/repartition-taimen-v14.zip) from the author and check its SHA-256 before you flash it: `76ca41542ca529b3f8347ed77dba18f6adc8a266002b20ee2cdb504ad6fecf4b`.

1. Run `adb reboot bootloader`. Without adb: power off, then hold Volume Down and press Power.
2. Flash the boot image, which holds the recovery: `fastboot flash boot lineage-23.2-20261227-UNOFFICIAL-satay78-taimen-boot.img`
3. In the bootloader, press Volume Down until Recovery mode shows, then press Power.
4. Factory reset > Format data/factory reset > Format data.
5. Apply update > Apply from ADB, then on the computer: `adb sideload lineage-23.2-20261227-UNOFFICIAL-satay78-taimen.zip`. If the computer stops near 47%, wait: the phone finishes the install.
6. When asked to reboot to recovery, choose No. Then Reboot system now.

USB debugging is on at first boot; a computer can only connect after you tap Allow on the phone.

### GApps

Not included. GApps packages have not been tested on this build.

### Report issues

Report issues with a logcat in the [XDA thread](https://xdaforums.com/t/rom-unofficial-alpha-16-lineageos-23-2-for-pixel-2-xl-taimen.4815686/) or [GitHub Issues](https://github.com/satay78/taimen-releases/issues).

### Source

Tag `lineage-23.2-taimen-satay78-20261227` on the [kernel](https://github.com/satay78/android_kernel_google_wahoo/tree/lineage-23.2-taimen-satay78-20261227), [device tree](https://github.com/satay78/android_device_google_taimen/tree/lineage-23.2-taimen-satay78-20261227) and [common tree](https://github.com/satay78/android_device_google_wahoo/tree/lineage-23.2-taimen-satay78-20261227). Vendor tree: [TheMuppets](https://github.com/TheMuppets/proprietary_vendor_google_taimen/tree/d1a4f0d0ea34157875751c812c9887550e216c5a), plus the patches in the build guide. Build guide: [android-revival](https://github.com/satay78/android-revival/tree/pixel-23.2-r13).

The zip includes proprietary files from the vendor tree. They belong to their owners.

### Credits

- LineageOS
- David Howells, Arnd Bergmann, Stafford Horne, Will Deacon, Nolen Johnson (kernel commits)
- Lunarixus, Arian (common tree commits)
- TheDBP (`MADV_WIPEONFORK` kernel backport)
- xbill9 (`MADV_WIPEONFORK` and cpuset kernel backports, SELinux netlink rules)
- Rik van Riel, Li Xinhai, Waiman Long (authors of the mainline kernel changes)
- Joseefitness (earlier publication of the same `kernel/fork.c` lines)
- AR Project Studio (repartition table and guide)
- TheMuppets (vendor tree)

## No warranty

Use at your own risk. Flashing can erase your data or leave the phone unable to boot.
