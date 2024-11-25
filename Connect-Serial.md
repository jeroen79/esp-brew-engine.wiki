To flash esp32 you need a serial connection to your pc

The Easiest way it to use a USB => Serial adapter:

Make sure you buy or use one that is 3.3V, also make sure if it has jumpers it is set to 3.3V

When using the relay board the serial should be connected to the p5 header:
(Pin assignment is on the bottom of the board)

| ESP 32   | Adapter |
| -------- | ------- |
| GND      | GND     |
| RX       | TX      |
| TX       | RX      |

When using other boards look in you board documentation, it will surly be provided.

### Flashing

When the flashing procedure start press both RESET (EN) and BOOT buttons, then release first the RESET (EN) button and then also the BOOT button. After the flashing software will recognize the hardware.
