# Austin Player

<p align="center">
  <strong>A DIY portable MP3 player built around the ESP32-C3 and DFPlayer Mini</strong>
</p>

<p align="center">
  A personal, hands-on project combining embedded electronics, audio playback, a compact OLED interface, and a custom enclosure.
</p>

---

## Overview

**Austin Player** is a homemade, iPod-inspired MP3 player. It is designed to play locally stored MP3 files from a microSD card, with physical controls and a small OLED display.

The project began with an Arduino Nano and was later migrated to an **ESP32-C3 Super Mini**, opening the door to future features such as battery monitoring, a capacitive control wheel, and a browser-based song manager.

The DFPlayer Mini remains responsible for decoding and playing the audio. The ESP32-C3 handles the user interface, buttons, playback commands, and saved settings.

> This README documents the project architecture and the hardware/software details currently established. Check the exact wiring and pin assignments against the firmware and the particular ESP32-C3 board revision before building.

## Features

### Current design

- MP3 playback from a microSD card using a DFPlayer Mini
- 0.96-inch, 128 × 64 OLED display using the SH1106 controller
- Five physical navigation buttons
- Music library and now-playing interface
- Track navigation and volume control
- Playback progress display
- Settings and About screens
- Saved player settings using ESP32 Preferences
- Compact, battery-powered portable-player design

### Planned / future ideas

These are development ideas, not features guaranteed to be implemented in every firmware release:

- Battery-level monitoring
- Capacitive scroll wheel or touch-based navigation
- Browser-based song manager hosted by the ESP32
- Improved enclosure and finishing
- Further interface and playback improvements

## Hardware

| Component | Purpose |
|---|---|
| ESP32-C3 Super Mini | Main controller and user interface |
| DFPlayer Mini | MP3 decoding and playback |
| microSD card | Local music storage |
| 0.96-inch SH1106 OLED (128 × 64) | Display |
| Five momentary push buttons | Navigation and selection |
| 18650 Li-ion cell and charging/boost module | Portable power |
| Headphones or compatible speaker | Audio output |

### Audio architecture

The ESP32-C3 sends playback commands to the DFPlayer Mini over a serial connection. The DFPlayer reads MP3 files from its microSD card and handles audio decoding.

The DFPlayer's speaker outputs are intended for a suitable speaker load. Its DAC outputs are the appropriate analog outputs to use when connecting to a separate audio amplifier.

## Wiring reference

The following pin map reflects the ESP32-C3 migration configuration documented for this project. **Verify it against the firmware you are actually using.** ESP32-C3 Super Mini boards can differ between manufacturers and revisions.

### ESP32-C3 pin assignments

| Function | ESP32-C3 GPIO |
|---|---:|
| OLED SDA | GPIO 4 |
| OLED SCL | GPIO 5 |
| DFPlayer serial RX (ESP32 receives from DFPlayer TX) | GPIO 6 |
| DFPlayer serial TX (ESP32 sends to DFPlayer RX) | GPIO 7 |
| UP button | GPIO 0 |
| DOWN button | GPIO 1 |
| LEFT / PREVIOUS button | GPIO 3 |
| RIGHT / NEXT button | GPIO 10 |
| SELECT button | GPIO 20 |

### Connection notes

- Connect OLED SDA and SCL to the assigned I²C pins.
- Connect DFPlayer TX to ESP32-C3 GPIO 6.
- Connect ESP32-C3 GPIO 7 to DFPlayer RX through a 1 kΩ series resistor.
- Connect each button between its assigned GPIO and GND (as configured by the firmware).
- Connect all module grounds together.
- Power the DFPlayer from a suitable regulated supply according to its module requirements.
- ESP32-C3 GPIO pins are **3.3 V logic only**. Never apply 5 V to an ESP32 GPIO.
- Check the exact board pinout before soldering. Pay particular attention to boot-strapping pins and pins used by USB/UART functions.

## Software

The firmware is written for the Arduino framework.

### Main software components

- **ESP32 Arduino core** — board support and microcontroller APIs
- **U8g2** — OLED graphics and display driver
- **DFRobotDFPlayerMini** — serial control of the DFPlayer Mini
- **Preferences** — persistent settings storage on ESP32

### Arduino IDE setup

1. Install the Arduino IDE.
2. Install ESP32 board support using the Boards Manager.
3. Select the correct ESP32-C3 board profile for your specific board.
4. Install the required libraries:
   - `U8g2`
   - `DFRobotDFPlayerMini`
