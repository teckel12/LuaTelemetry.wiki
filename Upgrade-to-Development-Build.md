Typically, the development branch of Lua Telemetry is fairly bug free.  For the most part, features are added and tested before merging to the development branch.

If you're already running Lua Telemetry, you can upgrade to the development build by following these steps:

1. Copy [iNav.lua](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav.lua) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\` folder
1. Copy [config.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/config.luac) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\iNav\` folder
1. Copy [menu.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/menu.luac) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\iNav\` folder
1. Copy [pilot.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/pilot.luac) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\iNav\` folder
1. Copy [view.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/view.luac) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\iNav\` folder

> These instructions are for upgrading from a previous version of Lua Telemetry.  If you haven't yet installed Lua Telemetry, you'll need to first do a [full installation](https://github.com/iNavFlight/LuaTelemetry/wiki/Installation) and then follow the above instructions.

You'll also sometimes need the latest INAV build to go along with the development branch of Lua Telemetry.  So it's also a good idea to [upgrade INAV](https://github.com/iNavFlight/inav/releases) to the latest release.  If there's ever an issue, you can roll back to the latest release by following the [upgrade](https://github.com/iNavFlight/LuaTelemetry/wiki/Upgrade) instructions.