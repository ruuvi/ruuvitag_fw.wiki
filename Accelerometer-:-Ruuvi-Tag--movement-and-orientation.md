Ruuvi Tag includes a [LIS2DH12 accelerometer](https://www.st.com/en/mems-and-sensors/lis2dh12.html) made by STMicroelectronics. It can measure +-16 G accelerations up to 5,000 times a second. 

The Ruuvi firmware provides 2 different interpretations:

When the tag is moved in a combined X/Y/Z direction exceeding 64mG the "movementCounter" is incremented  and reported in [Format 05 (RAWv2)](https://github.com/ruuvi/ruuvi-sensor-protocols/blob/master/dataformat_05.md) packets. This has a range of 0 to 255. The 64mG reflects a rather subtle movement. This is very useful if the tag is usually in a static position and is occasionally bumped. The frequency of packet transmission is low ( as of [version2.5.9](https://lab.ruuvi.com/dfu/) ) 1.285 seconds in fast modes and 6.425 seconds in slow mode). The "movementCounter" may wrap and return unpredictable values if the tag is mounted on a vibrating surface.

The orientation of a (usually) static tag can be determined by examining the Acceleration-X, Y and Z values in [Format 03 (RAWv1)](https://github.com/ruuvi/ruuvi-sensor-protocols/blob/master/dataformat_03.md) and [Format 05 (RAWv2)](https://github.com/ruuvi/ruuvi-sensor-protocols/blob/master/dataformat_05.md) packets .Z will reflect the orientation i.e. flat like on a table or on edge.
Various use cases include [Monitor varmit trap](https://f.ruuvi.com/t/monitor-varmit-trap/4213), [Remote location flood reporting](https://f.ruuvi.com/t/remote-location-flood-reporting/4266)  and [Sump pump failure alert](https://f.ruuvi.com/t/sump-pump-failure-alert/4127/2).

If the tag is “on edge” X and Y can be used to understand a rotational position.