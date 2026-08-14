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

### Data decryption & the vold Keymaster backport (IMPORTANT)

`/data` on this device is FBE with metadata encryption using a hardware
wrapped key (`wrappedkey_v0`). Decrypting it in recovery requires vold's
`fscrypt_mount_metadata_encrypted()` -> `retrieveOrGenerateKey()` -> Keymaster
path, but the stock Android 14 vold in this tree only talks to **Keystore2**
(AIDL), which does not exist in recovery. Its constructor blocks forever in
`AServiceManager_waitForService("android.system.keystore2.IKeystoreService/default")`,
which made `Decrypt_Data()` hang.

The fix is a backport of `system/vold` Keymaster to the **legacy Keymaster
HIDL 4.1 HAL**, which is what the Qualcomm recovery decryption chain
(`BOARD_USES_QCOM_FBE_DECRYPTION`) starts in the recovery ramdisk
(qseecomd + gatekeeper-1-0-qti + keymaster-4-1-qti, both services register
against the TEE keymaster 4.1/4.558). Changes:

- `system/vold/Keymaster.{h,cpp}`: rewritten from Keystore2 AIDL to
  `android.hardware.keymaster@4.1::IKeymasterDevice` (generateKey / begin /
  update / finish / exportKey / deleteKey), with an AIDL keymint <-> HIDL
  keymaster parameter converter (tag/enum numbers match between the specs).
  `earlyBootEnded()`/`deleteAllKeys()` are no-ops. This lives in the
  TeamWin `android_system_vold` source tree.
- `system/vold/KeyStorage.cpp`: guarded the unconditional
  `getUpgradedBlob()` dereference in `BeginKeymasterOp` (the HIDL HAL never
  returns an upgraded blob and the upgrade flow is disabled).
- `system/vold/Android.bp`: `wait_for_keymaster` now links
  `android.hardware.keymaster@4.1`.
- `bootable/recovery/Android.mk`: the `TW_INCLUDE_CRYPTO` block additionally
  links the vold shared libs (incl. `android.hardware.keymaster@4.1` and
  `libkeymaster4_1support`), which are installed in the recovery ramdisk.
- `BoardConfig.mk`: `TW_INCLUDE_CRYPTO := true` (enables `Decrypt_Data()`).
  The HIDL stub libs and `libspcom.so` needed by the decrypt chain are copied
  into `recovery/root/vendor/lib64/`.

See the vold commit history in `system/vold` (branch `android-12.1`, commit
"vold: Backport Keymaster from Keystore2 AIDL to Keymaster HIDL 4.1") for
details.

### Build Source
From the twrp source tree:
```
source build/envsetup.sh
lunch twrp_tundra-eng
m bootimage
```