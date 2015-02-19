## Intro 
As this script uses a lot of third-party sources for things, stuff will break often.

Running through the process to debug each step is a time-consuming process, and something that we're not going to be inclined to do every day -- because nobody likes wiping and reinstalling when they've got their Arch set up really nicely!

I'm running through the process "as a new user" and noting any quirks, problems, etc. and will eventually move fixes for them in to the master branch.

## Key
- :white_circle: - Noise, not an issue, but can be annoying
- :large_blue_circle: - Issue, can work around it, but would be better to fix
- :red_circle: - Broken, no fix as of yet.

## Process
1. Enable dev mode
2. Boot (`ctrl` + `d`)
3. "Browse as guest"
4. Switch to shell (`ctrl` + `alt` + `t`)
5. `shell`
6. `sudo su -`
7. `cd` to `/tmp`
8. Download `install.sh`
9. Install to `/dev/sda` with `sh install.sh /dev/sda`
10. Go through process and follow instructions
11. Make sure you've enabled booting from USB: `crossystem dev_boot_usb=1 dev_boot_signed_only=0`
12. Reboot and boot from USB (`ctrl` + `u`)

Now you should be in Arch Linux, booted from the USB...

1. Connect to your wifi: `wifi-menu mlan0`
2. Install `wget` and grab the `install.sh` if you don't already have it in `/`
3. Install to emmc: `sh install.sh /dev/mmcblk0`

## Installing to `/dev/sda`
All fine until `fix-systemd.sh`, then the following
- :white_circle: complaint about `archlinuxfr` database not being available, shouldn't affect anything as we're not using that repo at this point.

## Installing to `/dev/mmcblk0`
The method to install `parted` on Arch is different to chromeos, so using `dev_install` and `emerge` won't work.
