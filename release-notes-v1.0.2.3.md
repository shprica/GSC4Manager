# GSC4 Manager v1.0.2.3

## Fixed

- Fixed the packaged driver installer path error: the signed ST Virtual COM Port payload is now staged in a real, non-virtualized Windows temporary directory before DPInst is elevated.
- Removed the obsolete InstallShield wrapper flow.

## Included

- GSC4 Manager x64 MSIX, version 1.0.2.3
- Public installation certificate
- English and Polish installation instructions
- Signed ST `stmcdc.inf`/`stmcdc.cat` payload and architecture-specific DPInst

## Compatibility

- Tested primarily with G-LAB GSC-4 firmware 1.12
- Windows x64
- Physical GSC-4 USB serial/COM connection

## Important

Create a backup on the GSC-4 hardware and a `.gsc4backup` in GSC4 Manager before editing. Firmware upgrade remains unavailable. Use at your own risk.
