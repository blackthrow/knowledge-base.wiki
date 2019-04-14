Download bootable image for your device:

```
$ wget !!TODO!!
```
**Bootable images are not ready, yet. Use Arch Linux ARM [guide](https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-3#installation) to install the base system. This must be resolved in the future!**

Write the image on an SD card:

```
$ sudo dd if=archlinux-rpi3-latest.img of=/dev/mmcblk0p1 bs=4M
```

Place the card in your device, attach Ethernet cable to the device with connection to the Internet, and wait for it to boot. After few seconds, your device should be accessible via SSH. To determine what IP address has been assigned to the device, listen for ARP requests or consult your router's administration dashboard. The device has MAC address that begins with `b8:27:eb` - that's OUI assigned to the Raspberry Pi Foundation.

Things become much simpler if you can connect the device to a display and keyboard.

Use Arch Linux default credentials **alarm:alarm** to log in.

When logged in, proceed to [first boot configuration](First-boot-configuration).