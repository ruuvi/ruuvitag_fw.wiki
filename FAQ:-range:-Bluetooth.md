The range of bluetooth and specifically the nRF52832 are very dependent on the radio materials blocking (like walls) between the transmitter and the receiver.

Another consideration is the interference caused by other devices including other bluetooth devices and other ruuvis!

The maximum with a clear line of sight is 800 meters.
Indoors, with standard home construction the range is more like 20 meters. 
In an office building it may be only 10 meters.

Since the regulations restrict the maximum power output, the best way to increase range is to us a more sensitive receiver. 

If ruuvi is acting as a beacon this means that the range is dependent on the phone or bluetooth receiver (like on a Raspberry Pi).

A possible means of extending the range is by adding a custom antenna.

The radio output power is set in the nordic Semiconductor n58532 TXPOWER register in the range from +4 to -40 dBm. see 23.14.10 of nRF52832 Product Specification v1.3

Your actual milage, i.e. range may vary.