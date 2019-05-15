# Configure

## Install the Aircrack-ng dependencies

If Kismet has already been configured, libnl-dev will already be installed.

`sudo apt-get install libssl-dev`

`sudo apt-get install libnl-dev`

`sudo apt-get install sqlite`

## Install Aircrack-ng

Install via apt package manager

`sudo apt-get install aircrack-ng`

Alternatively, you can use the following to compile the package from source:

`cd ~`

`wget https://download.aircrack-ng.org/aircrack-ng-1.3.tar.gz`

`tar -xvf aircrack-ng-1.3.tar.gz`

`cd aircrack-ng-1.3`

`./configure --with-experimental`

`sudo make`

`sudo make install`

`sudo rm aircrack-ng-1.3.tar.gz`

## Verify and update IEEE OUI

Verify the installation completed successfully

`sudo airmon-ng`

Update the IEEE OUI file for aircrack-ng to correlate detected MACs to manufacturers

`sudo airodump-ng-oui-update`