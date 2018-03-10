---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

[<-- 'List of Project Android_4.5.0'](Home#project_4.5.0) 

[<-- 'List of Project Android_R4.5.0'](Home#project_R4.5.0) 

---
**Android_R4.4.0.mk - for Spatialite 4.5.0, with Rasterlite2**
* this is based [2018-03-09] on the development spatialite 5.0.0 code and
   * the rasterlite2 development code as of `2018-03-09`

* in the `archive` directory there is a archive with the compile library’s:
   * [`20170118.libjsqlite.R4.4.0.tar.bz2 - 17.1 MB with RasterLite2 support`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.R4.4.0.tar.bz2 )

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.R4.4.0.tar.bz2
```

---
* to create this project:
   * replace `Android.mk` with `Android_R4.4.0.mk` 
   * run
      * `ndk-build clean`
      * `ndk-build`

---
* [`Android_R4.4.0.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/Android_R4.4.0.mk)
   * [`jsqlite-R20120209.mk`](jsqlite-R20120209.mk)
      * [`sqlite-3220000.mk`](sqlite-3220000.mk)
      * [`rasterlite2-4.4.0.cutline.mk - Rasterlite2 - with Spatialite 4.4.0-dev`](Rasterlite2-rasterlite2-4.4.0.cutline.mk)
         * [`charls-1.0.mk`](charls-1.0.mk)
         * [`openjpeg-2.3.0.mk`](openjpeg-2.3.0.mk)
         * [`libwebp-0.4.0.mk`](libwebp-0.4.0.mk)
         * [`spatialite-4.5.0.mk`](spatialite-4.5.0.mk)
         * [`cairo-1.14.2.mk`](cairo-1.14.2.mk)
            * ***code changes needed***
         * [`libcurl-7.43.0.mk`](libcurl-7.43.0.mk)
         * [`libgeotiff-1.4.0.mk`](libgeotiff-1.4.0.mk)
            * which is depends on
               * [`proj4-4.9.3.mk`](proj4-4.9.3.mk)
               * [`libtiff-4.0.4.mk`](libtiff-4.0.4.mk)
               * [`libjpeg-6b.mk`](libjpeg-6b.mk)
         * [`giflib-5.1.1.mk`](giflib-5.1.1.mk)
         * [`geos-3.6.2.mk`](geos-3.6.2.mk)
         * [`json-c-0.13.1.mk`](json-c-0.13.1.mk)
         * [`librttopo-1.1.0.mk`](librttopo-1.1.0.mk)
         * [`libxml2-2.9.8.mk`]( libxml2-2.9.8.mk)
            * [`iconv-1.15.mk`](iconv-1.15.mk)
         * [`pixman-0.32.4.mk`](pixman-0.32.4.mk)
         * [`fontconfig-2.11.1.mk`](fontconfig-2.11.1.mk)
            * [`expat-2.1.0.mk`](expat-2.1.0.mk)
         * [`libtiff-4.0.4.mk`](libtiff-4.0.4.mk)
         * [`proj4-4.9.3.mk`](proj4-4.9.3.mk)
         * [`iconv-1.15.mk`](iconv-1.15.mk)
            * For Spatialite with VirtualShapes,VirtualXL support
               * `iconv` is needed
         * [`freetype-2.6.mk`](freetype-2.6.mk) 
         * [`expat-2.1.0.mk`](expat-2.1.0.mk)  
         * [`lzma-xz-5.2.1.mk`](lzma-xz-5.2.1.mk) 
         * [`libjpeg-6b.mk`](libjpeg-6b.mk)
         * [`libpng-1.6.34.mk`](libpng-1.6.34.mk)

The projects are listed in the order of compilation
   * indentation implies dependency

* first results:
   * normal spatialite functionality
   * unexpected rasterlite2 version number [returns the png-version]
   * ['--> first image retrieved in geopaparazzi'](RL2_GetMapImage-from-geopaparazzi-01)
   * ['--> first image shown in geopaparazzi'](RL2_GetMapImage-from-geopaparazzi-02)


```c
GEOPAPARAZZI: DaoSpatialite.JavaSqliteDescription
[
 sqlite[3.8.10.2],
 spatialite[4.4.0-RC1],
 proj4[Rel. 4.9.3, 15 August 2016],
 geos[3.6.1-CAPI-1.10.1 r0],
 rttopo[1.1.0-dev],
 spatialite_properties
 [
  HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
  HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[0],HasRtTopo[1],
  HasGCP[1],HasTopology[1],HasLibXML2[1],
  HasEpsg[1],HasFreeXL[0],HasGeoPackage[1],
  target_cpu[armeabi-v7a]
 ],
 rasterlite2_properties[1.6.10]
]
recovery_mode[STRICT]
```
* `rasterlite2_properties`
   * should show `1.0.0-devel`
      * but is showing the first static lib being linked (libpng)

---
**Note**:
* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

<a name="cpufeatures"/>
* ` unknown type name 'AndroidCpuFamily'`
   * after compiling correctly for `armeabi`
      * `armeabi-v7a` failed during **libwebp**
         * added to: `Android_R4.2.0.mk`
            * [`Android NDK CPU Features detection library`](http://www.kandroid.org/ndk/docs/CPU-FEATURES.html)

   * add the following in the projects that need `cpufeatures`
      * in this case [`libwebp-0.4.0.mk`](libwebp-0.4.0.mk)
      * `LOCAL_STATIC_LIBRARIES := cpufeatures`
         * after the source files
   a add as **last** entry in `Android_R4.2.0.mk`
```c
$(call import-module,android/cpufeatures)
```

---
2018-03-09: Mark Johnson, Berlin Germany

---