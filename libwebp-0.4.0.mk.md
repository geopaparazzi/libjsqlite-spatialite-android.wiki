---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**libwebp-0.4.0.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`libwebp-0.4.0.tar.gz` - 887.9 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/libwebp-0.4.0.tar.gz ]]

---
* [`libwebp-0.4.0.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/libwebp-0.4.0.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---

***flags settings***

```
webp_flags := \
 -DHAVE_CONFIG_H=1 
```

---
***code changes***
* `cpu.c`
   * added `machine/`
      * `#include <machine/cpu-features.h>`

---
2014-05-13: Mark Johnson, Berlin Germany

---
