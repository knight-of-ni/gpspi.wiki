There are many different ways to share the GPS data files with other computers on your local LAN. 

One way, which allows greatest compatibility with Windows PC's, is to install samba.

Detailed instructions for accomplishing this can be found in the [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/remote-access/samba.md).

For reference, here are the changes I made to `/etc/samba/smb.conf`:
```
[global]
   workgroup = MYWORKGROUP
   netbios name = gpspi
   server string = Raspberry Pi Zero GPS data and photo logger

[gpsdata]
   comment = Route info and geotagged photos
   browseable = yes
   path = /usr/local/gpsdata
   printable = no
   guest ok = yes
   read only = yes
```

In my case, I did not care to require login credentials to access the shared folder. Your requirements may differ.