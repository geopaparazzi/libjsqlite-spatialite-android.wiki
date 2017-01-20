[<-- 'List of Themes'] (Home#themes) 

[--> 'Spatialite only'] (#project_4.3.0) 

[--> 'Spatialite with Rasterlite2'] (#project_R4.3.0) 

---
<a name="project_4.4.0"/>

Project to create the libjsqlite.so, based on Spatialite 4.4.0-rc 1 (2016-12-10)
* `android-ndk-r9c` was used to compile this project properly
* `geos-3.6.1` from 2016-12-24
* `proj4-3.9.3` from 2016-09-02
* `rttopo 1.1.0-dev` from 2016-12-20

* in the `archive` directory there is a 
   * [[`20170118.libjsqlite.4.4.0.tar.bz2` - 11.4 MB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.4.4.0.tar.bz2 ]]
      * with the compiled versions of `libjsqlite.so` for
         * `armeabi`, `armeabi-v7a` and `x86`

Configuration used presently [**2017-01-18**]:
* [['Android_4.4.0.mk - for Spatialite 4.4.0-dev'|Android_4.4.0.mk]]
* Application.mk
   * `armeabi  armeabi-v7a x86`
   </pre>

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.4.4.0.tar.bz2
```

---
<a name="project_R4.4.0"/>

   * [['Android_R4.4.0.mk - based on Spatialite 4.4.0-rc 1, with Rasterlite2'|Android_R4.4.0.cutline.mk]] 
      * status **2017-01-18**:
         * `sqlite` compiled version 3.8.10.2
         * `armeabi` compiled and linked (with `-mfpu=neon`)
         * `armeabi-v7a`:  compiled and linked (with `-mfpu=neon`)
         * `X86` compiled and linked (**without** `-mfpu=neon`)
            * `pixman-0.32.4.mk` and `libwebp-0.4.0.mk`
               * `NEON / SIMD`
                  * specific code must be **excluded**

* in the `archive` directory there is a archive with the compile library’s:
   *    * [[`20170118.libjsqlite.R4.4.0.tar.bz2` - 17.1 MB with RasterLite2 support|https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.R4.4.0.tar.bz2 ]]

```linux
wget https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/20170118.libjsqlite.R4.4.0.tar.bz2
```
---
2017-01-20: Mark Johnson, Berlin Germany

---