Its recomended to flash with loader, that way you can always go into recovery mode and flash new firmwares.

- Build and flash the loader.

```bash
cd loader
idf.py fullclean
idf.py set-target esp32
idf.py build flash monitor
```

- Connect to the wifi EspBrewEngine with password EspBrewEngine123
- Navigate to http://192.168.4.1
- Build latest release

```bash
idf.py fullclean
idf.py set-target esp32
idf.py build
```
- Flash release (build/esp-brew-engine.bin)
- Wait for reboot
- Goto Settings -> Wifi and configure your wifi.
- Restart Device
- Navigate to http://brewengine/
- Start Brewing!
- Ship or buy me a beer!