### Z-Wave JS 15.32.3...15.33.0

#### Features

- Explain the Gecko bootloader error codes after a failed controller firmware update

#### Bugfixes

- Controller firmware updates are much less likely to leave the controller stuck in the bootloader. Uploads restart after a timeout, unacknowledged blocks are resent, and failed transfers are cancelled before leaving the bootloader
- Fixed bootloader detection on systems where the line break arrives in a separate data chunk
- Tolerate slightly malformed SmartStart QR codes, like the one on the Heatit Z-TRM6
- Work around an SDK issue that could cause an NVM restore to prevent further firmware upgrades of the controller
- Adding associations now respects the multi channel flag for association groups that the configuration file defines on endpoint 0
- Fixed an issue where non-ZIP firmware updates could fail
- Multi-part messages from different endpoints of the same device are no longer mixed up

#### Config file changes

- Add Boundary siren, contact and motion sensors
- Add eZLO Flood Sensor
- Add Jasco 76595 / ZWN3019 toggle dimmer
- Add Fakro ARZ Z-Wave Solar (non-Z-Wave+)
- Add Monster Cable IWS1000S
- Add McoHome MH-S311-SL touch panel switch
- Add product ID `0xfe0e` to Minoston MP21ZP
- Add hardware revision `0x3902` of MH3901-Z
- Allow manual entry for the LED intensity parameters of Inovelli LZW30
- Allow disabling the temperature threshold of Zooz ZSE11 800LR
- Idle the water leak notification on Ecolink FLF-ZWAVE5 when the probe dries
- Expose Basic Set of Shelly Wave 1PM as events
- Override User Code capabilities for Kaadas locks `0x00c7` and `0x00c8`
- Add water mode, laser resolution and endpoint names to Quby EN00
- Label endpoints of multi channel devices for child device grouping, including Zooz ZEN14 and Aeotec DSC11

### Z-Wave JS UI 11.26.2...11.27.2

#### Features

- New floorplan mode for the network graph. Upload a picture of each floor, place your nodes on it and see their routes, speeds, battery levels and weak links where the devices really are
- Refresh all neighbors from the Mesh page

#### Bugfixes

- Clear stale firmware update notifications after an update and after a bulk check
- Stream large debug captures and always clean up their temporary files
- Accept slightly malformed SmartStart QR codes when scanning
- Health check results always show both ping directions
- The SmartStart table remembers its page size and sort order
- Devices no longer show up twice in the device list of the gateway value settings
- Empty security keys no longer count as duplicates when generating keys
- Show the Long Range protocol of SmartStart entries and allow editing it
- The Zniffer shows the correct route direction for direct frames

### Detailed changelogs

- [Z-Wave JS UI 11.27.2](https://github.com/zwave-js/zwave-js-ui/releases/tag/v11.27.2)
- [Z-Wave JS UI 11.27.1](https://github.com/zwave-js/zwave-js-ui/releases/tag/v11.27.1)
- [Z-Wave JS UI 11.27.0](https://github.com/zwave-js/zwave-js-ui/releases/tag/v11.27.0)
- [Z-Wave JS 15.33.0](https://github.com/zwave-js/zwave-js/releases/tag/v15.33.0)
- [Z-Wave JS 15.32.4](https://github.com/zwave-js/zwave-js/releases/tag/v15.32.4)