---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**cairo-1.12.14.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`cairo-1.12.14.tar.xz` - 898.5 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/cairo-1.12.14.tar.xz ]]

---
* [`cairo 1.12.14.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/cairo 1.12.14.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]

---
***flags settings***

```
cairo_flags := \
 -DCAIRO_NO_MUTEX=1 \
 -DHAVE_STDINT_H \
 -DHAVE_UINT64_T  \
 -DCAIRO_HAS_FC_FONT \
 -O2 \
 -std=c99 \
 -Wno-missing-field-initializers \
 -Wno-attributes \
 -DPACKAGE_VERSION="android-cairo" \
 -fPIC
```

---
***code changes***
* `cairo-output-stream.c:318:32: error: 'struct lconv' has no member named 'decimal_point'`
   * `decimal_point = '.'; // locale_data->decimal_point;`

---
2014-05-05: Mark Johnson, Berlin Germany

---
