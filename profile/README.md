# OpenKnobDisplay

Open-source firmware for the **Waveshare ESP32-P4-Knob-Touch-AMOLED-1.75**: a round 466×466 AMOLED with a
rotary ring, touch and battery. Everything runs in your local network, without a cloud account.

## Projects

| Project | What it does | Current version | Install |
|---|---|---|---|
| [KnobOS](https://github.com/OpenKnobDisplay/KnobOS) | Several apps in one firmware, switched with the side button: SoKnob and HomeKnob on one device. | [![Release](https://img.shields.io/github/v/release/OpenKnobDisplay/KnobOS?color=2ea44f&label=)](https://github.com/OpenKnobDisplay/KnobOS/releases/latest) ![Date](https://img.shields.io/github/release-date/OpenKnobDisplay/KnobOS?color=555&label=) | [Web flasher](https://openknobdisplay.github.io/KnobOS/) |
| [SoKnob](https://github.com/OpenKnobDisplay/SoKnob) | Remote for Sonos speakers. | [![Release](https://img.shields.io/github/v/release/OpenKnobDisplay/SoKnob?color=2ea44f&label=)](https://github.com/OpenKnobDisplay/SoKnob/releases/latest) ![Date](https://img.shields.io/github/release-date/OpenKnobDisplay/SoKnob?color=555&label=) | [Web flasher](https://openknobdisplay.github.io/SoKnob/) |
| [HomeKnob](https://github.com/OpenKnobDisplay/HomeKnob) | Smart home control: lights, blinds, heating, scenes, energy and meters. | [![Release](https://img.shields.io/github/v/release/OpenKnobDisplay/HomeKnob?color=2ea44f&label=)](https://github.com/OpenKnobDisplay/HomeKnob/releases/latest) ![Date](https://img.shields.io/github/release-date/OpenKnobDisplay/HomeKnob?color=555&label=) | [Web flasher](https://openknobdisplay.github.io/HomeKnob/) |
| [ioBroker.homeknob](https://github.com/OpenKnobDisplay/ioBroker.homeknob) | ioBroker adapter that connects HomeKnob with your devices. | [![npm](https://img.shields.io/npm/v/iobroker.homeknob?color=2ea44f&label=)](https://www.npmjs.com/package/iobroker.homeknob) ![Date](https://img.shields.io/github/release-date/OpenKnobDisplay/ioBroker.homeknob?color=555&label=) | [npm](https://www.npmjs.com/package/iobroker.homeknob) |
| [KnobCore](https://github.com/OpenKnobDisplay/KnobCore) | Shared core: board support, user interface, Wi-Fi setup and updates. | [![Version](https://img.shields.io/github/v/tag/OpenKnobDisplay/KnobCore?color=2ea44f&label=)](https://github.com/OpenKnobDisplay/KnobCore/blob/main/CHANGELOG.md) ![Date](https://img.shields.io/github/release-date/OpenKnobDisplay/KnobCore?color=555&label=) | part of the firmware |

## Good to know

- Written in C with ESP-IDF and LVGL 9, with a PC simulator to try things without the device.
- Firmware licensed under Apache-2.0. Issues and ideas are welcome in each repository.
- Independent hobby projects, not affiliated with Waveshare, Sonos or ioBroker.
