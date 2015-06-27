---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**giflib-5.1.1.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`giflib-5.1.1.tar.bz2` - 621.1 kB |https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/giflib-5.1.1.tar.bz2 ]]

---
* [`giflib-5.1.1.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/giflib-5.1.1.mk)
   * **used by**:
      * [['rasterlite2-4.3.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.3.0.mk]]


---
***compile errors***
* `giflib-5.1.1/lib/egif_lib.c`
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
   * `/giflib-5.1.1/lib/gif_lib.h`: added
      * `# define S_IREAD        S_IRUSR`
      * `# define S_IWRITE       S_IWUSR`
      * `# define S_IEXEC        S_IXUSR`


---
2015-06-27: Mark Johnson, Berlin Germany

---