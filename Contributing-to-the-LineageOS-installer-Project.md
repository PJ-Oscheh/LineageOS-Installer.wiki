Separate from the main LineageOS Project, you can also contribute the LineageOS Installer project. We encourage absolutely anyone to contribute; no contribution is too small to count.

You can modify the application directly if you'd like, in order to fix or add something or delete something that isn't necessary. You can also test the application for your device, and report your results on the XDA forums, in a reply to "[WINDOWS] [DOWNLOADS] Would we want a Lineage OS Installer?" that includes your device, version of the application, and obviously your results.

# How the application works:

If you want to contribute to the application, you may wish to know how it works.
The application itself is more of a guide; it does not modify the target in any way. It provides embedded browsers for downloading TWRP, GApps, and LineageOS itself. It also starts scripts that modify the device.

# How the scripts work:

/batch_scripts_prebuilt/:

`setup.bat` copies files to `C:\Tools`.

/batch_scripts_prebuilt/appliction/:

`startup.bat` creates the directory `LinOS-Files` to ensure it exists.

`adb_check.bat` simply runs `adb devices` to ensure the user's device is recognized.

`unlock_bl.bat` unlocks the bootloader.

`flash_recovery.bat` flashes TWRP recovery

`installer_lineage` runs TWRP commands to install LineageOS. The only interaction the user makes with TWRP is swiping to allow modification to the system.

The rest of the scripts are not used in current versions of development, but they exist in case anyone would like to use them, to either adapt them for this application or use them in their own program. If you would like more information, check out [What is the source, and how do I use it?] (https://github.com/PJBeans/Lineage-OS-Installer/wiki/What-is-the-source,-and-how-do-I-use-it%3F)

