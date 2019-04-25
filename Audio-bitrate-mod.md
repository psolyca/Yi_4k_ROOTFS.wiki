## Description
This mod allows to change the bitrate value of audio.

## Instructions
Get the audio address in the [audio bitrate address](Audio-bitrate-address)  (I know, one page for one value !!)  
Get the new bitrate value in the [audio bitrates conversion](Audio-bitrates-conversion) table.  

## Example
```
# To set audio bitrate to 320kbs
writel 0xA06D4538 0x0004E200
```