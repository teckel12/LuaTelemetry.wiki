Typically, the development branch of Lua Telemetry is fairly bug free.  For the most part, I add features and test before merging to the development branch.  If there's ever an issue, you can always just roll back to the master branch.

These instructions are for upgrading from a previous version of Lua Telemetry, not a new install.  If you haven't installed Lua Telemetry yet, please do a [full install](https://github.com/iNavFlight/LuaTelemetry/wiki/Installation) first before installing the development build.

1. [iNav.lua](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav.lua) - To your `\SCRIPTS\TELEMETRY\` folder which replaces the current `iNav.lua` file
1. [config.luac](https://github.com/iNavFlight/LuaTelemetry/raw/development/dist/iNav/config.luac) - To your `\SCRIPTS\TELEMETRY\iNav\` folder, this is a new file

You'll also sometimes need the latest INAV build to go along with the development branch of Lua Telemetry.  So it's also a good idea to [upgrade INAV](https://github.com/iNavFlight/inav) to the latest release.