This still needs to be finished up. As is, all of the configuration is covered, but not the actual usage. I was primarily using this guide to build this out - http://www.teambsf.com/warpi2dotoh/war-pi-2-1-building-with-pi3/

# Configure

## Install the Kismet dependencies

`sudo apt-get install gpsd`

`sudo apt-get install libncurses5 libncurses5-dev`

`sudo apt-get install libnl1 libnl-dev`

`sudo apt-get install libpcap-dev libpcap0.8 libpcap0.8-dev`

Download the most recent Wireshark IEEE OUI file for Kismet to correlate detected MACs to manufacturers

`wget -O manuf 'https://code.wireshark.org/review/gitweb?p=wireshark.git;a=blob_plain;f=manuf;hb=HEAD'`

`sudo mv manuf /etc/.`

## Download, compile, and install Kismet

`wget https://www.kismetwireless.net/code/kismet-2016-07-R1.tar.xz`

`sudo tar -xf kismet-2016-07-R1.tar.xz`

`cd kismet-2016-07-R1/`

`sudo ./configure`

`sudo make dep`

`sudo make`

`sudo make install`

`sudo rm kismet-2016-07-R1.tar.xz`

## Configure Kismet

Set the logging location and interval

`sed -i 's/# logprefix=\/some\/path\/to\/logs/logprefix=\/home\/pi\/kismet/' /usr/local/etc/kismet.conf`

`sed -i 's/writeinterval=300/writeinterval=120/' /usr/local/etc/kismet.conf`

Set the WLAN source to use

`sed -i 's/# ncsource=wlan0/ncsource=wlan1/' /usr/local/etc/kismet.conf`

Create the logging directory

`sudo mkdir /home/pi/kismet`

`sudo chmod 777 /home/pi/kismet`

## Configure GPSD

Identify the USB tty being used

`dmesg | grep ttyUSB0`

This should display something like "usb 1-1.1.1.2: p12303 converter now attached to ttyUSB0", confirming the USB GPS device is detected, use the same ttyUSB# in the command below

Set the appropriate device within the gpsd configuration

`sed -i 's/DEVICES=""/DEVICES="\/dev\/ttyUSB0"/' /etc/default/gpsd`

Reconfigure gpsd (this command must be run anytime there are changes to the gpsd configuration

`sudo dpkg-reconfigure gpsd`

Configure GPS to set time properly upon booting with a script

`sudo vi GPSTimeUpdate`

Use GPSTimeUpdate within Code

Modify the script file to be executable and copy into /usr/bin

`sudo chmod +x GPSTimeUpdate`

`sudo mv GPSTimeUpdate /usr/bin/.`

Add the command to be executed upon startup by adding the following line before "exit 0"

`sudo vi /etc/rc.local`

`/usr/bin/GPSTimeUpdate`

## Final Configurations

Add the following file to configure Kismet to start automatically on boot

`sudo vi /etc/init.d/kismet`

Use Kismet within Code

Make the file executable

`sudo chmod +x /etc/init.d/kismet`

Activate the script to start at the appropriate runlevels

`sudo update-rc.d kismet defaults`

Download XML to KML Python script for converting output in a readable format for Google Earth

`wget https://files.salecker.org/netxml2kml/netxml2kml.py.txt`

`sudo mv netxml2kml.py.txt /home/pi/kismet/netxml2kml.py`

`sudo chmod 755 /home/pi/kismet/netxml2kml.py`

Download the kismet-heatmap Python script for adding heatmap images to data collected

`wget https://github.com/bliksemlabs/kismet-heatmap/blob/master/gpsxml2png.py`

`sudo mv gpsxml2png.py /home/pi/kismet/gpsxml2png.py`

`sudo chmod 755 /home/pi/kismet/gpsxml2png.py`