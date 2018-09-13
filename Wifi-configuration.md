To configure properly the wifi :

* Create a file called wifi.conf at the root of your SDCard (case sensitive so wifi.conf not Wifi.conf)
* To connect to an AP (station mode), add these parameters (minimal) :

```
##### STA mode configuration ##########################################
# ESSID
ESSID=your_AP_SSID
# Passphrase. Leave empty at no security mode
PASSWORD=your_AP_password
# Device Name for AMBA Discovery Protocol (optional)
STA_DEVICE_NAME=the_name_you_want_to_use_for_your_cam (different for each cam)
```

* To create an AP (AP mode), add these parameters :

```
##### SoftAP configuration ##########################################
# SSID (1 ~ 32 characters) default name is YDXJ_AP which is followed by random number, different each time,
# so change it to the name you want AP_SSID=the_name_you_want IP address (default one)
LOCAL_IP=192.168.42.1
# IP subnet mask
LOCAL_NETMASK=255.255.255.0
# IP pool starting address of DHCP server
DHCP_IP_START=192.168.42.2
# IP pool end address of DHCP server (should be DHCP_IP_START + AP_MAXSTA - 1)
DHCP_IP_END=192.168.42.6
# Wifi channel number, set 0 to use Auto Channel Selection
AP_CHANNEL=0
# Wifi channel 5G/2.4G, set 0 to use 2.4G Channel/set 1 to use 5G
AP_CHANNEL_5G=0
# Maximum number of stations allowed in station table
AP_MAXSTA=5
# If you say yes here, all WPA/WEP settings will be ignored
AP_PUBLIC=no
# WPA Passphrase (8 ~ 63 characters)
AP_PASSWD=the_password_you_want
```

Both parameters could be used in the same wifi.conf file.

The choice is done in the wifi menu, station mode (to connect to an AP) or AP mode (to create an AP).