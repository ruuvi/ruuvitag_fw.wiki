Ruuvi tags are based on the Nordic Semiconductor N52832 System On a Chip which includes bluetooth radio.

The chip has several identifiers. None are printed on the enclosure so determining the ID must be done by monitoring the nearby beacons, checking the signal strength (RSSI) and switching modes with the "B" button.

* The MAC address: This is included in the bluetooth packet header. Unlike Network Interface Cards which have a manufacturers prefix and a unique remaining address, bluetooth MACs are simply a random 6 byte number. For example  several samples of N52832 have addresses of C4:C1:A5:FB:6D:46, 4C:32:75:97:3B:AE, F2:C0:C6:43:AD:03. The address is  stored in the chip at NRF_FICR->DEVICEID (see nRF52832 Product Specification v1.3 section 23.2 Packet configuration) Section 23.14 Registers includes the 

It broadcast in the bluetooth header. This is NOT available to Apple APplication interfaces.

<ul>in the distributed firmware 
<li> It is replicated in the data portion of the raw/highres format 05 packet since May 2018. See [MyBeacons.info/packetFormats.html](http://mybeacons.info/packetFormats.html#highres)

<li>The first byte is included as the last character of the distributed the URL format 04 URL (since Sept 2-018) and displayed as a integer by ruu.vi as BEACON ID then  . See [MyBeacons.info/packetFormats.html](http://mybeacons.info/packetFormats.html#four]
<ul>

* userID
