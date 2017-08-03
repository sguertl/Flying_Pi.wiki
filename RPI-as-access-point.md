### RPI as access point
A Raspberry Pi Zero W can be configured as an access point providing a wireless LAN with the following steps. If you are not root, you have to give your user rights with this command:
```
sudo chmod 777 <dir_or_file>
```
##### Step 1: Download packages
Download hostapd and dnsmasq:
```
sudo apt-get update
sudo apt-get install dnsmasq hostapd
```
##### Step 2: Configure static IP
Next you have to tell the Raspberry to ignore wlan0 as it will be configured with a static IP address. So add the followin to the bottom of the file `/etc/dhcpcd.conf`:
``` 
denyinterfaces wlan0
```
Replace the `wlan0` section in `/etc/network/interfaces` with the following text:
```
allow-hotplug wlan0  
iface wlan0 inet static  
    address 172.24.1.1
    netmask 255.255.255.0
    network 172.24.1.0
    broadcast 172.24.1.255
```
Restart `dhcpcd` with `sudo service dhcpcd restart` and reload the configuration for `wlan0` with 
```
sudo ifdown wlan0
sudo ifup wlan0
```
##### Step 3: Configure hostapd
Create a new file with `sudo nano /etc/hostapd/hostapd.conf` with the following content:
```
# Set the name of the configured wifi interface
interface=wlan0

# Use the nl80211 driver with the brcmfmac driver
driver=nl80211

# Set the SSID of the network
ssid=RaspberryWiFi

# Use the 2.4GHz band
hw_mode=g

# Use channel 6
channel=6

# Enable 802.11n
ieee80211n=1

# Enable WMM
wmm_enabled=1

# Enable 40MHz channels with 20ns guard interval
ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]

# Accept all MAC addresses
macaddr_acl=0

# Use WPA authentication
auth_algs=1

# Require clients to know the network name
ignore_broadcast_ssid=0

# Use WPA2
wpa=2

# Use a pre-shared key
wpa_key_mgmt=WPA-PSK

# Set network passphrase
wpa_passphrase=raspberry

# Use AES instead of TKIP
rsn_pairwise=CCMP
```
Edit the file `/etc/default/hostapd` and change the line `#DAEMON_CONF=""` to
```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```
##### Step 4: Configure dnsmasq
Open the file `/etc/dnsmasq.conf` and add the following content:
```
# Use interface wlan0
interface=wlan0

# Explicitly specify the address to listen on
listen-address=172.24.1.1

# Bind to the interface to make sure we aren't sending things elsewhere
bind-interfaces

# Forward DNS requests to Google DNS
server=8.8.8.8

# Don't forward short names
domain-needed

# Never forward addresses in the non-routed address spaces
bogus-priv

# Assign IP addresses between 172.24.1.50 and 172.24.1.150 with a 12 hour lease time
dhcp-range=172.24.1.50,172.24.1.150,12h
```
##### Step 5: Restart services
The last step is to restart the services:
```
sudo service hostapd start
sudo service dnsmasq start
```
Thanks to [Phil Martin](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/) for this tutorial!
