# GSC4 Manager

> [!WARNING]
> **Use at your own risk.** GSC4 Manager has been tested with G-LAB GSC-4 firmware **1.12**. Before changing any setting, create a backup on the GSC-4 hardware itself using the device's backup function, and also create a **Backup** in the app and keep the generated `.gsc4backup` file in a safe place. You are responsible for verifying your controller's configuration and for any partial or incorrect write.

GSC4 Manager is a Windows desktop editor for G-LAB GSC-4 controllers. It connects through the controller's USB virtual COM port and provides a faster, organized way to manage settings, MIDI devices, banks, presets, loops, switches, expression settings, and device backups.

This repository distributes the application only. It does not contain the test suite, simulator, emulator, firmware source, or internal reverse-engineering material.

## Download and install

Download `GSC4Manager-v1.0.2.4-x64.zip` from the latest GitHub Release, extract it, and follow the bilingual instructions in `INSTALL.md`.

The ZIP contains:

- `GSC4Manager_1.0.2.4_x64.msix`
- `GSC4Manager.cer`
- `INSTALL.md`
- `INSTALL-PL.md`

## Important compatibility notes

- Primary tested device firmware: **1.12**
- Windows: **x64**
- Connection: physical GSC-4 USB virtual COM port
- The app does not connect automatically at startup
- The USB driver installer uses the signed ST VCP INF/CAT package and DPInst; the broken InstallShield wrapper is excluded
- Firmware upgrade is intentionally unavailable
- `.gsc4backup` is a supported device-settings backup, not a firmware or full flash image
- `.gsc4profile` is an editor profile, not a replacement for a device backup

## First connection

1. Connect the GSC-4 by USB.
2. Start GSC4 Manager and allow the signed ST Virtual COM Port driver installation prompt if Windows does not already have the driver.
3. Select **Connect**.
4. Use **Refresh ports**, then **Scan & select GSC-4**.
5. Select **Connect device** and choose **Read settings from device**.
6. Immediately use **Backup** and save the `.gsc4backup` file.

## Documentation

- [User guide](docs/USER-GUIDE.md)
- [Instrukcja obsługi](docs/INSTRUKCJA.md)

## Disclaimer

GSC4 Manager is an independent community project and is not affiliated with, endorsed by, or supported by G-LAB. Use of the application is at your own risk. The backup and restore workflow is not an atomic transaction; an interrupted operation or connection failure can leave the controller partially updated. If a read or write fails, stop, reconnect, read the device again, and restore the saved backup only after checking the connection and firmware version.

