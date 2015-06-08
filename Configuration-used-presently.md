[<-- 'List of Themes'] (Home#themes) 

[--> 'Spatialite only'] (#project_4.3.0) 

[--> 'Spatialite with Rasterlite2'] (#project_R4.3.0) 

---
<a name="project_4.3.0"/>

Project to create the libjsqlite.so, for Spatialite 4.3.0-dev 
* `android-ndk-r9c` was used to compile this project properly

* in the `archive` directory there is a 
   * [[`20150607.libjsqlite.4.3.0.tar.bz2` - 10.4 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.4.3.0.tar.bz2 ]]
      * with the compiled versions of `libjsqlite.so` for
         * `armeabi`, `armeabi-v7a` and `x86`

Configuration used presently [**2015-06-07**]:
* Android_4.3.0.mk  (Spatialite 4.3.0-dev) [of which `Android.mk` is a copy]
   * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
      * using directory `libiconv-1.13.1`
         * For Spatialite with VirtualShapes,VirtualXL support: iconv is needed
   * [[`sqlite-3081002.mk`|sqlite-3081002.mk]] [with support for 'PRAGMA application_id']
      * using directory `sqlite-amalgamation-3081002`
      * for propers SpatialIndex support, the `rtree` module must be activated
         * `-DSQLITE_ENABLE_RTREE=1` in the common_sqlite_flags
   * [[`proj4-4.9.1.mk`|proj4-4.9.1.mk]]
      * using directory `proj-4.9.1`
   * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
      * using directory `geos-3.4.2`
   * [['spatialite-4.3.0.mk '|spatialite-4.3.0.mk]]
      * using directory `libspatialite-4.3.0`
         * with VirtualShapes,VirtualXL support: iconv is needed
         * with GeosAdvanced: zlib is needed (LOCAL_LDLIBS parameter)
   * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
      * using directory `javasqlite-20120209`
* Application.mk
   * `armeabi  armeabi-v7a x86`
   </pre>

* in the `archive` directory there is a archive with the compile library’s:
   *   [[`20150607.libjsqlite.4.3.0.tar.bz2` - 10.4 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.4.3.0.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.4.3.0.tar.bz2
```

---
<a name="project_R4.3.0"/>

   * [['Android_R4.3.0.mk - for Spatialite 4.3.0-dev, with Rasterlite2'|Android_R4.2.1.mk]] 
      * status **2015-06-07**:
         * `sqlite` compiled version 3.8.10.2
         * `armeabi` compiled and linked (with `-mfpu=neon`)
         * `armeabi-v7a`:  compiled and linked (with `-mfpu=neon`)
         * `X86` compiled and linked (**without** `-mfpu=neon`)
            * `pixman-0.32.4.mk` and `libwebp-0.4.0.mk`
               * `NEON / SIMD`
                  * specific code must be **excluded**

* in the `archive` directory there is a archive with the compile library’s:
   *    * [[`20150607.libjsqlite.R4.3.0.tar.bz2` - 16.1 MB with RasterLite2 support|https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.R4.3.0.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.R4.3.0.tar.bz2
```
---
2015-06-08: Mark Johnson, Berlin Germany

---