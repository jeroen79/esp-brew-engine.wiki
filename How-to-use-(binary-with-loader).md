Its recomended to flash with loader, that way you can always go into recovery mode and flash new firmwares over wifi.

- [Connect Serial](https://github.com/jeroen79/esp-brew-engine/wiki/Connect-Serial)
- Download the binary loader release (esp-brew-engine-loader-*.bin).
- Flash esp-brew-engine-loader_*.bin to esp using your favorite flash tool.
    - Tasmota-PyFlasher-1.0
    - https://espressif.github.io/esptool-js/ (address 0x0)
    - https://github.com/espressif/esptool/ (esptool write_flash 0x0 esp-brew-engine-loader_*.bin)
    - Esp tool bundeled withesp-idf (python -m esptool write_flash 0x0 esp-brew-engine-loader_*.bin)
    - ...

- Download latest release (esp-brew-engine-*.bin) to computer.
- Reboot device
- Connect to the wifi EspBrewEngine with password EspBrewEngine123
- Navigate to http://192.168.4.1
- Flash release
- Wait for reboot
- Goto Settings -> Wifi and configure your wifi.
- Restart Device
- Navigate to http://brewengine/
- Start Brewing!
- Ship or buy me a beer!
