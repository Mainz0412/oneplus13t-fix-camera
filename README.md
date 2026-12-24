# OnePlus 13T Camera Fix for OxygenOS 17.0.2.300

This Magisk module restores camera functionality on the Chinese OnePlus 13T (PKX110) converted to OnePlus 13s OxygenOS `CPH2723_17.0.2.300`. It mounts selected ColorOS ODM files at boot.

Version `17.0.2.300` updates 28 camera files from `PKX110_17.0.3.300` and adds the Cam2 and Cam3 PDAF parameter files.

## Tested on one converted OnePlus 13T

- The rear camera works at 1×, 2× and 4×.
- The front camera works.
- The flashlight turns on and brightness can be adjusted.
- **About phone** shows the correct camera specifications and battery capacity.

## Installation

1. Check that your OxygenOS build is `CPH2723_17.0.2.300`.
2. Download [oneplus13t-fix-camera-17.0.2.300.zip](https://github.com/Mainz0412/oneplus13t-fix-camera/releases/download/17.0.2.300/oneplus13t-fix-camera-17.0.2.300.zip). Skip GitHub’s automatic source archives.
3. In Magisk, select **Modules → Install from storage**, choose the ZIP and reboot.

The module ID is unchanged, so Magisk can upgrade the previous version in place. If you encounter problems, disable the module in Magisk and reboot.

**SHA-256** `b6b25ef0ade060e2ecb968b3883c0adc986639f31cc6121ec295e19c540bb9e9`

## Known Issue: Photos Turn Black After Capture (KernelSU / APatch)
If a captured photo looks fine for about a second and then fades to pure black — while **Pro mode, video recording, and third-party camera apps work normally** — your root manager is hiding this module's files from the camera app.

KernelSU and APatch unmount module files for apps that are not granted root (the "Umount modules" feature). The camera app's multi-frame post-processing then reads the original OxygenOS files instead of the ones provided by this module, fails, and saves a black image.

**Fix (no root grant needed):**
1. Open the KernelSU / APatch manager app.
2. Find the camera app (`com.oplus.camera`) in the app list and open its App Profile.
3. Uncheck **Umount modules** and save.
4. Restart the camera app (or reboot).

If the gallery shows the same behavior, repeat the steps for the Photos/Gallery app.

## Credits

Thanks to [kinginu](https://github.com/kinginu) for the original module and the ODM update method. This build was shared for the users following [upstream issue #35](https://github.com/kinginu/oneplus13t-fix-camera/issues/35).
