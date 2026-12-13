# OrangeFox for the Samsung Galaxy Tab A 10.1 (2016) LTE

OrangeFox device tree for Samsung Galaxy Tab A 10.1 (2016) LTE (`gtaxllte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_gtaxllte-eng
mka recoveryimage
```
The recovery image is `out/target/product/gtaxllte/recovery.img`.
