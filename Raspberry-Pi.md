# Helpful resources for working with Raspberry Pi and Openframeworks

Before you get started, these apps are invaluable setup utilities for the rPi
* [Pi Bakery](http://www.pibakery.org/)
* [PiFinder](https://github.com/adafruit/Adafruit-Pi-Finder)

How to ssh into your rPi from Windows:
* [download Putty via Chocolatey](https://chocolatey.org/packages/putty)
* [How to SSH with Putty](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh/ssh-under-windows)

Need to back up or restore your rPi image?
* (https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card)

Want to work with a USB or flash drive storage?
* (https://devtidbits.com/2013/03/21/using-usb-external-hard-disk-flash-drives-with-to-your-raspberry-pi/)

Helpful Linux terminal commands for working with the rPi:
* Find all Pis on local network:
```
arp -na | grep -i b8:27:eb
#All raspberry devices MAC addresses started with B8:27:EB
```
* Reboot your Pi
```
sudo reboot
```
* Shutdown the Pi before unplugging power
```
sudo shutdown -h now
```
* Automatically mount any usb drive
```
sudo apt-get install usbmount
```
* [Assign a .local hostname to your pi so you don't need to ssh with its IP address](https://www.howtogeek.com/167190/how-and-why-to-assign-the-.local-domain-to-your-raspberry-pi/)

* [SETTING UP AN NGINX WEB SERVER ON A RASPBERRY PI](https://www.raspberrypi.org/documentation/remote-access/web-server/nginx.md)

# OpenFrameworks
* [Loading OF onto your raspberry pi](http://openframeworks.cc/setup/raspberrypi/raspberry-pi-getting-started-archlinux/)
* [Using commandline system commands within OF](http://openframeworks.cc/learning/08_other/system/)
* [OpenMax accelerated video player for openFrameworks on the Raspberry Pi](https://github.com/jvcleave/ofxOMXPlayer)
* [Running OF on rPi with no monitor (Headless operation)](http://openframeworks.cc/documentation/application/ofAppNoWindow/)

```
// in main.cpp
#include "ofAppNoWindow.h"
ofAppNoWindow window;
ofSetupOpenGL(&window,1024,768,OF_WINDOW);
```
