# 04 — Govee Smart Home Command Center

**Status:** concept / engineering handoff. No validated CAD, PCB, firmware or printable exports yet.

A rechargeable, dockable 10.1-inch touchscreen console for controlling Govee lights through Home Assistant on an existing Raspberry Pi. Designed for a Bambu Lab P2S, with a modular 3D-printed enclosure and tactile physical controls.

## Design
- Landscape touchscreen with room navigation, individual lights, color picker, light-brightness sliders, scenes and master off. Generic floor plan for development; actual layouts remain local.
- Four existing Cherry MX-style switches, custom matte-charcoal keycaps with contrasting labels: WORK, RELAX, NIGHT, ALL OFF (configurable).
- Black knurled aluminum rotary dial, approximately 25–30 mm. Rotate to adjust **screen** brightness; short press blanks the display or wakes it and restores brightness. Long press for settings is proposed.
- Separate LIGHTS dial: single-turn 10 kΩ linear potentiometer with physical MIN/MAX stops (~300°), for the selected dimmable light, room, or explicitly selected whole-home group. Use soft pickup to prevent brightness jumps when changing targets; minimum means lowest supported nonzero brightness, not all-off. Screen dial remains separate.
- Keep Wi-Fi and scene buttons working when the display is blank.
- Removable button module and rear cover, threaded inserts, angled charging dock with concealed USB-C cable. Optional alignment magnets.
- Short untethered use; provisional 2–4 hour screen-on target, not a measured runtime.

## Project files
- [Bill of materials](BOM.md)
- [Engineering and implementation notes](docs/design-notes.md)
- [Lighting brightness dial specification](docs/light-brightness-dial.md)

## Proposed architecture
Waveshare ESP32-P4 10.1-inch touchscreen + ESP-IDF/LVGL client → local Wi-Fi → Home Assistant on Raspberry Pi → supported Govee devices. Confirm each model's LAN or cloud integration capabilities; not all effects or controls are necessarily exposed. No real credentials, entity IDs, network configuration, or private floor plans belong in this public repository.

## Next milestone
Order the exact display kit after confirming SKU and battery options. Bench-test the screen, touch, backlight, Wi-Fi and one lighting command; then prototype the switches, screen encoder and lighting potentiometer. Measure actual hardware before finalizing CAD or purchasing a custom PCB.

[Candidate display](https://www.waveshare.com/product/iot-communication/short-range-wireless/esp32-p4-wifi6-touch-lcd-7-8-10.1.htm) · [Manufacturer documentation](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-X/Resources-And-Documents) · [Home Assistant Govee LAN integration](https://www.home-assistant.io/integrations/govee_light_local/)
