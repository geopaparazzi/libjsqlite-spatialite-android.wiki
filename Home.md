Welcome to the libjsqlite-spatialite-android wiki!

Project to create the libjsqlite.so used in geopaparazzi
* `android-ndk-r9c` was used to compile this project properly
   * `LOCAL_LDLIBS is always ignored for static libraries`
* for proper SpatialIndex support, the rtree module must be activated in the sqlite.mk files
   * `-DSQLITE_ENABLE_RTREE=1` in the common_sqlite_flags
* in the `archive` directory there is a 
   * [[`20140105.libjsqlite.4.1.1.tar.bz2` - 7.6 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/20140105.libjsqlite.4.1.1.tar.bz2 ]]
      * with the compiled versions of `libjsqlite.so` for
         * `armeabi`, `armeabi-v7a` and `x86`
            * defined as `APP_ABI:= armeabi  armeabi-v7a x86`in `Application.mk`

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
   * [['Configuration used presently [2014-01-04 - spatialite 4.1.1]'|Configuration-used-presently]]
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

* first test look correct [2014-05-17]:
```c
DaoSpatialite.JavaSqliteDescription[
sqlite[3.8.4.3],spatialite[4.2.0-devel],
proj4[Rel. 4.8.0, 6 March 2012],geos[3.4.2-CAPI-1.8.2 r3921],
spatialite_properties[
HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],
HasLwGeom[0],HasLibXML2[1],HasEpsg[1],HasFreeXL[0]],
rasterlite2_properties[none]]
```
* in the `archive` directory there is a archive with the compile library’s:
   * [[`20140517.libjsqlite.4.2.0.tar.bz2` - 9.5 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/20140517.libjsqlite.4.2.0.tar.bz2 ]]

---
<a name="project_R4.2.0"/>
   * [['Android_R4.2.0.mk - for Spatialite 4.2.0, with Rasterlite2'|Android_R4.2.0.mk]] **(under development)**
      * status **2014-05-18**:
         * `armeabi` compiled and linked (with `-mfpu=neon`)
         * `armeabi-v7a`:  compiled and linked (with `-mfpu=neon`)
         * `X86` compiled and linked (**without** `-mfpu=neon`)
            * `pixman-0.32.4.mk` and `libwebp-0.4.0.mk`
               * `NEON / SIMD`
                  * specfic code must be **excluded**
      * [[`jsqlite-R4.2.0.mk`|jsqlite-R4.2.0.mk]]
         * [[`sqlite-3080403.mk`|sqlite-3080403.mk]]
         * [['spatialite-4.2.0.mk '|spatialite-4.2.0.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
            * [[`libxml2-2.9.1.mk`| libxml2-2.9.1.mk]]
               * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
         * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]
            * ***code changes needed***
            * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
            * [[`libgeotiff-1.4.0.mk`|libgeotiff-1.4.0.mk]]
               * which is depends on
                  * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
                  * [[`libtiff-4.0.3.mk`|libtiff-4.0.3.mk]]
                  * [[`libjpeg-8d.mk`|libjpeg-8d.mk]]
            * [[`giflib-5.0.6.mk`|giflib-5.0.6.mk]]
            * [[`cairo-1.12.14.mk`|cairo-1.12.14.mk]]
               * ***code changes needed***
               * [[`pixman-0.32.4.mk`|pixman-0.32.4.mk]]
               * [[`freetype-2.5.3.mk`|freetype-2.5.3.mk]]
               * [[`fontconfig-2.11.1.mk`|fontconfig-2.11.1.mk]]
                  * [[`expat-2.1.0.mk`|expat-2.1.0.mk]]                  
            * [[`libpng-1.6.10.mk` | libpng-1.6.10.mk]]
            * [[`libwebp-0.4.0.mk`|libwebp-0.4.0.mk]]
               * ***code changes needed***
            * [[`libxml2-2.9.1.mk`| libxml2-2.9.1.mk]]
               * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
            * [[`libcurl-7.36.0.mk`|libcurl-7.36.0.mk]]
            * [[`lzma-xz-5.1.3a.mk`|lzma-xz-5.1.3a.mk]]

* first results:
   * normal spatialite functionality
   * unexpected rasterlite2 version number
   * [`first image retrieved in geopaparazzi`] (RL2_GetMapImage-from-geopaparazzi-01)

```c
GEOPAPARAZZI: DaoSpatialite.JavaSqliteDescription[
sqlite[3.8.4.3],spatialite[4.2.0-devel],proj4[Rel. 4.8.0, 6 March 2012],
geos[3.4.2-CAPI-1.8.2 r3921],
spatialite_properties
[
 HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
 HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],HasLwGeom[0],
 HasLibXML2[1],HasEpsg[1],HasFreeXL[0]],
 rasterlite2_properties[1.6.10;]
]
```
* `rasterlite2_properties`
   * should show `0.8;armeabi-v7a`

---
* any `*.mk` files `not` found above in the project
   * should be considered, for the moment at least, **unusable**

---
2014-05-16: Mark Johnson, Berlin Germany

---