Apps ruuvi.station for android and ruuvi.station.ios for iPhone will discover tags and allow you to add them.

There is a great application that runs on a Mac at

[https://github.com/balda/ruuvitag-discovery](https://github.com/balda/ruuvitag-discovery)

If you already have ruuviCollector running you can list ALL the MAC address in the database using:
<pre>
influx  -precision rfc3339 -database ruuvi  -host MyRpi 

SELECT last(mac), count(temperature) FROM ruuvi.autogen.ruuvi_measurements GROUP BY mac 

</pre>