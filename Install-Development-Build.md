Typically, the development branch of Lua Telemetry is fairly bug free.  For the most part, Features are added and tested before merging to the development branch.  If there is ever an issue, you just need to [install the latest release](https://github.com/iNavFlight/LuaTelemetry/wiki/Upgrade) to roll back.

These instructions are for upgrading from a previous version of Lua Telemetry, not a new install.  If you haven't installed Lua Telemetry yet, please do a [full installation](https://github.com/iNavFlight/LuaTelemetry/wiki/Installation) first before installing the development build.

1. Copy [iNav.lua](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav.lua) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\` folder
1. Copy [config.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/config.luac) - To your transmitter's SD card's `\SCRIPTS\TELEMETRY\iNav\` folder

You'll also sometimes need the latest INAV build to go along with the development branch of Lua Telemetry.  So it's also a good idea to [upgrade INAV](https://github.com/iNavFlight/inav/releases) to the latest release.