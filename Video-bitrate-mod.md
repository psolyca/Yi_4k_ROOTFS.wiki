## Description
This mod allows to change the bitrate value of one to all resolutions and each level of quality per resolution.  
For each resolution, 3 values could be changed, the base bitrate, the lower multiplicator and the upper multiplicator.  
Multiplicators are used to bound bitrate and stabilize encoding. The calculation is the following for each quality of each resolution :  
* lower bound = bitrate of qualityX * qualityX lower multiplicator
* upper bound = bitrate of qualityX * qualityX upper multiplicator

where qualityX is one of high, medium and lower.

## <a id="vbr_instruc"></a>Instructions
In the [video bitrates addresses table](Video-bitrates-addresses-per-resolution) search for the resolution you want to alter, for example ```3840x2160 30P 16:9``` which corresponds to ```0xA06D48BC``` which is the address of the high quality setting of that resolution.  
To get the address for the medium quality setting bitrate, add: 0x10 i.e.  0xA06D48CC.  
To get the address for the low quality setting bitrate, add: 0x20 i.e.  0xA06D48DC.  

Other values that can be set other than bitrates are the lower and upper bound values.  
These values correspond to how closely the encoder should try to follow the set bitrate of each quality.  
A lower bound of 0.75 will make the encoder not go below a bitrate of 0.75 multiplied by the set bitrate.  
A higher bound of 1.25 will make the encoder not go above a bitrate of 1.25 multiplied by the set bitrate.  
To get the address of the lower bound for the high quality, add 0x04 to the high quality bitrate address,  i.e.  0xA06D48C0.  
To get the address for the upper bound for the high quality, add 0x08 to the high quality bitrate address, i.e.  0xA06D48C4.  

To get bitrates values, the conversion table is in the [video bitrates conversion](Video-bitrates-conversion) table.  

## Example
Here is an example of autoexec.ash file for the ```3840x2160 30P 16:9``` resolution
```
# For resolution NTSC 3840x2160 30P 16:9
writel 0xA06D48BC 0x42C80000 # High quality @100M bps
writel 0xA06D48C0 0x3F400000 # Lower bound of 0.75 for high quality
writel 0xA06D48C4 0x3FA00000 # Upper bound of 1.25 for high quality
writel 0xA06D48CC 0x42A00000 # Medium quality @80 Mbps
writel 0xA06D48D0 0x3F400000 # Lower bound of 0.75 for medium quality
writel 0xA06D48D0 0x3FA00000 # Upper bound of 1.25 for medium quality
writel 0xA06D48DC 0x42700000 # Low quality @60 Mbps
writel 0xA06D48E0 0x3F400000 # Lower bound of 0.75 for low quality
writel 0xA06D48E4 0x3FA00000 # Upper bound of 1.25 for low quality
```