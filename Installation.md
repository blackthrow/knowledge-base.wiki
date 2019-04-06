Download one of the prepared images. For Raspberry Pi 3b/3b+:

```
$ wget https://downloads.blackthrow.org/images/archlinux-rpi3-latest.img
```

Write the image to a removable media (i.e. sd card):

```
$ sudo dd if=archlinux-rpi3-latest.img of=/dev/mmcblk0p1 bs=4M
```
Place the card in your Raspberry Pi, attach Ethernet cable between the device and your router. Archlinux configures Ethernet device to use DHCP, **it won't work if you connect the device to your computer directly**, unless you turn your computer in the router. The easiest way to do so is to use NetworkManager's [shared to other computers](https://jeremy.visser.name/2009/03/simple-internet-connection-sharing-with-networkmanager/), this works on most distros out of box.

To determine what IP address has been assigned to the device, list your computer's arp table. The string `b8:27:eb` is OUI assigned to the Raspberry Pi Foundation.

```
$ arp -a | grep -i b8:27:eb
? (192.168.100.38) at b8:27:eb:e0:7f:57 [ether] on eth1
```

Find out whether you are able to connect to the device via SSH, using Archlinux's default credentials (**alarm**:**alarm**).

```
$ ssh alarm@<your-device-ip>
```

If SSH connection works, you may now proceed to [first boot configuration](First-boot-configuration).