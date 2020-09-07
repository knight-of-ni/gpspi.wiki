![gpspi](https://user-images.githubusercontent.com/5150042/92418090-5b8bd580-f12b-11ea-979b-6ba6d757fad9.jpg)

# Design Goals

Instead of constantly polling the GPS device, Gpslogger has been designed to poll the device every X seconds and then take a photo only after Y feet have been traveled. Default values for X & Y are 10 seconds and 100 feet, respectively.

Gpslogger was designed to take photos, while moving from one approximate area to another. GPS accuracy was not a priority. Consequently, it will use any non-zero latitude and longitude coordinates received from the GPS device. It does not check whether the values are reasonable (other than nonzero), nor does it care about the number of satellites used, nor a "fix". 

# Commandline help
Gpslogger accepts the following parameters:
```
usage: gpslogger.py [-h] [-q] [-p PATH] [-t POLL] [-d DIST]

optional arguments:
  -h, --help  show this help message and exit
  -q          Don't write to stdout
  -p PATH     Absolute path to the desination folder
  -t POLL     Time in seconds to wait before calling the main worker loop
  -d DIST     Distance in feet to travel before writing a new data point
```
