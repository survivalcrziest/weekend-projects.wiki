2019.08.10

Raspberry Pi, with it's low power usage and highly performant network stack, is ideal to hook up to an external hard drive and use as a Media Server at home. Moreover, with VLC Player on my phone and Chromecast, I can basically stream from the Pi to my TV.

* A tutorial that works: https://www.raspberrypi.org/forums/viewtopic.php?t=56149
* To Update Ubuntu distro
    1. Update `/etc/hosts`:
```
93.93.128.193   mirrordirector.raspbian.org
93.93.128.191   archive.raspbian.org
```

    2. Update `/etc/apt/sources.list`:

```
# deb http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
deb http://legacy.raspbian.org/raspbian/ wheezy main contrib non-free rpi
```
    3. Update `/etc/apt/sources.list.d/`:
`# collabra line`

* Additional notes for tutorial:
    * Mount to /media/… instead of /mnt/… to avoid perms issues

* Further improvements:
    * hdparm to spin down hard drive when not in use?