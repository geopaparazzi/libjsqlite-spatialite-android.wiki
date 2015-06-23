---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

[<-- 'List of Project Android_4.3.0'] (Home#project_4.3.0) 

[<-- 'List of Project Android_R4.3.0'] (Home#project_R4.3.0) 

---
**Android_4.3.0.mk - for Spatialite 4.3.0, without Rasterlite2**
* this is based [2015-01-16] development code extracted from fossil

* in the `archive` directory there is a archive with the compile library’s:
   * [[`20150121.libjsqlite.4.3.0.tar.bz2` - 10.3 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.4.3.0.tar.bz2 ]]

This archive can be directly downloaded with:

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.4.3.0.tar.bz2
```

---
* [`Android_4.3.0.mk`] (https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/Android_4.3.0.mk)
   * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
      * [[`sqlite-3081002.mk`|sqlite-3081002.mk]]
      * [['spatialite-4.3.0.mk'|spatialite-4.3.0.mk]]
         * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
            * For Spatialite with VirtualShapes,VirtualXL support
               * `iconv` is needed
         * [[`proj4-4.9.1.mk`|proj4-4.9.1.mk]]
         * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]

---
<a name="libspatialite.so"/>
**Android_4.3.0_so.mk - for Spatialite 4.3.0, creating a `libspatialite.so`**
* this is based [2015-01-16] development code extracted from fossil

* in the `archive` directory there is a archive with the compile library’s:
   * [[`20150623.libspatialite_so.V4.3.0.tar.bz2` - 10.4 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150623.libspatialite_so.V4.3.0.tar.bz2 ]]

This archive can be directly downloaded with:

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150623.libspatialite_so.V4.3.0.tar.bz2
```
**Note:**:
* this is a first attempt and has **not** been tested
   * iconv proj geos libxml2 sqlite are included as in the other projects

---
* to create this project:
   * replace `Android.mk` with `Android_4.3.0.mk` 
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
2015-06-23: Mark Johnson, Berlin Germany

---