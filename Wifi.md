# Cam launch
_Launch only `/usr/local/share/script/wifi_xy_start.sh` which ever is `WIFI_MODE` value_ (not sure, investigation needed)

# Menu launch
When Wifi is started from menu, it is first configure :

`/usr/local/share/script/save_wifi_log.sh /usr/local/share/script/wifi_configure.sh  AP_CHANNEL_5G=0  AP_SSID=YDXJ_XXXXXXX  AP_PASSWD=1234567890  AP_COUNTRY=FR  WIFI_MAC=XX:XX:XX:XX:XX:XX WIFI_MODE=ap  CHIP_TYPE=43340`

But only 3 parameters are editable :
* `AP_CHANNEL_5G=0|1`
* `AP_COUNTRY=<country code choose in the main config menu>`
* `WIFI_MODE=ap|sta`

The configuration script change parameters from default `/usr/local/share/script/wifi.conf` and create `/tmp/wifi.conf`.

Then, depending of `WIFI_MODE` :
* ap => `/usr/local/share/script/wifi_xy_restart.sh`
* sta => `/usr/local/share/script/wifi_xc_restart.sh`

`wifi_xy_restart.sh` handle also station mode if a `sta.conf` file exist on the SDCard and AP mode can be change with a `wifi.conf` file on the SD Card.
`wifi_xc_restart.sh` handle only station mode but with no editable parameters (i.e `AP_COUNTRY` is always `CN`) and faile every time.

By the way, wifi.conf as both station mode and AP mode settings.

An optimisation could be to only have two links (wifi_xy_restart.sh and wifi_xc_restart.sh) to one wifi_restart.sh file which handle everything with either default wifi.conf or a provided wifi.conf.

# Reference to wifi in firmware (1.10.7)
* save_wifi_log.sh > RTOS x3
* wifi_configure.sh > RTOS x2
* wifi_sta_list.conf > RTOS x1
* wifi_stop.sh > RTOS x3
* wifi_test_station_restart.sh > RTOS x1
* wifi_xc_restart.sh > RTOS x1
* wifi_xy_restart.sh > RTOS x1
* wifi_xy_start.sh > RTOS x1