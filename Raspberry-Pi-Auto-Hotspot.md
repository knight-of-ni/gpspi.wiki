Another useful function is the ability to act as a wifi access point when outside your normal wifi network. This would, for instance, allow you to access the GPS data files from your phone while still outdoors.

## Auto-Hotspot
I am currently running a modified version of the [auto-hotspot](https://github.com/0unknwn/auto-hotspot) project. This project is designed for a Raspberry Pi with both wifi and ethernet nics, which the Pi Zero does not have. Consequently, I did not run the included installation script and instead manually modified my system to run auto-hotspot. I also modified the script itself to not look for a traditional Ethernet nic.

I have run into connectivity issues with this tool which have caused me to look for other solutions.

## Possible Alternatives
Evaluating these alternatives are on my to-do list:
- https://github.com/balena-io/wifi-connect
- https://github.com/gitbls/autoAP
