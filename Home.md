# Welcome to the ruuvitag_fw wiki!

These are the firmware projects currently available under ruuvi_examples:

## ruuvi_firmware
This includes the firmware which is installed at the factory. It samples the temperature/humidity/air-pressure sensor and accelerometer.  Once powered it immediately transmits packets. The format, frequency and contents of the packets is changed by pressing the **B** button.

* In **raw V1 mode** (format code - 03) as indicated by a faint blinking red LED, packets are sent out which to be interpreted by one of several applications. One of which has been written collects data, stores it in an Influx data base which can be presented by Grafana. <br>

`libraries/ruuvi_sensor_formats/sensortag.h` creates packets.

* In  **raw V2** (format code - 05) - (introduced as of version 2.2.1) includes Tx power, a movement counter, a measurement sequence number and included the MAC as part of the packet payload(since Apple does not permit application access to the MAC in the packet header).

* RAWV2_slow reduces the frequency of the transmissions in an effort to extend the battery life.


As of July 2018 raw mode <a href=http://mybeacons.info/packetFormats.html#fmt03>format 03</a> is transmitted by the firmware loaded at the factory.<br>
As of February 2019 URL mode is deprecated.

Long press on button "B" enters DeviceFirmwareUpdate mode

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
