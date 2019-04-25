## Description
This mod allows to change the resolution corresponding to a default livestream resolution (selected in the phone app).  
By default, there is 3 resolutions plus one accessible only by telnet visible in the [live video resolution address table](Live-video-resolution-addresses)

## Instructions
In the [live video resolution address table](Live-video-resolution-addresses) pick a resolution, for example ```1080p``` and get its address ```0xA06E50BC```.  
In the [video bitrates addresses table](Video-bitrates-addresses-per-resolution) pick a resolution which will replace the choosen one, for example ```NTSC 1920x1440 60P 4:3``` and get its Res. num. ```0x10```.   

## Example
```
# Change resolution corresponding to 1080p to 1920x1440 60P 4:3
writeb 0xA06E50BC 0x10
```
Command is **writeb** not writel