5. Open the Austin Player firmware sketch.
6. Confirm that the pin definitions match your wiring.
7. Select the correct USB/CDC settings for your board if required.
8. Connect the board over USB and upload the firmware.

Library and board-core versions may affect compilation. If a build fails, check the compiler output and the versions installed in the Arduino IDE.

## Preparing the microSD card

The DFPlayer Mini expects audio files in a supported folder/file layout. The firmware's track numbering must match the files on the card.

A commonly used layout is:

```text
microSD/
└── MP3/
    ├── 0001.mp3
    ├── 0002.mp3
    ├── 0003.mp3
    └── ...
```

Use a microSD card and filesystem supported by your DFPlayer Mini module. Keep filenames and numbering consistent with the firmware's track list.

> The display's song names or metadata may be maintained separately in firmware. Updating the audio files alone does not necessarily update the on-screen library.

## Controls

The five-button interface is mapped as follows:

| Button | Intended action |
|---|---|
| UP | Move up through a menu or list |
| DOWN | Move down through a menu or list |
| LEFT | Previous track / back, depending on screen |
| RIGHT | Next track / forward, depending on screen |
| SELECT | Select or confirm |

The exact action can depend on the screen currently open and the firmware version.

## Power and safety notes

- Use a protected, suitable 18650 cell and a charging/boost board designed for that cell.
- Confirm the boost module's output voltage and current capability before connecting the player.
- Do not connect a raw 18650 cell directly to the ESP32-C3 3.3 V pin or to any GPIO.
- Do not assume that a charging module's output is automatically suitable for every part of the circuit.
- Keep grounds common between the ESP32-C3, OLED, and DFPlayer.
- Check for voltage drops, loose connections, and power-supply noise if the OLED flickers or changes brightness unexpectedly.
- Disconnect the battery before soldering or changing wiring.

This is a hobby electronics project, not a certified consumer device. Use appropriate battery protection and insulation in the finished enclosure.

## Enclosure

The player is intended to use a compact, handmade enclosure. Plastic sheet or a repurposed plastic box can be used as a starting point.

Before final assembly:

- Keep the OLED window aligned with the display.
- Make the buttons accessible and secure.
- Leave access to the USB-C port for charging/programming as applicable to the board and power design.
- Ensure the battery cannot move around inside the case.
- Insulate exposed solder joints and prevent the PCB from contacting conductive parts.
- Leave enough room for wiring, connectors, and future upgrades.

## Project status

Austin Player is an evolving DIY build. The ESP32-C3 migration and hardware layout have been developed, but exact functionality can vary by firmware revision. Future ideas listed above should be treated as planned work until they are implemented and tested.

## Troubleshooting

| Symptom | Things to check |
|---|---|
| OLED is blank | OLED power, GND, SDA/SCL wiring, display controller selection, I²C address |
| OLED brightness appears to change | Supply stability, 3.3 V rail, ground connections, booster noise, display contrast commands |
| No audio | microSD layout, file numbering, DFPlayer power, serial wiring, volume, audio output connections |
| Buttons do not respond | GPIO mapping, button-to-GND wiring, pin conflicts, firmware configuration |
| ESP32 does not upload | Correct board selection, USB cable, boot mode, USB/CDC settings |
| Player behaves unpredictably on battery | Battery condition, boost-module rating, wiring, voltage drops, grounding |

## Contributing

This is primarily a personal learning and maker project. If you want to adapt it:

1. Check the current firmware and wiring before making changes.
2. Keep pin definitions and the physical wiring in sync.
3. Test changes on the bench before installing the electronics in the enclosure.
4. Document hardware revisions and firmware changes.

## Roadmap

- [ ] Finalise and document the current ESP32-C3 firmware
- [ ] Complete battery-level monitoring
- [ ] Explore capacitive scroll-wheel navigation
- [ ] Build the browser-based song manager
- [ ] Finish and refine the enclosure
- [ ] Add build photos, wiring diagrams, and a verified bill of materials

## Credits

Designed and built as a personal DIY electronics project.

- Project: **Austin Player**
- Core controller: **ESP32-C3 Super Mini**
- Audio module: **DFPlayer Mini**
- Display: **0.96-inch SH1106 OLED**

---

<p align="center">
  <em>Built from components, curiosity, and a love for making things.</em>
</p>
