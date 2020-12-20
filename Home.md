# Welcome to the ruuvitag_fw wiki!

These are the firmware projects currently available under ruuvi_examples:

## ruuvi_firmware
This includes the firmware which is installed at the factory. It samples the temperature/humidity/air-pressure sensor and accelerometer.  Once powered it immediately transmits packets. See [the firmware versions](https://github.com/ruuvi/ruuvitag_fw/wiki/The-firmware-versions-for-the-RuuviTag).

## [Eddystone](https://developers.google.com/beacons/eddystone)
 core frames: 
* UID unique, static ID with a 10-byte Namespace component and a 6-byte Instance component.
* [TLM](https://github.com/google/eddystone/blob/master/eddystone-tlm/tlm-plain.md) Battery voltage, Temperature, Seconds since reset
* [URL](https://github.com/google/eddystone/tree/master/eddystone-url) max 17 encoded character URL
* [EID](https://github.com/google/eddystone/tree/master/eddystone-eid) Ephemeral ID 8 byte
* GATT service

## ble_app_beacon
* iBeacon proof-of-concept code. 

## test_drivers
* For developers, this example is for trying out drivers. 


# Table Of Contents for this Wiki 
* [Discovering Ruuvi Tag's MAC address and more](https://github.com/ruuvi/ruuvitag_fw/wiki/Discovering-Ruuvi-Tag's-MAC-address-and-more)
* [Dealing with the data](https://github.com/ruuvi/ruuvitag_fw/wiki/Dealing-with-the-data)
* [Accelerometer: Movement and orientation](https://github.com/ruuvi/ruuvitag_fw/wiki/Accelerometer-:-Ruuvi-Tag--movement-and-orientation)
* [Barometric-pressure](https://github.com/ruuvi/ruuvitag_fw/wiki/barometric-pressure-sensor)
* [Battery](https://github.com/ruuvi/ruuvitag_fw/wiki/FAQ:-battery)
* [Range](https://github.com/ruuvi/ruuvitag_fw/wiki/FAQ:-range:-Bluetooth)
* [RED LED of death](https://github.com/ruuvi/ruuvitag_fw/wiki/FAQ:-RED-LED-of-death)
* [Temperature and humidity accuracy](https://github.com/ruuvi/ruuvitag_fw/wiki/FAQ:-Temperature,-humidity-accuracy)
* [Transmission frequency prior to  3.x.x ](https://github.com/ruuvi/ruuvitag_fw/wiki/FAQ:-transmission-frequency)
* [Firmware versions](https://github.com/ruuvi/ruuvitag_fw/wiki/The-firmware-versions-for-the-RuuviTag)