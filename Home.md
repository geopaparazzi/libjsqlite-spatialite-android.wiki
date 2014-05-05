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
   * [['Android_4.1.1.mk - for Spatialite 4.1.1'|Android_4.1.1.mk]]
      * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
         * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
         * [['spatialite-4.1.1.mk '|spatialite-4.1.1.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
   * [['Android_4.2.0.mk - for Spatialite 4.2.0, without Rasterlite2'|Android_4.2.0.mk]]
      * [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]]
         * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
         * [['spatialite-4.2.0.mk'|spatialite-4.2.0.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
   * [['Android_R4.2.0.mk - for Spatialite 4.2.0, with Rasterlite2'|Android_R4.2.0.mk]]
      * [[`jsqlite-R4.2.0.mk`|jsqlite-R4.2.0.mk]]
         * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
         * [['spatialite-4.2.0.mk '|spatialite-4.2.0.mk]]
            * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
               * For Spatialite with VirtualShapes,VirtualXL support
                  * `iconv` is needed
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`geos-3.4.2.mk`|geos-3.4.2.mk]]
         * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]

---
2014-05-04: Mark Johnson, Berlin Germany

---