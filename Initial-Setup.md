# Configure

Boot the Pi from the pre-formatted SD card and choose the Raspbian Lite image. Alternatively, image the SD card using a fresh image - http://www.raspberrypi.org/downloads

Complete the initial install wizard, make sure to set the internationalization to EN/US

Connect the Pi to a monitor and boot it to the login prompt

Note the MAC address of ETH0

`ifconfig`

Enable SSH at boot

`sudo systemctl enable ssh`

Start the SSH daemon

`sudo systemctl start ssh`

SSH into the Raspberry Pi (use Putty or WSL) via the IP received from DHCP. The default user/pass is pi/raspberry

Run the initial Raspberry Pi Configuration Tool

`sudo raspi-config`

Choose option 8 to Update the tool

Choose option 7, then A1 to expand the filesystem to the entire SD card (if Raspbian was installed via NOOBS, it is already expanded)

Choose option 2, then N1, you will now be able to specify a hostname

Choose the Finish option and Yes to the prompt to confirm a reboot

After the Pi reboots, SSH back in and continue with the configuration steps

Update the Raspberry Pi firmware

`sudo rpi-update`

Update the list of available packages and their versions

`sudo apt-get update`

Install newer versions of available packages

`sudo apt-get upgrade`