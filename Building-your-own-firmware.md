# Requirements

MUST be installed:
 * Python3
 * mksquashfs

# Environment structure

All my scripts and commands are following this structure. 
```
Root
|- Yi_4k_ROOTFS
|- Xiaomi_Yi_4k_Camera
|- firmware_1.10.9.bin (not required after unpacking)
|- firmware_1.10.9
    |- _header.a9h_header.a9h
    |- _part_bld.a9h
    |- _part_bld.a9s
    |- _part_bst.a9h
    |- _part_bst.a9s
    |- _part_dsp.a9h
    |- _part_dsp.a9s
    |- _part_fdt.a9s
    |- _part_fw_up.a9h
    |- _part_fw_up.a9s
    |- _part_lnx.a9h
    |- _part_lnx.a9s
    |- _part_lrtos.a9h
    |- _part_lrtos.a9s
    |- _part_rfs.a9h
    |- _part_rfs.a9s
    |- _part_romfs.a9h
    |- _part_romfs.a9s
```

## Root filesystem and tools
To get `Yi_4k_ROOTFS` and `Xiaomi_Yi_4k_Camera`, in `Root`:
```
# git clone -b 1.10.9 https://github.com/psolyca/Yi_4k_ROOTFS
# git clone -b unpacker https://github.com/psolyca/Xiaomi_Yi_4k_Camera
````

## Original firmware
To get the original firmware, in `Root`:
```
# curl http://beta.psolyca.ovh/_firmware_1.10.9.bin -o firmware_1.10.9.bin
```
To unpack the firmware, in `Root`:
```
# python Xiaomi_Yi_4k_Camera/firmware_unpacker/amba_fwpak_yi.py -f firmware_1.10.9.bin -x -d firmware_1.10.9
```

# Building the firmware

To build the firmware, in `Root`:
```
# cd Yi_4k_ROOTFS
# ./build.sh -r 1.10.9 -s ../firmwares_1.10.9/_part_rfs.a9s -f firmware_name -o 1.10.9 -n firmware_version
```

Or write a script named `build_firmware.sh` in `Root` copy these lines:
```
#!/bin/bash
if [ $1 ]; then
        pushd Yi_4k_ROOTFS
        ./build.sh -r 1.10.9 -s ../firmware_1.10.9/_part_rfs.a9s -f $1 -o 1.10.9 -n $2
        popd
else
        echo $0 firmware_name firmware_version
fi
```
Do not forget to give execution permission.

And use it like this, in `Root`:

`# ./build_firmware.sh firmware_name firmware_version`