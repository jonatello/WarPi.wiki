This wiki can be used to build out a WarPi (not a term I came up with), essentially a Raspberry Pi with an additional antennae that can be used for assessing wireless security.

These are some excellent resources:
* https://www.sans.org/reading-room/whitepapers/incident/war-pi-34435
* http://www.teambsf.com/category/warpi2dotoh/
* https://www.thepolyglotdeveloper.com/2018/06/crack-wireless-passwords-raspberry-pi-aircrack/
* https://github.com/mame82/P4wnP1

Recommended Hardware:
* Raspberry Pi 3 B+
* Alfa AWUS036NH or Panda PAU09
* Anker Powercore 10000 (for full mobility)
* GlobalSat BU-353S4 USB GPS Navigation Receiver
* Small device carrying bag

Tools to configure:
* Kismet - https://www.kismetwireless.net/
* Kismet-Heatmap - https://github.com/bliksemlabs/kismet-heatmap
* Aircrack-ng - https://www.aircrack-ng.org/
* aircrack/airodump/airmon
* Chapcrack - https://github.com/moxie0/chapcrack
* Creap
* Eaphammer
* Wifiphisher (or Fluxion) - https://wifiphisher.org/
* Infernal-twin - https://github.com/entropy1337/infernal-twin
* Mdk3-master - https://github.com/wi-fi-analyzer/mdk3-master
* Responder

Features to accomplish:
* Scanning wireless SSID's for regulatory compliance (PCI)
* PCI-DSS 2.0 section 11.1: Test for the presence of wireless access points and detect unauthorized wireless access points on a quarterly basis
* PCI-DSS 2.0 section 11.1b: Verify that the methodology to detect and identify any unauthorized wireless access points, including at least the following: WLAN cards inserted into system components; Portable wireless devices connected to system components; Wireless devices attached to a network port or network device
* Identifying unafilliated APs (Rogue Access Points)
* Identify crowded channels (to aid in configuring AP's to broadcast on non-crowded channels)
* Identify areas of poor wireless coverage (Wireless Heatmap)