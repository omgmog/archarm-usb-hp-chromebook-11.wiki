This page is a simple guide for making things nice after you've got the basic Arch Linux installed


## Wifi

Open the terminal and connect to your wifi using `wifi-menu mlan0`, after you're connected you can use `pacman` to install a nice wifi GUI:

```
$ pacman -S wicd wicd-gtk
$ systemctl enable wicd
$ reboot
```

Now you will have a tray icon to select and connect to your wifi network.