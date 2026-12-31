# GTDash

A blue-sweep GT tachometer dash for the GARW IC7. To install it, or to find other designs, join the [GARW Discord](https://discord.gg/wXceyn9BMZ).

![GTDash at 6720 rpm with the first two shift lights on](docs/main.png)

Everything below is set from the dash's own menu: units (km/h or mph, km or miles, °C or °F, bar or PSI, AFR or lambda), warning limits, colours, and which gauges are shown.

## Tyre pressures and temperatures

![Tyre card in the bottom left corner](docs/tyre-pressure.png)

![Tyre card in its normal state, and showing cold, low battery, alarm and hot](docs/tyre-states.png)

Needs IC7 firmware 6.03 or later and a TPMS receiver. With **TIRES** on AUTO, the card appears once there is tyre data. It replaces one corner gauge, and **TIRE POSITION** picks which.

- Blue (your accent colour): cold
- Green: in the temperature window
- Orange: hot
- Flashing red: pressure alarm
- Yellow edge and battery icon: sensor battery low (CAN receivers only)

## Intake air or oil temperature

![The same gauge set to IAT and to oil temp](docs/temp-switch.png)

**TEMP INPUT** tells the dash what is wired to the IC7's oil-temp input. The gauge, peak card and menu rename themselves, and each choice keeps its own high and low limits.

## Peaks, and speed or rpm first

![Peak card in the top left corner, with speed above rpm](docs/peak-and-swap.png)

The peak card shows the session's highest readings in any corner. **RPM/SPEED SWAP** puts speed on top.

## Any accent colour

![Blue, red, green and amber colour schemes](docs/colours.png)

## Settings menu

![Settings menu with a live preview](docs/settings.png)

| Button | Action |
| --- | --- |
| Up | Open the menu |
| Left / Right | Choose a setting |
| Up / Down | Change it (hold to go faster) |
| Up on EXIT | Save and close |

Other settings include battery voltage offset, V-SHIFT to move the dash up or down, a night dimmer, fuel smoothing, RACE / SPORT mode buttons, and hiding the tach numbers or shift lights.

## Files

Copy `GTDash.qml`, `GTDash.qml.png` and the whole `assets` folder to the IC7. The `docs` folder only holds the pictures above, which were rendered on a desktop with simulated data.
