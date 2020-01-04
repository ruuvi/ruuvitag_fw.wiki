This wiki documents the firmware available for the RuuviTag. 

# Version 2.5.9 is a stable release as of October 31, 2019.

### Modes
Tag has 3 modes: RAWv1, RAWv2, RAWv2_slow. Modes are cycled by a short button press and retained after reboot.

1. Tag is distributed starting in RAWv2 mode with the green LED blinking. It reports temperature, humidity, air pressure, instantaneous x-z-y acceleration values, battery voltage, Tx power, MovementCounter, MeasurementSequenceNUmber and the MAC address. This has been in use for over year and is supported by most of the community libraries. 
1. RAWv2_slow mode advertises at 5 * 1285 ms interval to save battery, in total 6420 ms + 0-10 ms.
1. RAWv1 with the red LED blinking only reports temperature, humidity, air pressure, instantaneous x-z-y acceleration values and Battery voltage
1. URL mode is deprecated 

NFC responds with FW version MAC and ID  and then reboots.

Long press on button "B" enters DeviceFirmwareUpdate mode for OverTheAir updating of the firmware via Nordic nRFconnect or nRFtools.

Default advertisement interval (fast) is 1280 ms + random interval to match Apple guidelines.

### Power
1. RAWv1 consumes 20 uA at 3 volts, expected runtime is 4 years
1. RAWv2 consumes 20 uA at 3 volts, expected runtime is 4 years
1. RAWv2_slow consumes 14 uA at 3 volts, expected runtime is 6 years
1. Power consumption is calculated at 3 V voltage, and life time is estimated at room temperature with a safety factor of 0.8

# Version 3x as of 1/04/20 - Alpha State

1. Only RAWv2 mode is supported with the green LED blinking. It reports temperature, humidity, air pressure, instantaneous x-z-y acceleration values, battery voltage, Tx power, MovementCounter, MeasurementSequenceNUmber and the MAC address.

Historical data is stored in the tag and is retrievable via Ruuvi Station for IOS.


The button is unused.




# Version 1x
 1.2.12, you can flash the full hex to your tag to restore the tag to original state. 

* Ruuvi firmware 1.2.12 is available in full at [GitHub Releases](https://github.com/ruuvi/ruuvitag_fw/releases/tag/1.3.6.1)
* Ruuvi FW beta version [2.2.2] has GATT connection and sends in data format 5 (also known as RAWv2) which has greater precision and movement counter for tracking physical activity of the tag
* Espruino Javascript interpreter DFU packet can be downloaded from [RuuviLab](lab.ruuvi.com/DFU)
* Eddystone beacon format is available at [GitHub Releases](https://github.com/ruuvi/ruuvitag_fw/releases/tag/1.3.6.1)

You can fork the repository to make your own modifications both for personal and commercial use. 