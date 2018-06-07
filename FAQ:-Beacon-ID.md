Ruuvi tags are based on the Nordic Semiconductor N52832 System On a Chip which includes bluetooth radio.

The chip has several identifiers:
The MAC address: This is included in the bluetooth packet header. Unlike Network Interface Cards which have a manufacturers prefix and a unique remaining address, bluetooth MACs are simply a random 6 byte number. For example  several samples of N52832 have addresses of C4:C1:A5:FB:6D:46, 4C:32:75:97:3B:AE, F2:C0:C6:43:AD:03. The address is broadcast in the bluetooth header and is stored in the chip at (see nRF52832 Product Specification 􏰁􏰂􏰃v1.2 