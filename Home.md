Welcome to the aiypi wiki!

Packages:

   16  apt-get install vlc
   28  apt-get install kodi
   29  apt-get install exfat-fuse exfat-utils
   30  apt-get install hfsporgs
   35  apt-get install openvpn
hostapd
isc-dhcp-server
iptables-persistent
apt-get install mps-youtube youtube-dl

Setup pi as a hotspot

add entry for wlan1 in /etc/network/interfaces

add iptables entries to /etc/iptables/rules.v4

config /etc/hostapd/hostapd.conf
config /etc/dhcp/dhcpd.conf

add entry in /etc/default/hostapd for conf file


systemctl enable hostapd
systemctl enable isc-dhcp-server