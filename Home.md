Welcome to the libjsqlite-spatialite-android wiki!

Project to create the libjsqlite.so used in geopaparazzi
* [['Configuration used presently '|Configuration-used-presently]]
   * [['Spatialite only'|Configuration-used-presently#project_4.3.0]] 
   * [['Spatialite with Rasterlite2'| Configuration-used-presently#project_R4.3.0]] 
* `android-ndk-r9c` was used to compile this project properly
   * `LOCAL_LDLIBS is always ignored for static libraries`
* for proper SpatialIndex support, the rtree module must be activated in the sqlite.mk files
   * `-DSQLITE_ENABLE_RTREE=1` in the common_sqlite_flags
* in the `archive` directory there is a archive with the compiled library’s of the latest version:
   * [[`20150607.libjsqlite.4.3.0.tar.bz2` - 10.4 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.4.3.0.tar.bz2 ]]
   * [[`20150607.libjsqlite.R4.3.0.tar.bz2` - 16.1 MB with RasterLite2 support|https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.R4.3.0.tar.bz2 ]]

```system
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.4.3.0.tar.bz2

wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150607.libjsqlite.R4.3.0.tar.bz2
```

* this version will be used in the next release of `geopaparazzi` [2015-06-07]:
```c
DaoSpatialite.JavaSqliteDescription
[
 sqlite[3.8.10.2],
 spatialite[4.3.0],
 proj4[Rel. 4.9.1],
 geos[3.4.2-CAPI-1.8.2 r3921],
 spatialite_properties
 [
  HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
  HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],HasLwGeom[0],HasLibXML2[1],
  HasEpsg[1],HasFreeXL[0],HasGeoPackage[1],
  target_cpu[armeabi-v7a]
 ],
 rasterlite2_properties[none]
]
recovery_mode[STRICT]
```

--
* setting compiler **specific** flags
   * `TARGET_ARCH` will have the **present** compiler that is running
      * `-mfpu=neon` for ``libwebp-0.4.0.mk``
         * must be used for `armeabi  armeabi-v7a`
         * but **not** used for `x86`

```bash
webp_flags := \
 -DHAVE_CONFIG_H=1 

ifeq ($(TARGET_ARCH),x86)
 LOCAL_CFLAGS   := $(webp_flags)
else 
 ifeq ($(TARGET_ARCH),mips)
  LOCAL_CFLAGS   := $(webp_flags)
 else
  LOCAL_CFLAGS   := -mfpu=neon $(webp_flags)
 endif
endif
```


---
<a name="themes"/>
* `Themes`:
   * [['Directory structure'|Directory-structure]]
   * [['Configuration used presently [2015-06-07 - spatialite 4.3.0]'|Configuration-used-presently]]
   * [['./configure` commands'|configure--commands]]
   * [['Compiling and expected results'|Compiling-and-expected-results]]
   * [['Adding new project sources'|Adding-new-project-sources]]
   * [['Known portions of the project that do not work'|Known-portions-of-the-project-that-do-not-work]]
   * [['when the use of `ndk-build clean` fails'|when-the-use-of-ndk-build-clean-fails]]

---
<a name="projects"/>
* `Projects`:

<a name="project_4.1.1"/>
   * [['Android_4.1.1.mk - for Spatialite 4.1.1'|Android_4.1.1.mk]]
      * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
         * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
         * [['spatialite-4.1.1.mk '|spatialite-4.1.1.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]

---
<a name="project_4.2.1"/>
   * [['Android_4.2.1.mk - for Spatialite 4.2.1, without Rasterlite2'|Android_4.2.1.mk]] 
      * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
         * [[`sqlite-3080801.mk`|sqlite-3080801.mk]]
         * [['spatialite-4.2.1.mk'|spatialite-4.2.1.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
            * [[`libxml2-2.9.1.mk`| libxml2-2.9.1.mk]]
               * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]

* in the `archive` directory there is a archive with the compile library’s:
   * [[`20150121.libjsqlite.4.2.1.tar.bz2` - 10.3 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.4.2.1.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.4.2.1.tar.bz2
```


---
<a name="project_4.2.0"/>
   * [['Android_4.2.0.mk - for Spatialite 4.2.0, without Rasterlite2'|Android_4.2.0.mk]] 
      * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
         * [[`sqlite-3080403.mk`|sqlite-3080403.mk]]
         * [['spatialite-4.2.0.mk'|spatialite-4.2.0.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
            * [[`libxml2-2.9.1.mk`| libxml2-2.9.1.mk]]
               * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]

* this version will be used in the next release of `geopaparazzi` [2014-07-26]:
```c
DaoSpatialite.JavaSqliteDescription
[
 sqlite[3.8.5],
 spatialite[4.2.0],
 proj4[Rel. 4.8.0, 6 March 2012],
 geos[3.4.2-CAPI-1.8.2 r3921],
 spatialite_properties
 [
  HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
  HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],HasLwGeom[0],HasLibXML2[1],
  HasEpsg[1],HasFreeXL[0],HasGeoPackage[1],
  target_cpu[armeabi-v7a]
 ],
 rasterlite2_properties[none]
]
recovery_mode[STRICT]
```
* in the `archive` directory there is a archive with the compile library’s:
   * [[`201400726.libjsqlite.4.2.0.tar.bz2` - 9.6 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20140726.libjsqlite.4.2.0.tar.bz2 ]]

This archive can be directly downloaded with:

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20140726.libjsqlite.4.2.0.tar.bz2
```
---
<a name="project_R4.2.1"/>
   * [['Android_R4.2.1.mk - for Spatialite 4.2.1, with Rasterlite2'|Android_R4.2.1.mk]] 
      * status **2015-01-21**:
         * `sqlite` compiled version 3.8.8.1
         * `armeabi` compiled and linked (with `-mfpu=neon`)
         * `armeabi-v7a`:  compiled and linked (with `-mfpu=neon`)
         * `X86` compiled and linked (**without** `-mfpu=neon`)
            * `pixman-0.32.4.mk` and `libwebp-0.4.0.mk`
               * `NEON / SIMD`
                  * specific code must be **excluded**

* in the `archive` directory there is a archive with the compile library’s:
   * [[`20150121.libjsqlite.R4.2.1.tar.bz2` - 15.8 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.R4.2.1.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20150121.libjsqlite.R4.2.1.tar.bz2
```

---
<a name="project_R4.2.0"/>
   * [['Android_R4.2.0.mk - for Spatialite 4.2.0, with Rasterlite2'|Android_R4.2.0.mk]] 
      * status **2014-07-26**:
         * `armeabi` compiled and linked (with `-mfpu=neon`)
         * `armeabi-v7a`:  compiled and linked (with `-mfpu=neon`)
         * `X86` compiled and linked (**without** `-mfpu=neon`)
            * `pixman-0.32.4.mk` and `libwebp-0.4.0.mk`
               * `NEON / SIMD`
                  * specific code must be **excluded**

* in the `archive` directory there is a archive with the compile library’s:
   * [[`201400726.libjsqlite.R4.2.0.tar.bz2` - 14.5 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20140726.libjsqlite.R4.2.0.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20140726.libjsqlite.R4.2.0.tar.bz2
```

---
* any `*.mk` files `not` found above in the project
   * should be considered, for the moment at least, **unusable**

---
2014-07-26: Mark Johnson, Berlin Germany

---