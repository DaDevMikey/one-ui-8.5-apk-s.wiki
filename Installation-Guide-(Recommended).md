# ⚙️ Installation Guide (Recommended)

This is the easiest and safest way to get the One UI 8.5 apps. This method uses two modules that you flash in Magisk or KernelSU (KSU).

* **Installer Module:** Automatically downloads and installs the APKs from this repo.
* **Compatibility Module:** Makes the apps actually work on your device.

### Prerequisites
* A rooted device (Magisk or KernelSU)
* A compatible Android version (See the [Compatibility](httpss://github.com/YourRepo/wiki/Compatibility) page. **NOT** One UI 7 / Android 15, these versions CAN work but are VERY unstable!)

### Step-by-Step Installation

1.  Go to the [**Releases**](https://github.com/YourRepo/releases) section of this repo.
2.  Find the **latest** release (look for the "Latest" tag, e.g., `v1.0.2-CYJH` or newer).
3.  Under the "Assets" dropdown, download **BOTH** .zip files:
    * `8.5_apps_installer.zip` (This is the **Installer Module**)
    * `ASKS_Disabler.zip` (This is the **Compatibility Module**)
4.  Open Magisk or KernelSU.
5.  Go to the "Modules" section.
6.  Flash **both** .zip files (install ASKS Disabler, reboot, then the installer).
7.  **Reboot** your device again.

After rebooting, the installer module will have downloaded and installed the apps.