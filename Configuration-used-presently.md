[<-- 'List of Themes'] (Home#themes) 


---

Project to create the libjsqlite.so, for Spatialite 4.1.1 
* `android-ndk-r9c` was used to compile this project properly

* in the `archive` directory there is a 
   * [[`20140105.libjsqlite.4.1.1.tar.bz2` - 7.6 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/20140105.libjsqlite.4.1.1.tar.bz2 ]]
      * with the compiled versions of `libjsqlite.so` for
         * `armeabi`, `armeabi-v7a` and `x86`

Configuration used presently [**2014-01-04**]:
* Android_4.1.1.mk  (Spatialite 4.1.1) [of which `Android.mk` is a copy]
   * iconv-1.13.1.mk
      * using directory `libiconv-1.13.1`
         * For Spatialite with VirtualShapes,VirtualXL support: iconv is needed
   * sqlite-3071700.mk [with support for 'PRAGMA application_id']
      * using directory `sqlite-amalgamation-3071700`
      * for propers SpatialIndex support, the `rtree` module must be activated
         * `-DSQLITE_ENABLE_RTREE=1` in the common_sqlite_flags
   * proj4-4.8.0.mk
      * using directory `proj-4.8.0`
         * `pj_init.c`has been adapted to address a known problem in android:
            * 20121217: Recover gracefully if setlocale() returns NULL like on Android (#204).
               * http://trac.osgeo.org/proj/changeset/2305
   * geos-3.4.2.mk
      * using directory `geos-3.4.2`
   * spatialite-4.1.1.mk
      * using directory `libspatialite-4.1.1`
         * with VirtualShapes,VirtualXL support: iconv is needed
         * with GeosAdvanced: zlib is needed (LOCAL_LDLIBS parameter)
            * with `android-ndk-r9c` this is no longer possible
               * everything compiled with out error, without adding `zlib`
                  * spatialite shows `HasGeosAdvanced[1]`
                  * if problems arise, this will be the cause
   * jsqlite-20120209.mk
      * using directory `javasqlite-20120209`
* Application.mk
   * `armeabi  armeabi-v7a x86`
* version shown in geopaparazzi [`2014-01-05`]:
   * <pre>[javasqlite[20120209],spatialite[4.1.1],proj4[Rel. 4.8.0, 6 March 2012],
   geos[3.4.2-CAPI-1.8.2 r3921],
   spatialite_properties[HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
   HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],HasLwGeom[0],
   HasLibXML2[0],HasEpsg[1],HasFreeXL[0]]]
   </pre>


---
2014-05-04: Mark Johnson, Berlin Germany

---