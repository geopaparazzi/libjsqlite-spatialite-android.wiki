---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

[<-- 'List of Project Android_4.2.0'] (Home#project_4.2.0) 

[<-- 'List of Project Android_R4.2.0'] (Home#project_R4.2.0) 

---
**Android_4.2.0.mk - for Spatialite 4.2.0, without Rasterlite2**
* this is based [2014-06-08] on **RC1** code archive

---
* [`Android_4.2.0.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/Android_4.2.0.mk)
   * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
      * [[`sqlite-3080403.mk`|sqlite-3080403.mk]]
      * [['spatialite-4.2.0.mk'|spatialite-4.2.0.mk]]
         * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
            * For Spatialite with VirtualShapes,VirtualXL support
               * `iconv` is needed
         * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
         * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]

---
* to create this project:
   * replace `Android.mk` with `Android_4.2.0.mk` 
   * run
      * `ndk-build clean`
      * `ndk-build`

---
**Note**:
* `TARGET_CPU` 
   * in `config.h`
      * must be commented out
* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

---
2014-06-08: Mark Johnson, Berlin Germany

---