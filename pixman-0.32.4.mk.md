---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**pixman-0.32.4 - for cairo-1.12.14**

The original source code archive can be found in the `archive` directory
* [[`pixman-0.32.4.tar.gz` - 817.4 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/pixman-0.32.4.tar.gz ]]

---
* [`pixman-0.32.4.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/pixman-0.32.4.mk)
   * **used by**:
      * [['cairo 1.12.14.mk for Rasterlite2 - with Spatialite 4.2.0-dev'|cairo 1.12.14.mk]]

---

***flags settings***
* do **not** use `HAS_CONFIG`
```
pixman_flags := \
 -D_USE_MATH_DEFINES \
 -DPIXMAN_NO_TLS \
 -DUSE_ARM_NEON \
 -DUSE_ARM_SIMD \
 -O2 \
 -std=c99 \
 -Wno-missing-field-initializers \
 -DPACKAGE="android-cairo" \
 -include "limits.h" 
```


---
2014-05-15: Mark Johnson, Berlin Germany

---
