## Data collection:

**Web page performance in-the-wild:** We measure the web page load timing, in terms of DNS, http request, response, and DOM, for a variety of web pages that the user loads. 

**Web page performance for top-Alexa sites:** We choose 10 web pages from the top 2000 Alexa sites, ignoring Adult pages and pages in a language other than English. We randomly choose 4 pages from Alexa ranking 1 to 500, another 3 pages from Alexa ranking 501 to 1500, and the remaining 3 pages from Alexa ranking 1501 to 2000. That selection guarantees diversity in the web page sizes. For each of these 10 web pages, we measure the page load timings.

**Download/Upload performance:** We collect measurements from our speed test server for the downlink/uplink performance as well as the ping latency and jitter. 

## Research Ethics:

During this measurement study, we will not ask the users for personally identifiable data (e.g., name, email, etc). Also, we will not collect any sensitive information (e.g.,IP address, location) that could be leveraged to know the users identity. Only the browsing URL will be collected; however, that will be anonymized and we will ask the users if they are willing to share this data for research purposes. 

## Metric:

* **Page Load Time (PLT) - ms:** It is the latency between when the web page is requested to when the page is fully loaded on the browser.
* **Download speed - Mbps:** It is the average download rate. The client browser opens multiple connections to the speed test server and tries to download several chunks of data. The average download rate is then calculated as the ratio between the downloaded chunk size and the time taken to download the data.
* **Upload speed - Mbps:** It is the average upload rate. With the same principles, the client browser tries to upload several chunks of data to the speed test server. Then the average upload rate is calculated as the ratio between the uploaded (and ACKed) data size to the time taken to upload it.
* **Latency - ms:** The average ping RTT latency between the client browser and the server. LibreSpeed sends 3 ping packets and calculates their average RTT.
* **Jitter - ms:** The variation of the ping latency and it is calculated as weighted average.
* **Estimated received signal strength - dBm:** It is an estimated calculation for the signal strength received at the ground station. The calculation is based on the serving satellite parameters (e.g., TX power, elevation angle, altitude) and the weather conditions. 

## Available datasets:

* **Starlink and OneWeb satellites TLE Data:** https://www.celestrak.com/NORAD/elements/
* **Weather data:** https://openweathermap.org/api. In the following is a sample of data that we can get:

        `{u'clouds': {u'all': 40},`<br>
         `u'name': u'London', `<br>
         `u'visibility': 10000, `<br>
         `u'sys': {u'country': u'GB', u'type': 2, u'id': 2019646, `<br>
 	          `u'sunrise': 1623296634, `<br>
 	          `u'sunset': 1623356175}, `<br>
         `u'weather': [{u'main': u'Clouds', `<br>
 	               `u'id': 802, `<br>
 	               `u'icon': u'03d', `<br>
                       `u'description': u'scattered clouds'}], `<br>
         `u'coord': {u'lat': 51.5085, u'lon': -0.1257}, `<br>
         `u'base': u'stations', `<br>
         `u'timezone': 3600, `<br>
         `u'dt': 1623314238, `<br>
         `u'main': {u'temp': 292.12, `<br>
 	           `u'temp_max': 293.85, `<br>
 	           `u'humidity': 78, `<br>
 	           `u'pressure': 1022, `<br>
 	           `u'temp_min': 289.76, `<br>
 	           `u'feels_like': 292.11}, `<br>
         `u'id': 2643743, `<br>
         `u'wind': {u'gust': 2.68, u'speed': 0.45, u'deg': 291}, `<br>
         `u'cod': 200}`<br>