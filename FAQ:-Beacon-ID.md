Ruuvi tags are based on the Nordic Semiconductor N52832 System On a Chip which includes bluetooth radio.

The chip has several identifiers. None are printed on the ruuvi enclosure so determining the ID can be done by monitoring the nearby beacons( with Nordic nRFconnect for exmple), checking the signal strength (RSSI) and switching modes with the "B" button.

The MAC address can also be read via NFC scan on official Ruuvi firmware

<ul>
<li>The MAC address: Unlike Network Interface Cards which have a manufacturers prefix and a unique device address, bluetooth MACs are simply a random 6 byte number. For example  several samples of nRF52832 have addresses of  C7:10:3C:68:24:C2, C4:C1:A5:FB:6D:46, F2:C0:C6:43:AD:03. The MAC address is taken from the chip's NRF_FICR->DEVICEADDR[0..1], a 64bit (sic) value in reverse order. The high order 2 bits are always on so if the DEVICEADDR contains C2 24 68 3C 10 87 the advertised MAC will be C7:10:3C:68:24:C2.  When the tag is in boot mode  (after holding the B button, pressing Reset and releasing B as indicated by a solid RED broadcasting as "RuuviBoot" ) the MAC is broadcast as one higher then when running the applications. For example while in boot mode  C7:10:3C:68:24:<b>C3</b> and in the application C7:10:3C:68:24:<b>C2</b>.
 (see nRF52832 Product Specification v1.3 section 13.1.3 and 23.2 Packet configuration) Section 23.14 Registers includes the ...

It is broadcast in the bluetooth header. This is NOT available to Apple APplication Interfaces.

raw/highres format 05: MAC is replicated in the data portion of packet since April 2018. See <a href=http://mybeacons.info/packetFormats.html#highres target=MBh>MyBeacons.info/packetFormats</a>.

<li> BEACON ID : in URL format 04: The first byte of DEVICEID is included as the last character of the the URL since Sept 2017 and displayed as a integer by ruu.vi. See <a href=http://mybeacons.info/packetFormats.html#four target=MBU>MyBeacons.info/packetFormats.html</a> For Example DEVICEID of 1A D8 3B D2 F1 A1 2C 54 reports BEACON ID 71.

<li>BLE name: The  second and first bytes of DEVICEADDR[0], aka the fifth and sixth bytes of the MAC (in lower case) are used,  for example Ruuvi24c2.

</ul>

<li> DEVICEID[0..1] 
<li> DEVICEADDR[0..1] , DEVICEADDRTYPE ( public:0, random:1)
<li> NFC Tag Header: NFC.TAGHEADER0..1. (see 13.1.38)
<li> userID 
</ul>


 