This article needs to be completed.

There are frequently questions regarding the accuracy of the data reported by the Ruuvi tags (hence this FAQ).

The Bosch BME280 [datasheet](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280-DS002.pdf) provides the details:

* Humidity "Absolute accuracy tolerance &plusmn;3%RH" at 25&deg;C(77&deg;F)  within the 20..80%RH range. 
<!-- When operating within the 0..60&deg;C(32..140&deg;F) range -->
* Temperature

The response time, i.e. the time needed for the device to correctly report the data, is when there is 1m/sec airflow which within the enclosure should not be expected. This means that data reported may take a long time to accurately reflect the surrounding environment. 