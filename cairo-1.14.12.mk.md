---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**cairo-1.14.12.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [`cairo-1.14.12.tar.xz` - 36.3 MB](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/cairo-1.14.12.tar.xz)

---
* [`cairo-1.14.12.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/cairo-1.14.12.mk)
   * **used by**:
      * [`rasterlite2-4.5.0.mk - Rasterlite2 - with Spatialite 4.5.0-dev`](Rasterlite2---rasterlite2-4.5.0.mk)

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
2018-03-10: Mark Johnson, Berlin Germany

---
