### Introduction

Don't be too concerned about the length of these instructions. Most is about setting up telemetry between INAV and your transmitter.  If you're already sending telemetry, the first few sections will mostly be done.  Also, I've tried to be very descriptive so even a novice could follow along, therefore it's a bit verbose.

> For upgrades from a previous version, see the (*much* shorter) [upgrade instructions](https://github.com/iNavFlight/LuaTelemetry/wiki/Upgrade)

### INAV Configurator Telemetry Setup

1. Setup SmartPort(S.Port), F.Port or D-series telemetry to send to your transmitter - [INAV telemetry docs](https://github.com/iNavFlight/inav/blob/master/docs/Telemetry.md)
1. If you have an current sensor, in CLI settings set `battery_capacity` to the mAh you want to draw from your battery
1. Set the fuel unit to output the percent:
    * If running INAV v1.9.0+: `set smartport_fuel_unit = PERCENT` in CLI settings
    * If running INAV previous to v1.9.0: `set smartport_fuel_percent = ON` in CLI settings
1. If using pilot or radar view and INAV v2.0+, `set frsky_pitch_roll = ON` in CLI settings for accurate attitude display and pitch angle

### Add Telemetry Sensors to Transmitter

1. With battery connected and **after GPS fix** [discover telemetry sensors](https://www.youtube.com/watch?v=n09q26Gh858) so all telemetry sensors are discovered
1. Telemetry distance sensor name `0420` (or `0007` with D-series receivers) should be changed to `Dist` and set to the desired unit: `m` or `ft`
1. The sensors `Dist`, `Alt`, `GAlt` and `Gspd` can be changed to the desired unit: `m` or `ft` / `kmh` or `mph`
1. If you `set frsky_pitch_roll = ON` on INAV v2.0+ (which I suggest) you can optionally change the following for clarification:
    * Telemetry sensor `0430` (or `0008` with D-series receivers) can be changed to `Ptch`
    * Telemetry sensor `0440` (or `0020` with D-series receivers) can be changed to `Roll`
1. **Don't** change `Tmp1` or `Tmp2` from Celsius to Fahrenheit! They're not temps (used for flight modes and GPS info)

### Add Lua Telemetry to Transmitter

1. Download the latest [LuaTelemetry.zip](https://github.com/iNavFlight/LuaTelemetry/releases/latest) file (Note: **NOT** the source code)
1. Make sure there's a directory named `TELEMETRY` in the `SCRIPTS` folder.  If not, create the `TELEMETRY` folder
1. Copy the contents of the ZIP file (`iNav.*` files and `iNav` folder with contents) to the transmitter's SD card's `\SCRIPTS\TELEMETRY\` folder
1. On Taranis transmitters:
    1. In model setup, page to `DISPLAY`
    1. Set desired screen to `Script` and select `iNav`
1. On Horus transmitters if you want to use as a widget:
    1. Copy the ZIP file's `horus\iNav` folder to the transmitter's SD card's `\SCRIPTS\WIDGETS\` folder
    1. Long-press `TELE`
    1. For the desired view, make `Layout` full screen
    1. Turn off `Top bar` & `Sliders+Trims` and select `Setup widgets`
    1. Long-press `Enter` and `Select widget`
    1. Scroll to the `iNav` widget and press `Enter`
    1. `RTN` to exit

### Using Lua Telemetry

#### On Taranis transmitters:
1. From the main screen on your transmitter, long-press `Page` (down d-pad on X-Lite)
1. If Lua Telemetry isn't on your first page, short-press `Page` till Lua Telemetry appears
1. To change Lua Telemetry configuration, press `Menu` (`Shift` on X-Lite)
1. It's a good idea to reset telemetry between flights by long-pressing Enter/dial and selecting `Reset telemetry` 

#### On Horus transmitters to run as a one-time script
1. From the main screen on your transmitter, long-press `SYS`
1. Short-press `PgUp/Dn` which views the SD card contents on the Transmitter
1. Locate the iNav script with: `[SCRIPTS]`, `[TELEMETRY]` then `iNav.lua`
1. Select `Execute` to run the script
1. To change Lua Telemetry configuration, press `SYS`
1. It's a good idea to reset telemetry between flights by long-pressing `RTN` and re-executing the `iNav.lua` script