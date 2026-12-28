# GSC4 Manager user guide

## Safety first

GSC4 Manager has been tested against GSC-4 firmware **1.12**. Before making the first edit:

1. Connect and read the device.
2. Click **Backup**.
3. Store the resulting `.gsc4backup` file safely.
4. Confirm that the displayed firmware version is the version expected by your device.

All device changes are made at your own risk. A serial error or cancellation can interrupt a multi-step operation and leave a partial update.

## Connect

![Connect section](images/connect.png)

The app does not connect automatically.

- **Refresh ports** — reloads Windows COM ports.
- **Scan & select GSC-4** — tests available ports and selects the controller that answers as a GSC-4.
- **Connect device** — opens the selected port and verifies the device identity.
- **Read settings from device** — performs a complete read of supported global, expression, switch, MIDI-device, bank, and preset data.
- **Disconnect device** — closes the COM port.

The ST VCP 1.5.0 installation prompt appears only when its installation marker is not found. The installer requests administrator approval.

## Backup and restore

### Backup

**Backup** reads all 1,115 supported device responses and writes one `.gsc4backup` file. It does not create separate XML files and does not contain firmware or a complete flash image.

### Restore

**Restore** accepts a `.gsc4backup`, checks the controller identity and firmware version, asks for confirmation, and restores supported writable sections with read-back checks.

Restore is not atomic. If interrupted, read the entire device before continuing and consult the status message for the last completed section.

Restorable coverage includes supported global options, MIDI input, switch outputs, expression characteristics, MIDI devices, bank names, and preset fields. Expression calibration, bank wah-pad actions, active bank/preset, editor-only fields, and firmware are not restored. On firmware before 1.13, global expression-controller mapping is also excluded because its read-back is unreliable.

## Profiles

- **Export profile** saves the editable configuration as `.gsc4profile`.
- **Import profile** loads a profile locally; it does not send the loaded profile to the controller.
- A profile is not a complete device backup. Keep a separate `.gsc4backup`.

## Settings

![Settings section](images/settings.png)

The Settings section manages:

- Recall user banks only
- Loop split
- Bank/preset change mode
- Click protection
- One-time MIDI send
- Keyboard layout
- Preset-name change behavior
- Wah-pad loop assignments
- Local-only modifier visibility
- Switch output modes
- Expression pedal characteristic, period, toe values, and writable MIDI mapping
- MIDI input channel and PC/CC functions

Supported device-backed changes are written after a short pause and verified where the firmware exposes reliable read-back.

## MIDI devices

![MIDI devices section](images/midi-devices.png)

Ten MIDI-device slots are available. Each device supports:

- Name and active/inactive state
- MIDI channel 1–16
- Send CC-first setting
- Tap-tempo type, controller, CC value, note number, and note type
- Twenty named controller slots and CC numbers

MIDI-device changes are written to the selected device and checked by reading the record back.

## Banks and presets

![Banks and presets section](images/banks-presets.png)

All 100 banks and ten presets per bank are displayed as a visual editor.

Available actions include:

- Rename banks
- Edit preset names and footswitch mode
- Configure buffer, loop, and switch states
- Add, update, or remove MIDI actions
- Configure preset expression settings
- Copy/paste presets and banks within the session
- Save and apply reusable bank and preset templates

Supported changes automatically write to the connected GSC-4. Disconnected edits remain local and are not sent later. Program Change actions added for a configured MIDI device are written and read back with the preset. Bank wah-pad assignments remain editor-only because their device write format is not verified.

## MIDI actions

The **+/-** button on a MIDI-device tile opens the action editor. Depending on the configured MIDI device, you can add:

- Control Change messages using configured controller functions
- Program Change messages
- Values from 0–127
- TOGGLE for supported CC actions
- Up to 20 messages per preset

## Templates and session history

- Bank and preset copies remain available until GSC4 Manager closes.
- Bank templates are stored as `.gsc4bank` files.
- Preset templates are stored as `.gsc4preset` files.
- Applying a template asks for confirmation and preserves the selected destination bank/preset numbers.

## Utilities

![Utilities section](images/utilities.png)

The Utilities section provides:

- Local names for loops 1–6
- Local names for switches 1–6
- Application log location
- The most recent connection and protocol log entries

Loop and switch names are editor-only labels and are not sent to the controller.

## Common recovery steps

If a read or write fails:

1. Stop making further edits.
2. Check the USB cable, selected COM port, and device power.
3. Reconnect the app and run **Read settings from device**.
4. Inspect the Utilities log.
5. If necessary, restore a backup created from the same device and firmware version.

