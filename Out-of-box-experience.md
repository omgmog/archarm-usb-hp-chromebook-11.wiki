This page is a simple guide for making things nice after you've got the basic Arch Linux installed

## Adding a new super user

It's recommended that you don't use the `root` user. Many applications will not work as root, and for good reason. You can add a new user with the following commands:
```
$ useradd -m <username>
$ passwd <username>
```

When that's done, you can then install `sudo` and add this user to the sudoers list:
```
$ pacman -S sudo
$ nano /etc/sudoers
```

Find the line below:
```
# %sudo ALL=(ALL) ALL
```
Remove the `#`:
```
%sudo ALL=(ALL) ALL
```
And lastly add your new user to the `sudo` group:
```
$ groupadd sudo
$ gpasswd -a <username> sudo
```
Now you can log out of the `root` user and login as your new super user.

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

## Trackpad
The trackpad should work nicely out of the box as we installed the necessary configuration files during the install. There are some settings you may want to change though, such as enabling 2-finger scrolling. You can do this in the following way:

### System > Preferences > Mouse

Go to the 'Touchpad' tab and change the settings as you like.

## Using extra packages from AUR

AUR is a great way to get new software that hasn't made it in to the main Arch repositories. There are a bunch of helpful wrappers out there to make using AUR easy. I prefer `packer` because it uses the same syntax as `pacman`.

```
$ sudo pacman -S packer
```

You can then use `packer` to search for and install packages from AUR. If you're going to be installing packages from AUR you will need the `base-devel` and `git` packages installed too:

```
$ sudo pacman -S base-devel git
```

## Battery status

To see how much battery you have left, you will need to install a GUI for this. I recommend `batti`:

```
$ packer -S batti
```

After it's installed, just launch `batti` from the application menu.

To make `batti` start when you login, go to:

### System > Preferences > Startup Applications

Add a new startup program, you'll just need to put `batti` for the command. Reboot and then `batti` should launch automatically when you log in.