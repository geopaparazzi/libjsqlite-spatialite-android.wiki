---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**fontconfig-2.11.1 - for cairo-1.12.14**

The original source code archive can be found in the `archive` directory
* [[`fontconfig-2.11.1.tar.gz` - 1.8 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/fontconfig-2.11.1.tar.gz ]]

---
* [`fontconfig-2.11.1.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/fontconfig-2.11.1.mk)
   * **used by**:
      * [['cairo 1.12.14.mk for Rasterlite2 - with Spatialite 4.2.0-dev'|cairo 1.12.14.mk]]

---

***flags settings***
```mk
 fontconfig_flags := \
 -DFONTCONFIG_PATH=\"/sdcard/.fcconfig\" \
 -DFC_CACHEDIR=\"/sdcard/.fccache\" \
 -DFC_DEFAULT_FONTS=\"/system/fonts\" \
 -DHAVE_RANDOM=0 \
 -DSIZEOF_VOID_P=4 \
 -DHAVE_CONFIG_H

ifeq ($(TARGET_ARCH),arm)
 fontconfig_flags += -DALIGNOF_DOUBLE=8
else
 fontconfig_flags += -DALIGNOF_DOUBLE=4
endif

# fontconfig-2.11.1/config.h: comment out
# HAVE_RANDOM_R
# HAVE_SYS_STATVFS_H
```

***code changes***
* `error: 'struct lconv' has no member named 'decimal_point'`
   * fcxml.c - FcStrtod

---
2014-05-17: Mark Johnson, Berlin Germany

---
