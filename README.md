# PitchBlack Recovery Project (PBRP) for the Samsung Galaxy Tab A 10.1 (2016) LTE

PitchBlack Recovery Project (PBRP) device tree for Samsung Galaxy Tab A 10.1 (2016) LTE (`gtaxllte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch pb_gtaxllte-eng
mka pbrp
```
The recovery image is `out/target/product/gtaxllte/recovery.img`.
