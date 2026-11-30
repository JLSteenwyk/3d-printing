# Design notes and engineering handoff

## Mechanical inputs (mm)

| Feature | Provisional value |
| --- | --- |
| Display envelope | 250.2 × 169 × 12 |
| Mounting centers | 236.2 × 155 |
| Rear mounting screws | M2.5 |
| P2S nominal build volume | 256 × 256 × 256 |
| Battery | Compatible protected 3.7 V pack candidate; dimensions/capacity TBD |

Display dimensions and battery voltage are carried forward from concept
discussion, not independently verified against the exact revision drawing for
this commit. Confirm mechanical drawing, port locations, mounting screw
engagement and component keep-outs before CAD. A 250.2 mm display leaves only
5.8 mm total width on the nominal build plate; diagonal rotation is not
automatically helpful for a rectangular part. Split bezel/back as needed and
check usable plate area and brim in Bambu Studio.

### Enclosure and dock
Use matte charcoal PETG for prototypes; ASA optional after material and
temperature testing. Rounded edges, removable rear cover, heat-set inserts
and ventilation around electronics. Protect battery from sharp fasteners,
pressure, heat and pinching; use serviceable retention and strain relief.
Design modular bottom control strip with four labeled MX caps and two distinct dials (screen and lights),
generous spacing for blind operation, and a keyed detachable connector.
Standard MX geometry is a starting point; print switch/insert clearance
coupons first. Verify stem and plate compatibility with actual switches.
Dock should be stable with the full device weight, have rubber feet and a
replaceable USB-C cable; avoid side loading the charging connector. Optional
magnets align only, not electrically charge. Test docking cycles.

### Electronics and power
Four switches plus encoder A/B and push require seven usable digital inputs
and common ground for direct wiring. Use active-low contacts, appropriate
pull-ups and debounce; encoder quadrature decode must handle contact bounce.
Check board logic levels, pin multiplexing and free GPIO before wiring.
An I2C expander for scene buttons is an option if GPIO is limited. Prototype
with breadboard/breakouts before fabricating a Kailh socket PCB. Verify exact
footprint, encoder shaft diameter/shape, thread length, mounting and push
travel. The separate lighting potentiometer requires one suitable analog input plus supply and ground, or an external I2C ADC if necessary. See [lighting dial specification](light-brightness-dial.md) for electrical and firmware requirements. No pin numbers or schematic are finalized.

Use only a pack compatible with the board's charger, protection requirements,
connector polarity and voltage. Verify charging current, USB supply rating,
power-path/load-sharing support while docked, battery discharge limits and
thermal behavior. Do not assume battery inclusion or simultaneous charge/use
is supported. Measure current at several brightness levels and while idle;
estimate runtime from usable watt-hours / average watts, then validate with
a measured discharge test. Target 2–4 hours screen-on if practical; shorter
runtime acceptable given docked use. No charging or battery modifications
until compatibility is confirmed.

## Software architecture
ESP-IDF + LVGL on touchscreen client, local network to Home Assistant hosted
on existing Raspberry Pi, then supported Govee lights via appropriate local
or cloud integration. Verify Pi model and existing OS/services. Preserve
existing data; Home Assistant can be headless and does not need a desktop.
Verify Govee model capabilities including LAN toggle, brightness, color and
scene support. Build generic demo rooms and mock backend first. Keep actual
floor plan, Wi-Fi credentials, HA token, IPs and entity mapping local and
ignored by version control. Use least-privilege credentials where supported,
secure storage/transport appropriate to deployment, timeouts and reconnect.
Never embed secrets in committed firmware, logs, or screenshots.

### Interaction contract
- Four physical scene buttons: WORK, RELAX, NIGHT, ALL OFF, configurable.
- Encoder rotation: display backlight only, bounded level.
- Lighting potentiometer: bounded absolute setpoint, selected dimmable light or group, with soft pickup and no automatic changes on selection, startup or reconnect. See [lighting dial specification](light-brightness-dial.md).
- Short press: toggle display idle/wake, restore prior brightness.
- Long press: settings (proposed); suppress short press after long press.
- Idle: screen blank but network and scene buttons remain operational.
- Touch UI: room grid or generic floor plan, selected-room controls, color,
  light brightness, scene shortcuts, global off, battery/network status.
- Show pending/failure/offline feedback, reconcile with actual HA state.
  Distinguish light brightness from screen brightness.

## Implementation roadmap for Codex
1. Check exact manufacturer SKU/revision, schematics, CAD drawing and battery
   details; record sourced dimensions, pin availability and power constraints.
2. Bring up display, touch, wireless, backlight and battery telemetry if
   supported; confirm actual consumption and charge behavior.
3. Configure Home Assistant safely on existing Pi and test one Govee device;
   inventory supported services and avoid assuming all scenes are available.
4. Implement mock LVGL dashboard, then HA integration, reconnect and feedback.
5. Breadboard switches, encoder and lighting potentiometer; test debounce, idle/wake, soft pickup, endpoints, target selection and scene behavior.
6. Design/verify KiCad PCB and keyed harness only after pinout validation.
7. Create parametric CAD (OpenSCAD or repository-compatible source tooling)
   for bezel, rear housing, detachable button module, keycaps and dock.
   Generate fit coupons before full parts. Export source and STL to project
   subdirectories, with dimension/mesh/print validation reports.
8. Slice in Bambu Studio; check each part's usable build envelope, supports,
   fastener fit and cable clearances. Print and measure fit.
9. Validate complete assembly: button reliability, encoder wake and dimming,
   network loss/recovery, lighting dial pickup and endpoint behavior, lighting controls, charge/discharge, dock stability
   and component/battery temperatures. Record failures and revisions.

Suggested future layout: `src/` (parametric CAD), `models/` (STL),
`previews/`, `electronics/` (KiCad), `firmware/` and `docs/` (validation).
Do not create placeholder print-ready files or claim a hardware test was run.

## Acceptance gates
No final CAD until hardware measurements and fit coupons are verified.
No PCB order until pinout and prototype pass. No battery order until power
specifications and connector polarity match. No unattended charging until
power-path and thermal behavior have been validated. Public repository must
remain free of private layout and network data.

## References
- [Waveshare resources](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-X/Resources-And-Documents)
- [Home Assistant Govee LAN integration](https://www.home-assistant.io/integrations/govee_light_local/)
- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/)
- [LVGL](https://docs.lvgl.io/)
