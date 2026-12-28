# GSC4 Manager v1.0.2.0

## Fixed

- Fixed the crash when opening a MIDI device `+/-` action dialog.
- Program Change actions can now be added per configured MIDI device and are written and read back through the preset protocol.
- Removed the misleading profile-only Program Change control.
- Added clearer guidance for incoming Program Change bank/preset selection.

## Included

- GSC4 Manager x64 MSIX, version 1.0.2.0
- New public installation certificate
- English and Polish installation instructions

## Compatibility

- Tested primarily with G-LAB GSC-4 firmware 1.12
- Windows x64
- Physical USB serial/COM connection

## Important

Create a backup on the GSC-4 hardware and also create a `.gsc4backup` in GSC4 Manager before editing. Firmware upgrade remains unavailable. Use at your own risk.

Users upgrading from 1.0.1 must import the 1.0.2 certificate from this ZIP before installing the new MSIX.
