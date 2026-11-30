# Bill of materials

Planning estimates in USD from the concept discussion, not fresh vendor quotes.
Exclude shipping and tax. Do not purchase revision-dependent electronics until
the exact board and connectors are checked.

| Component | Quantity | Estimated USD | Notes |
| --- | ---: | ---: | --- |
| Waveshare ESP32-P4 10.1-inch display kit | 1 | 90–107 | Target kit including a compatible battery; confirm SKU and actual contents |
| Kailh MX hot-swap sockets | 10 | 4 | Four required; spares |
| EC11-style rotary encoder with push switch | 1 | 3–5 | Verify shaft and panel mounting |
| Black knurled aluminum knob | 1 | 5–10 | 25–30 mm, match shaft |
| Custom button PCB | 1 batch | 10–20 | Defer until breadboard testing |
| Detachable wiring harness | 1 set | 5–10 | Connector/pin count TBD |
| GPIO headers/connectors | 1 set | 3–5 | Confirm board revision |
| USB-C charging cable | 1 | 5–10 | Match port orientation and electrical rating |
| USB power adapter | 1 | 10–15 | Match manufacturer power requirements |
| PETG filament (consumed) | 1 allocation | 8–12 | Prototype enclosure, keycaps, dock |
| Heat-set inserts and screws | 1 set | 5–10 | Verify screw lengths and insert geometry |
| Rubber dock feet | 1 set | 3–5 | Non-slip |
| 10 kΩ linear single-turn panel potentiometer | 1 | 1–2 | Adafruit 3395 ($1.50 listed); switch optional, leave disconnected by default |
| Indexed knob for light brightness | 1 | 5–10 | Match actual T18 shaft; printed knob is an alternative |
| Analog wiring/filter passives | 1 set | 1–3 | Extra harness positions; divider/filter values TBD |
| **Core total** | | **158–228** | Before shipping/tax; excludes optional ADC |

Budget **$210–255** including contingency and shipping, subject to actual
prices and kit availability. If the display kit does not include a compatible
battery, add its cost separately.

Already owned: Bambu Lab P2S, Cherry MX-style switches, Raspberry Pi and Govee
lighting. Reuse these; no new switches or server assumed. Check existing Pi
services and back up its storage before installing Home Assistant.

Optional extras: external ADC if needed (ADS1015 $9.95, ADS1115 $14.95, plus cable as needed); compatible larger battery $15–30; alignment magnets $5–10;
GPIO expander $5–10; breadboard kit $5–10; soldering kit $25–50; multimeter
$15–25. These are not included in the core total.

Candidate sources (confirm current listing details):
- [Display](https://www.waveshare.com/product/iot-communication/short-range-wireless/esp32-p4-wifi6-touch-lcd-7-8-10.1.htm)
- [MX sockets](https://www.diykeyboards.com/parts/product/kailh-hotswap-pcb-sockets-10pcs)
- [EC11 encoder](https://keebd.com/products/ec11-encoder-with-switch)
- [Lighting potentiometer, Adafruit 3395](https://www.adafruit.com/product/3395)
- [Optional ADS1015 ADC](https://www.adafruit.com/product/1083)

Proposed software (no license purchase anticipated): Home Assistant, ESP-IDF,
LVGL, KiCad, OpenSCAD and Bambu Studio. Cloud service costs, if needed, are
not included.
