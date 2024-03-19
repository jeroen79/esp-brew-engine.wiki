Its recomended to flash with loader, that way you can always go into recovery mode and flash new firmwares.


## Setup Dev Enviroment

install esp-idf >= 5.1.2
run . ./export.sh in esp-idf folder


## Build and flash the loader.

```bash
cd loader
idf.py fullclean
idf.py set-target esp32
idf.py build flash monitor
```

## Build Release

```bash
cd ..
./createrelease.sh
```

## Upload Firmware

- Connect to the wifi EspBrewEngine with password EspBrewEngine123
- Navigate to http://192.168.4.1
- Flash release (releases/esp-brew-engine_esp32_1_*_0.bin)
- Wait for reboot
- Goto Settings -> Wifi and configure your wifi.
- Restart Device
- Navigate to http://brewengine/
- Start Brewing!
- Ship or buy me a beer!