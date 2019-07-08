---
['<-- List of Themes'](Home#themes) 

['<-- List of Projects'](Home#projects) 

['<-- List of Project Android_5.0.0'](Home#project_5.0.0) 

['<-- List of Project Android_R5.0.0'](Home#project_R5.0.0) 

---
**Android_5.0.0.mk - for Spatialite 5.0.0 development with **PROJ.6** support, without Rasterlite2**
* this is based [2019-07-07] on the development spatialite 5.0.0 code extracted from fossil
   * including **VirtualRouting**
      * [`Introduction to VirtualRouting`](https://www.gaia-gis.it/fossil/libspatialite/wiki?name=VirtualRouting)


* in the `archive` directory there is a archive with the compile library’s [**android-21**]:
   * [`20190707.libjsqlite.5.0.0.tar.bz2` - 15.8 MB ](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20190707.libjsqlite.5.0.0.tar.bz2)
      * **armeabi-v7a**  32-bit  
      * **arm64-v8a**    64-bit
      * **x86_64**       64-bit

This archive can be directly downloaded with:

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20190707.libjsqlite.5.0.0.tar.bz2
```

The latest archive for PROJ Grids (from 2018-09-15):

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20180915.proj-datumgrid-1.8.zip
```

PROJ.6 **proj.db** (from 2019-07-01) needed by PROJ Version 6:

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20190701.proj.db.tar.gz
```

---
(2019-07-08: not yet updated)

* [`Android_5.0.0.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/Android_5.0.0.mk)
   * [`jsqlite-20120209.mk`](jsqlite-20120209.mk)
      * [`sqlite-3220000.mk`](sqlite-3220000.mk)
      * [`spatialite-5.0.0.mk`](spatialite-5.0.0.mk)
         * [`proj-4.9.3.mk`](proj4-4.9.3.mk)
         * [`geos-3.6.2.mk`](geos-3.6.2.mk)
         * [`librttopo-1.1.0.mk`](librttopo-1.1.0.mk)
         * [`lzma-xz-5.2.1.mk`](lzma-xz-5.2.1.mk)
         * [`iconv-1.15.mk`](iconv-1.15.mk)
            * For Spatialite with VirtualShapes,VirtualXL support
               * `iconv` is needed

The projects are listed in the order of compilation.

---
* to create this project:
   * replace `Android.mk` with `Android_5.0.0.mk` 
   * run
      * `ndk-build clean`
      * `ndk-build`

---
**Note**:
* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

---
2019-07-08: Mark Johnson, Berlin Germany

---