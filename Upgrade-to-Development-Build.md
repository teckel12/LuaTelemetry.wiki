> **Please note:** These instructions are for upgrading from a previous version of Lua Telemetry.  If you haven't yet installed Lua Telemetry, you'll need to first do a [full installation](https://github.com/iNavFlight/LuaTelemetry/wiki/Installation) and then follow these instructions.

Typically, the development branch of Lua Telemetry is fairly bug free.  For the most part, features are added and tested before merging to development.  To upgrade to the development build, use the following instructions:

1. Download [development.zip](https://github.com/iNavFlight/LuaTelemetry/archive/development.zip)
1. Open the `LuaTelemetry-development.zip` file
1. Open the `LuaTelemetry-development` folder and navigate to the `dist` folder
1. Copy the contents of the `dist` folder (both the `iNav.lua` file and `iNav` folder with contents) to the transmitter's SD card's `\SCRIPTS\TELEMETRY\` folder

<!--
Or...

1. Copy [`iNav.lua`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav.lua) - To your transmitter's `\SCRIPTS\TELEMETRY\` folder
1. Copy [`config.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/config.luac),
[`data.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/data.luac),
[`menu.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/menu.luac),
[`modes.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/modes.luac),
[`pilot.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/pilot.luac) &
[`view.luac`](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/view.luac) - To your transmitter's `\SCRIPTS\TELEMETRY\iNav\` folder
-->

You'll also sometimes need the latest INAV build to go along with the development branch of Lua Telemetry.  So it's also a good idea to [upgrade INAV](https://github.com/iNavFlight/inav/releases) to the latest release.  If there's ever an issue, you can roll back to the latest release by following the [upgrade](https://github.com/iNavFlight/LuaTelemetry/wiki/Upgrade) instructions.