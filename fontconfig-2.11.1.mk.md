---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**fontconfig-2.11.1 - for cairo-1.14.12**
   * version fontconfig-2.12.93 : receives fatal errors

The original source code archive can be found in the `archive` directory
* [`fontconfig-2.11.1.tar.gz` - 1.8 MB](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/fontconfig-2.11.1.tar.gz)

---
* [`fontconfig-2.11.1.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/fontconfig-2.11.1.mk)
   * **used by**:
      * [`cairo-1.14.12.mk for Rasterlite2 - with Spatialite 4.5.0-dev`](cairo-1.14.12.mk)

---
`fontconfig-2.12.93`
* cannot be used due to the usage of ** <uuid/uuid.h>**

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
2018-03-10: Mark Johnson, Berlin Germany

---
