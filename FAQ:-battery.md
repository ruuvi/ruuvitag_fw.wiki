The ruuvi tag has been distributed with a 3 volt, 950mAh CR2477 battery (since mm.dd.yy) with an environmental operating range of -40/+85°C.

There is a very concerted effort that the distributed software use little power. As of version 2.2.2 the  average current is 30 uA. At 23°C lifetime is greater than 1 year.

The nRF52832 specifications state recommended 3.6 to 1.7 volt supply. It provides brownout warnings at tenth volt variations from 2.8 to 1.7.

Most lithium (Lithium / Manganese Dioxide (Li/MnO2)) batteries start at just over 3.00V and drop to 3.00 within several hours after load is applied. They continue to output 3.00 volt for months (depending on temperature) with the as distributed ruuvi software. At some point they drop rapidly to 2.00 volts and then stop outputting. Self-discharge: less than 1% per year at 23°C. Shelf life: up to 10 years at max. 23°C.

What's the diameter of a CR2450 battery, 24.50mm, same as other 24xx cells.

Of course not using a coin battery and using another 3 Volt battery or other source is always a possibility. Including pairing LiFeS2 AA 1.5V.
See 

Informative graphs at [Renata Design Guide](http://www.renata.com/fileadmin/downloads/designersguide/DesignersGuide-2011_080813.pdf)

Effects of temperature [Energizer](http://data.energizer.com/pdfs/temperat.pdf) lithium coin.

The battery shipped with the kickstart shipments was the 490mAh [CR2450HT](http://shop.battex.cz/pdf/CR2450HT.pdf)