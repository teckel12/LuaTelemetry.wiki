Press the `Menu` button (`Shift` on X-Lite) to display the configuration options menu:

* Use the dial or +/- buttons to cycle through the menu or select the desired setting
* Press Enter/dial to select and deselect a menu option
* Press `Exit` to deselect a menu option or escape the configuration menu

![sample](https://github.com/iNavFlight/LuaTelemetry/blob/master/assets/iNavConfig.png "Configuration menu")

* **Battery View** - Total battery voltage / Cell voltage average (default: Total)
* **Battery Alert** - All battery alerts on, off or only critical alerts (default: All)
* **Cell Low** - Cell voltage for low battery warning (default: 3.5V) [[help](#suggested-battery-settings)]
* **Cell Critical** - Cell voltage for battery critical warning (default: 3.4V) [[help](#suggested-battery-settings)]
* **Fuel Unit** - Match to INAV CLI value `smartport_fuel_unit` (default: Percent) [[help](#suggested-battery-settings)]
* **Fuel Low** - Fuel percentage for low battery warning (default: 30%) [[help](#suggested-battery-settings)]
* **Fuel Critical** - Fuel percentage for battery critical warning (default: 20%) [[help](#suggested-battery-settings)]
* **Altitude Alert** - Turn on or off the altitude alert (default: On)
* **Max Altitude** - Altitude warning starts when over this value (default: 400ft or 120m)
* **Timer** - Show the automatic flight timer, timer1-3 or turn timer off (default: Auto)
* **Tx Voltage** - Display transmitter voltage as a graph and/or the numerical value (default: Both or Graph)
* **Rx Voltage** - Turn on or off the receiver voltage in the title (default: On)
* **Variometer** - Model altitude changes on Display, Beeper, or Voice notifications (default: Off)
* **Vario Steps** - If Variometer is set to Voice, select the altitude steps (default: 10' or 10m)
* **Voice Alerts** - All voice alerts on, off or only critical alerts (default: All)
* **Feedback** - Turn beeper and/or haptic feedback for alerts on or off (default: All)
* **RTH Feedback** - Return to home beeper and haptic feedback on or off (default: On)
* **HeadFree Fback** - Head free beeper and haptic feedback on or off (default: On)
* **RSSI Feedback** - RSSI beeper and haptic feedback on or off (default: On)
* **Speed Sensor** - Speed sensor to use, GPS or (if available) Pitot air speed (default: GPS)
* **GPS HDOP View** - View the GPS accuracy (HDOP) as a Graph or Decimal (default: Graph)
* **GPS Warning** - GPS accuracy (HDOP) to trigger warning (default: > 3.5 HDOP [at least 1 bar])
* **GPS Coords** - GPS coords as decimal, degrees/minutes or geocoding format (default: Decimal)
* **GPS** - Not a configuration option, shows the last GPS fix coordinates