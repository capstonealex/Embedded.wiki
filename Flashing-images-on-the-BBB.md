## Checking current OS/kernel version
Use one of the following. They give different level of details.
* `cat /etc/os-release`
* `lsb_release -a`
* `hostnamectl`
* `uname -r` to get just kernel

## Getting and flashing BBB images
1. Get latest image from `https://beagleboard.org/latest-images`. The regular version has a GUI while the IOT version does not.
2. Use [etcher](https://www.balena.io/etcher/) to install the image onto an SD card (>2GB). If using an alternate tool like UNetbootin, you may have to first extract the image.
3. You can now either live boot of the SD card or flash the image onto the beagle bone.
### Live booting of the image
Power off the BBB and insert the SD card. 
### Flashing the image
