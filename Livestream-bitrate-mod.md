## Description
This mod allows to change the bitrate value of one to all resolutions of livestream and each level of quality per resolution.  
A base bitrate of 1 Mbps is used for the calculation of each resolution and can not be changed.  
For each resolution, 3 multiplicators could be changed, the base, the lower and the upper.  
The calculation for the bitrate is, for each quality of each resolution :
* qualityX = base * qualityX multiplicator
* qualityX lower bound = qualityX * qualityX lower multiplicator
* qualityX upper bound = qualityX * qualityX upper multiplicator

where qualityX is one of high, medium and lower.  
Values of lower and upper multiplicators are always egal to 1.0 so no need to change them.  

## Instructions
In the [live video bitrates addresses tablen](Live-video-bitrates-addresses-per-resolution) search for the resolution you want to tweak, for example ```1920x1080p``` which corresponds to ```0xA06E50BC``` which is the address of the multiplicator of the high quality setting of that resolution.  
To get the address of the multiplicator of the medium quality setting of that resolution, add: 0x10 i.e.  0xA06E50CC.  
To get the address of the multiplicator of the low quality setting of that resolution, add: 0x20 i.e. 0xA06E50DC.  
To get the address of the lower bound of each quality setting, add 0x04 to the multiplicator address of that quality of that resolution,  i.e.  0xA06E50C0.  
To get the address for the upper bound of each quality setting, add 0x08 to the multiplicator address of that quality of that resolution, i.e.   0xA06E50C4.  

To get multiplicators values, the conversion table is in the [video bitrates conversion](Video-bitrates-conversion) table. **Do not get values larger than 95**  

## Example
```
# For 1920x1080p resolution
writel 0xA06E50BC 0x4029999A # 2.65 - multiplicator high quality setting @2.65Mbps
writel 0xA06E50CC 0x3FF33333 # 1.90 - multiplicator medium quality setting @1.90Mbps
writel 0xA06E50DC 0x3FA66666 # 1.30 - multiplicator low quality setting @1.30Mbps
```