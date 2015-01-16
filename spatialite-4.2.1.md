---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**Spatialite 4.2.1**

Based on the development source code from 2015-01-16 

---
* [`spatialite-4.2.1.mk`] (https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/spatialite-4.2.1.mk)
   * **dependent on**:
      * [[`iconv-1.13.1.mk` | iconv-1.13.1.mk]]
      * [['proj4-4.8.0.mk '|proj4-4.8.0.mk]]
      * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]

***flags settings***

```bash
# spatialite flags
# comment out TARGET_CPU in config.h - will be replaced with TARGET_ARCH_ABI
spatialite_flags := \
 -DOMIT_FREEXL \
 -DTARGET_CPU=\"$(TARGET_ARCH_ABI)\" \
 -Dfdatasync=fsync \
 -DSQLITE_ENABLE_RTREE=1 \
 -DSQLITE_OMIT_BUILTIN_TEST=1 
```

---
2015-01-16: Mark Johnson, Berlin Germany

---
