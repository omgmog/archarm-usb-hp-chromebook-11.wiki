This page is a simple guide for making things nice after you've got the basic Arch Linux installed


## Wifi

Open the terminal and connect to your wifi using `wifi-menu mlan0`, after you're connected you can use `pacman` to install a nice wifi GUI:

```
$ pacman -S wicd wicd-gtk
$ systemctl enable wicd
$ reboot
```

Now you will have a tray icon to select and connect to your wifi network. By default, it will have your wireless interface (mlan0) listed as a wired interface. You can change this in the preferences:

```
Network Interfaces
Wireless interface: mlan0
Wired interface: <blank>
```