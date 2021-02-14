Apps ruuvi.station for android and ruuvi.station.ios for iPhone will discover tags and allow you to add them.

There is a great application that runs on a Mac at

[https://github.com/balda/ruuvitag-discovery](https://github.com/balda/ruuvitag-discovery)

If you already have ruuviCollector running you can list ALL the MAC address in the database using:
<pre>
influx  -precision rfc3339 -database ruuvi  -host MyRpi 

SELECT last(mac), count(temperature) FROM ruuvi.autogen.ruuvi_measurements GROUP BY mac 
</pre>
Either directly on the raspberry pi or from another "host" where influx is installed.


This may take a little while (3-5 minutes) if you are running the ruuviCollector on a tiny little Pi Zero.


<!--  oops that didn't work
If you have curl installed you can use something like:
<pre>curl --silent --show-error --get 'http://MyRpi:8086/query?' --data-urlencode "db=ruuvi" --data-urlencode \
"q=SELECT last(mac), count(temperature) FROM ruuvi.autogen.ruuvi_measurements GROUP BY Mac  " -->
</pre>