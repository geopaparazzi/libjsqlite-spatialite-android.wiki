---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**Spatialite 4.4.0**

Based on the development source code from 2016-12-10 

```bash
./configure  --enable-rttopo --enable-gcp  --enable-examples=no --build=x86_64-pc-linux-gnu --host=arm-linux-eabi
```

```bash
==============================================================
                        IMPORTANT NOTICE
==============================================================
You have selected --enable-rttopo and/or --enable-gcp

Both modules strictly depend on code released under the GPLv2+
license, wich takes precedence over any other license.
Consequently the copy of libspatialite you are going to build
if configured this way *must* be released under the GPLv2+ license.

If you wish better preserving the initial MPL tri-license you
simply have to reconfigure by specifying the following options:
        --disable-rttopo --disable-gcp
==============================================================

```

---
* [`spatialite-4.4.0.mk`] (https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/spatialite-4.4.0.mk)
   * **dependent on**:
      * [[`sqlite-3081002.mk`|sqlite-3081002.mk]]
      * [[`iconv-1.13.1.mk` | iconv-1.13.1.mk]]
      * [['proj4-4.9.3.mk '|proj4-4.9.3.mk]]
      * [[`geos-3.6.1.mk`|geos-3.6.1.mk]]
      * [[`librttopo-1.1.0.mk`|librttopo-1.1.0.mk]]

***flags settings***

```bash
# spatialite flags
# comment out TARGET_CPU in config.h - will be replaced with TARGET_ARCH_ABI
spatialite_flags := \
 -DOMIT_FREEXL \
 -DTARGET_CPU=\"$(TARGET_ARCH_ABI)\" \
 -Dfdatasync=fsync \
 -DSQLITE_ENABLE_RTREE=1 \
 -DENABLE_GCP=1 \
 -DENABLE_GEOPACKAGE=1 \
 -DENABLE_LIBXML2=1 \
 -DENABLE_RTTOPO=1 \
 -DSQLITE_OMIT_BUILTIN_TEST=1  
```

---
2017-01-20: Mark Johnson, Berlin Germany

---