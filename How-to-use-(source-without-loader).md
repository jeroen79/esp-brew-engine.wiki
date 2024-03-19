## Setup Dev Enviroment

install esp-idf >= 5.1.2
run . ./export.sh in esp-idf folder

## Configure the project

```bash
idf.py fullclean
```

```bash
idf.py set-target esp32   
```
valid targets are: esp32, esp32s2, esp32c3, esp32c6, esp32h2, esp32c2, esp32s3

```bash
idf.py menuconfig 
```

Go into "BrewEngine Config" and configure wifi and IO's.

## Build and flash

```bash
idf.py build flash monitor
```

## Connect

- Connect to the wifi EspBrewEngine with password EspBrewEngine123
- Navigate to http://192.168.4.1
- Goto Settings -> Wifi and configure your wifi.
- Restart Device
- Navigate to http://brewengine/
- Start Brewing!
- Ship or buy me a beer!
