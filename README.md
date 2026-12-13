# TWRP for the Samsung Galaxy J7 2016

TWRP device tree for Samsung Galaxy J7 2016 (`gtaxllte`), based on the TWRP AOSP 12.1 manifest.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtaxllte-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtaxllte/recovery.img`.
