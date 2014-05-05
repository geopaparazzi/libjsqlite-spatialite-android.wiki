---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**giflib-5.6.0.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`giflib-5.0.6.tar.bz2` - 621.1 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/giflib-5.0.6.tar.bz2 ]]

---
* [`giflib-5.6.0.mk`](https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/giflib-5.6.0.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---
***compile errors***
* `giflib-5.0.6/lib/egif_lib.c`
```
 error: 'S_IREAD' undeclared
 error: 'S_IWRITE' undeclared
```
* **cause**
   * On Linux, sys/stat.h has the following defines
      * it seems they have been deprecated
         * but are still used in this older code

---
* **code change**
   * `/giflib-5.0.6/lib/gif_lib.h`: added
      * `# define S_IREAD        S_IRUSR`
      * `# define S_IWRITE       S_IWUSR`
      * `# define S_IEXEC        S_IXUSR`


---
2014-05-05: Mark Johnson, Berlin Germany

---
