![Magisk-Logo](docs/images/logo.png)

[![Github Releases](https://img.shields.io/github/downloads/badabing2005/Magisk/total.svg?style=flat)](https://github.com/badabing2005/Magisk/releases)

#### This is not an officially supported Google or even Magisk product

## Introduction

This is a special Magisk fork that disables module loading (module files, `system.prop`, `post-fs-data.sh` / `service.sh` scripts, and Zygisk modules) while keeping root active and leaving all installed modules visible in the Magisk app so you can recover from bad modules causing a bootloop.

To make it immediately distinguishable from official Magisk, the Special Magisk app icon includes a red **S** badge (![Special Magisk Icon](docs/images/magisk-special-24.png)).

## To recover from bootloop due to bad modules

First and foremost try what is suggested in [Magisk's FAQ](https://topjohnwu.github.io/Magisk/faq.html) first bullet.

> ## Q: I installed a module and it bootlooped my device. Help
>
> If you have USB debugging enabled in developer options, connect your phone to the PC. If your device is detected (check by adb devices), enter ADB shell and run the command `magisk --remove-modules`. This will remove all your modules and automatically reboot the device.
>
> If unfortunately you do not have USB debugging enabled, reboot into Safe Mode. Most modern Android devices support pressing a special key combo at boot to enter Safe Mode as an emergency option. Magisk will detect Safe Mode being activated, and all modules will be disabled. Then reboot back to normal mode (the module disable state persists) and manage your modules through the Magisk app.

### If unable to get into Safe Mode to disable Magisk or timing isn't right, follow the steps below

As of this writing, the latest Special Magisk build is based on **versionCode 31100** (v31.1).

---

### Method 1 (Recommended): Using PixelFlasher `v12.5.0.0` or newer (`Patch with Special Magisk`)

[PixelFlasher](https://github.com/badabing2005/PixelFlasher) **v12.5.0.0+** has built-in support for downloading, patching, and installing Special Magisk builds without needing to manually download APKs or enable Advanced Options.

1. **Flash stock `boot.img` / `init_boot.img`** matching your current firmware so the device boots cleanly to Android without loading bad modules.
   You can do this via `fastboot` or using [PixelFlasher](https://github.com/badabing2005/PixelFlasher):
   - Follow PixelFlasher's [Basic Mode steps](https://github.com/badabing2005/PixelFlasher#basic-mode) 1 to 6, select the stock `boot.img` / `init_boot.img`, and click the ![Flash Boot](docs/images/flash-24.png) `Flash Boot` button.

   ![Flash stock boot partitions](docs/images/flash_boot_stock.png)

   - At this point your device should boot normally as an unrooted device.
2. **Patch with Special Magisk:**
   - Select the same stock `boot.img` / `init_boot.img` that you flashed in step 1.
   - Click the ![Patch](docs/images/patch-24.png) `Patch` dropdown button and select ![Patch with Special Magisk](docs/images/magisk-special-24.png) **`Patch with Special Magisk`**.

   ![Patch with Special Magisk menu](docs/images/patch_dropdown_special.png)

   - If prompted to choose which partition image to patch, accept the recommended selection (e.g., `Use init_boot.img (Recommended)` on modern Pixel devices).

   ![Patching decision - image selection](docs/images/patch_image_decision.png)

3. **Select the Special Magisk version:**
   - PixelFlasher automatically checks whether Magisk is currently installed on your device and prompts you to choose a Special Magisk build (defaulting to **Magisk special 31100**):
     - **If no Magisk app is installed**, select **Magisk special 31100** and click **`Create Patch and Install`** — PixelFlasher downloads the Special Magisk APK, creates the patched image directly from it, and installs the Special Magisk app (![Special Magisk Icon](docs/images/magisk-special-24.png)) on your phone.

       ![Select Special Magisk to Install dialog](docs/images/select_special_magisk.png)

     - **If regular Magisk is still installed**, PixelFlasher displays a **`Regular Magisk App Already Installed`** dialog letting you choose either:
       1. *Keep Regular Magisk App and create patch with Special Magisk*, or
       2. *Create patch with Special Magisk, then uninstall Regular Magisk and install Special Magisk* **(recommended while booted unrooted on stock boot)**.

       ![Regular Magisk App Already Installed dialog](docs/images/special_magisk_conflict.png)

     - **If Special Magisk is already installed**, PixelFlasher detects it and patches directly with it.
   > **Note (`magiskd` signature check):** Because Special Magisk uses the same package name (`com.topjohnwu.magisk`) signed with a different key, if a regular Magisk daemon is still running on the phone, it will automatically uninstall the Special Magisk app. Flashing stock `boot` / `init_boot` first in step 1 avoids this; if it ever happens, simply flash/boot the Special Magisk patched image first and then install Special Magisk via PixelFlasher's ![Rooting App](docs/images/install-magisk-24.png) **Rooting App** button.
4. **Flash the Special Magisk patched image:**
   - Once patching finishes, the newly created patched image appears in the boot list (with the Special Magisk icon ![Special Magisk Icon](docs/images/magisk-special-24.png) and `special` patch method).

   ![Patched Special Magisk image in boot list](docs/images/patch_special.png)

   - Select it and click the ![Flash Boot](docs/images/flash-24.png) `Flash Boot` button.
5. **Disable or remove suspect modules:**
   - When the phone reboots, you will be rooted (PixelFlasher displays the Special Magisk ![Special Magisk Icon](docs/images/magisk-special-24.png) icon), **no modules will be loaded**, and all your installed modules will still appear in the list.
   - Open the Special Magisk app (![Special Magisk Icon](docs/images/magisk-special-24.png)) on your phone (or use PixelFlasher's **Manage Magisk** window) and disable or uninstall the suspect module(s).
   - *(If you chose to keep the Regular Magisk app in step 3, uninstall it now and install Special Magisk via PixelFlasher's ![Rooting App](docs/images/install-magisk-24.png) **Rooting App** button.)*
6. **Switch back to regular Magisk:**
   - Uninstall the Special Magisk application from your device, and flash stock `boot.img` / `init_boot.img` again as in step 1.
   - When your device reboots unrooted, select the stock boot image, click ![Patch](docs/images/patch-24.png) `Patch` → **`Patch with Magisk`**.
   - PixelFlasher detects that Magisk is not installed and offers the available official Magisk flavors to install. Select your desired flavor and click **`Install`**.

   ![Download and Install Rooting Application](docs/images/install.png)

   - PixelFlasher installs Magisk and creates a new patched boot image. Select it and click ![Flash Boot](docs/images/flash-24.png) `Flash Boot` one final time. Your device is now back on regular Magisk with your remaining enabled modules operational.

---

<details>
<summary><strong>Method 2 (Alternate): Manual APK / <code>Other Magisk</code> (for PixelFlasher older than v12.5.0.0 or custom local APKs)</strong></summary>

If you are using a version of PixelFlasher **older than `v12.5.0.0`**, or want to patch using a locally downloaded/custom Special Magisk APK:

1. Flash stock `boot.img` / `init_boot.img` matching your current firmware so your device boots unrooted (via `fastboot` or PixelFlasher's ![Flash Boot](docs/images/flash-24.png) `Flash Boot` button).
2. Download a Special Magisk build from [releases](https://github.com/badabing2005/Magisk/releases) (currently based on **versionCode 31100**).
3. Uninstall the currently installed Magisk application from your device.
4. In PixelFlasher, open `Settings` and check **`Enable Advanced Option`** as well as **`Offer Patch Methods`**.

   ![PixelFlasher Settings - Offer Patch Methods](docs/images/pf_settings_advanced.png)

5. Select the same stock boot image you flashed in step 1, and click ![Patch](docs/images/patch-24.png) `Patch` → `Patch with Magisk`.
   - If prompted to choose which partition image to patch, accept the recommended selection (e.g., `Use init_boot.img (Recommended)` on modern Pixel devices).

   ![Patching decision - image selection](docs/images/patch_image_decision.png)
6. PixelFlasher displays the **`Patching decision`** dialog. Ignore the recommendation and select **`Other Magisk`**.

   > **Note:** If you are on PixelFlasher **older than `v12.5.0.0`**, you will **not** see the **`Magisk Special`** button in the `Patching decision` dialog — choose **`Other Magisk`** instead. (On `v12.5.0.0` or newer, you can either select **`Magisk Special`** here or use Method 1 above.)

   ![PixelFlasher Patching Decision dialog](docs/images/pf_patch_methods.png)

7. In the file open dialog, navigate to and select the Special Magisk APK you downloaded in step 2.
8. PixelFlasher creates a patched image and lists it in the boot list.

   ![Patched image using Other Magisk](docs/images/patch.png)

9. Select the newly created patched image and click ![Flash Boot](docs/images/flash-24.png) `Flash Boot`.
10. When the system reboots, you are rooted with modules unloaded. Install the Special Magisk APK (e.g., using PixelFlasher's `Install APK` feature), open it, and disable/remove the suspect module(s).
11. Uninstall the Special Magisk app and flash stock `boot.img` / `init_boot.img` as in step 1.
12. After rebooting unrooted, select the stock boot image and click ![Patch](docs/images/patch-24.png) `Patch` → `Patch with Magisk`.
13. PixelFlasher detects that Magisk is not installed and offers the latest official Magisk flavors. Select your preferred flavor and click **`Install`**.

    ![Download and Install Rooting Application](docs/images/install.png)

14. Select the newly created patched image and click ![Flash Boot](docs/images/flash-24.png) `Flash Boot` one final time. Your device should now be properly rooted with your remaining enabled modules operational.

</details>

## Downloads

See the [releases](https://github.com/badabing2005/Magisk/releases) section.

## Useful Links

- [PixelFlasher](https://github.com/badabing2005/PixelFlasher/tree/main)
- [Building and Development](https://topjohnwu.github.io/Magisk/build.html)
- [Magisk Documentation](https://topjohnwu.github.io/Magisk/)

## Credits

- Obviously Magisk and contributors to Magisk.
- @HarryWindsor who came up with the idea [here](https://github.com/topjohnwu/Magisk/issues/6301).

## License

    Magisk, including all git submodules are free software:
    you can redistribute it and/or modify it under the terms of the
    GNU General Public License as published by the Free Software Foundation,
    either version 3 of the License, or (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.
