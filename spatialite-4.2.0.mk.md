---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**Spatialite 4.2.0**

Based on the development source code from 2014-07-09 

---
* [`spatialite-4.2.0.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/spatialite-4.2.0.mk)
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
2014-05-22: Mark Johnson, Berlin Germany

---
