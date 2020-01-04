This wiki documents the firmware available for the RuuviTag. 

As of  Oct 31, 2019 version 2.5.9 is a stable release.

1. Default advertisement interval (fast) is now 1280 ms + random interval to match apple guidelines.
1. The data format 5 / RAWv2 has been in use for over year and is supported by most of the community libraries.
URL mode is deprecated and replaced by RAWv2 mode (data format 5).
1. Tag has 3 modes: RAWv1, RAWv2, RAWv2_slow.
1. Slow mode advertises at 5 * 1285 ms interval to save battery, in total 6420 ms + 0-10 ms.
1. Tag reboots after NFC read to work around occasional hang after NFC read.
1. Mode is stored to flash and read from flash after reboot.
1. Long press on button "B" enters DFU mode
1. Tag boots in RAWv2 mode, and modes are cycled by a short button press.
1. Red led blinks on RAWv1 mode and green led blinks on RAWv2 mode.
1. 
1. RAWv1 consumes 20 uA at 3 volts, expected runtime is 4 years
1. RAWv2 consumes 20 uA at 3 volts, expected runtime is 4 years
1. RAWv2_slow consumes 14 uA at 3 volts, expected runtime is 6 years
1. Power consumption is calculated at 3 V voltage, and life time is estimated at room temperature with a safety factor of 0.8



 1.2.12, you can flash the full hex to your tag to restore the tag to original state. 

* Ruuvi firmware 1.2.12 is available in full at [GitHub Releases](https://github.com/ruuvi/ruuvitag_fw/releases/tag/1.3.6.1)
* Ruuvi FW beta version [2.2.2] has GATT connection and sends in data format 5 (also known as RAWv2) which has greater precision and movement counter for tracking physical activity of the tag
* Espruino Javascript interpreter DFU packet can be downloaded from [RuuviLab](lab.ruuvi.com/DFU)
* Eddystone beacon format is available at [GitHub Releases](https://github.com/ruuvi/ruuvitag_fw/releases/tag/1.3.6.1)

You can fork the repository to make your own modifications both for personal and commercial use. 