# TWRP Device configuration for Motorola Edge 30 Fusion (tundra)

## Device specification

Basic   | Spec Sheet
-------:|:------------------------
CHIPSET | Qualcomm SM8350 (Lahaina) Snapdragon 888+
GPU     | Adreno 660
Memory  | 8GB, 12GB, 16GB
Shipped Android Version | 12 (Android 13/14 supported)
Storage | 256GB / 512GB
Battery | 4400 mAh
Dimensions | 158,5 x 71,8 x 8,3 mm.
Display | P-OLED 6,55", Full HD+, 144 Hz
Rear Camera 1 | 50 MP f/1.8 OIS
Rear Camera 2 | 13 MP f/2.2 UGA
Rear Camera 3 | 2 MP f/2.4 depth
Front Camera | 32 MP f/2.4

### Kernel Source
Prebuilt from stock Android 14 U1SJS34.2-92-10-9 release-keys (5.4-gki based, lahaina)

### What's working!? :D
- Touch (goodix gt9916S on csot and tianma panels)
- Display & Brightness
- Backup && Restore
- Wipe /data
- CPU Temp
- Battery && Time
- MicroSD Card && USB OTG
- Mouse through USB OTG
- Flashing zips
- MTP && USB Mode Storage
- Qualcomm Decryption (FBE metadata)

### What ISN'T working!? D:
- Touch on custom roms (it works fine in stock rom)

### Build Source
From the twrp source tree:
```
source build/envsetup.sh
lunch twrp_tundra-eng
m bootimage
```