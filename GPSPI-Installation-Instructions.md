## Bill of Materials
* A Raspberry Pi Zero is preferred, due to its smaller size, but any Pi will do.
* A case for the Raspberry Pi. The [official Pi Zero case](https://www.amazon.com/Official-Raspberry-Pi-Zero-Case/dp/B06Y593MHV/ref=sr_1_6?dchild=1&keywords=raspberry+pi+zero+case&qid=1599506203&sr=8-6) works well because it also houses the camera.
* A Raspberry Pi camera. I chose one with a [wide angle lens](https://www.amazon.com/gp/product/B083PW4BLH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) but in hindsight it did not seem worth the extra $$ for this application.
* Any GPS compatible with the [GPSD project](https://gitlab.com/gpsd/gpsd). I used [this one](https://www.amazon.com/gp/product/B078Y52FGQ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1).
* [USB micro adapter](https://www.amazon.com/gp/product/B015GZOHKW/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) if the GPS unit has a USB Type A connector
* Optional [USB Power switch](https://www.amazon.com/gp/product/B018BFWLRU/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* [DS18B20 temperature sensor](https://www.amazon.com/Stainless-Package-Waterproof-DS18b20-Temperature/dp/B07S8QDWXD/ref=sr_1_1?dchild=1&keywords=DS18B20&qid=1599502947&refinements=p_85%3A2470955011&rnid=2470954011&rps=1&sr=8-1)
* Velcro
* [USB Powerbank](https://www.amazon.com/gp/product/B0194WDVHI/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* Something to hold all the pieces, such as a [shoulder strap mounted smartphone case](https://www.amazon.com/gp/product/B0821HFZBG/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1).

## Prerequisites
These instructions assume a basic working knowledge of the Linux command-line. It is expected the operating system has already been installed on the Raspberry Pi and the Pi Camera has been tested to work using [raspistill](https://www.raspberrypi.org/documentation/usage/camera/raspicam/raspistill.md). 

## Step 1 - Configure OS and Install GPS Dependencies
Follow this excellent [guide from Adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/overview) to wire and enable the DS18B20 temperature sensor.

Attach the GPS unit and power up the Pi if you have not already.

After the hardware is assembled and the Raspberry Pi is operational, install the following packages:
```
sudo apt-get install ntp gpsd gpsd-clients python-gps python-geopy \
     python-tz python-dateutil python-rpi.gpio
```

Add these lines to `/boot/config.txt`:
```
# Disable the pi ACT LED
dtparam=act_led_trigger=none
dtparam=act_led_activelow=on

# Disable pi Camera LED
disable_camera_led=1

[All]
gpu_mem=128
```
This will increase the amount of memory dedicated to the gpu (for the camera) and will disable the LED's, to conserve a small amount of power. Initially, you may want to leave the LED's enabled for troubleshooting purposes.

## Step 2 - Configure GPSD
Create a gps user and add it to the dialout group:
```
sudo useradd gps
sudo gpasswd -a gps dialout
```
While you are at it, add **your** user account to the dialout group as well. This will allow you to poll the gps without using `sudo`.

Create the file `/etc/systemd/system/gpsd.service` and add the following content:
```
[Unit]
Description=GPS (Global Positioning System) Daemon
# Needed with chrony SOCK refclock
After=chronyd.service network.target

[Service]
Type=forking
EnvironmentFile=-/etc/default/gpsd
ExecStart=/usr/sbin/gpsd $DEVICES $GPSD_OPTIONS -F $GPSD_SOCKET
Restart=always

[Install]
WantedBy=multi-user.target
```
Create or modify the file `/etc/default/gpsd` to include the following content (only):
```
# Default settings for the gpsd init script and the hotplug wrapper.

# Start the gpsd daemon automatically at boot time
START_DAEMON="false"

# Use USB hotplugging to add new USB devices automatically to the daemon
USBAUTO="true"

# Devices gpsd should collect to at boot time.
# They need to be read/writeable, either by user gpsd or the group dialout.
DEVICES="/dev/ttyACM0"

# Other options you want to pass to gpsd
GPSD_SOCKET="/var/run/gpsd.sock"
GPSD_OPTIONS="-n"
```
**NOTE:** Set the DEVICES variable to match the device name of your GPS unit. On my system it was `/dev/ttyACM0`, but yours may differ.

Enable and start the GPSD daemon:
```
sudo systemctl daemon-reload
sudo systemctl enable --now gpsd
sudo systemctl status gpsd
```
Systemctl should report the deamon is running. Verify you are receiving data from your GPS with the following command:
```
cgps -s
```
If no data is being received, then move to a different location, preferably outside.

Do not proceed until this step is successful!

## Step 3 - Configure NTP
Append the following text to the end of `/etc/ntp.conf`:
```
# GPS Serial data reference
server 127.127.28.0 minpoll 4 maxpoll 4
fudge 127.127.28.0 flag1 1 time1 0.0 refid GPS

# GPS PPS reference
server 127.127.28.1 minpoll 4 maxpoll 4 prefer
fudge 127.127.28.1 flag1 1 refid PPS
```
This will configure the Pi to get its time directly from the GPS unit, no Internet required.

Copy the ntp service file to `/etc/systemd/system`:
```
sudo cp /lib/systemd/system/ntp.service /etc/systemd/system/
```
Configure NTP to start after GPSD by changing the "After" line in `/etc/systemd/system/ntp.service` to the following
```
After=network.target gpsd.service
```
Enable and (re)start the NTP service:
```
sudo systemctl daemon-reload
sudo systemctl enable --now ntp
```
Verify NTP is syncing the time with the GPS unit with `ntpq -p`.
The output should be similar to the following:
```
    remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
 0.debian.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.002
 1.debian.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.002
 2.debian.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.002
 3.debian.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.002
*SHM(0)          .GPS.            0 l    7   16  377    0.000   -3.386   1.719
 SHM(1)          .PPS.            0 l    -   16    0    0.000    0.000   0.000
```
## Step 4 - Install the GPS logger files
Clone the GPSPI repo and copy the files into place:
```
cd
git clone https://github.com/knight-of-ni/gpspi
cd gpspi
sudo cp gpslogger/gpslogger.py /usr/local/bin/
sudo cp gpslogger.service /etc/systemd/system/
```
Create the target folder for the photos and csv files:
```
sudo mkdir -p /usr/local/gpsdata
sudo chown gps:dialout /usr/local/gpsdata
```
Verify GPSLogger can retrieve data from the GPS as the gps user:
```
su gps
/usr/local/bin/gpslogger.py
```

Be patient, as the script is not intended to run quickly. It will take at least 10-20 seconds before the initial data-point appears on the console. Once successful, press CTRL-C to exit the program. Inspect `/usr/local/gpsdata`. There should be a new subfolder created, containing a csv file and one or more jpg photos. 

Finally, configure the script to start as a service automatically at boot:
```
sudo systemctl enable --now gpslogger
```

You may want to consider file sharing and auto-hotspot functionality for your device. See the other pages in this wiki for details.