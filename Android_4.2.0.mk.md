---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**Android_4.2.0.mk - for Spatialite 4.2.0, without Rasterlite2**
* this is based [2014-05-02] on **development** coded extracted on `2014-05-02`

---
* [[`Android_4.2.0.mk`|Android_4.2.0.mk]]
   * [[`jsqlite-R4.2.0.mk`|jsqlite-R4.2.0.mk]]
      * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
      * [['spatialite-4.2.0.mk without Rasterlite2 '|spatialite-4.2.0.mk]]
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
* `Android_4.2.0.mk`
   * `jsqlite-R4.2.0.mk`
      * `sqlite-3080100.mk`
      * `spatialite-4.2.0.mk`
         * `iconv-1.13.1.mk`
            * For Spatialite with VirtualShapes,VirtualXL support
               * `iconv` is needed
         * `proj4-4.8.0.mk`
         * `geos-3.4.2.mk`

---
**Note**:
* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

---
2014-05-05: Mark Johnson, Berlin Germany

---