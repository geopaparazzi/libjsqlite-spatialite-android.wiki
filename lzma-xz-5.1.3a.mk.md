---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**liblzma from xz-5.1.3 alpha - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`xz-5.1.3alpha.tar.gz` - 1.3 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/xz-5.1.3alpha.tar.gz ]]

---
* [`lzma-xz-5.1.3a.mk`](https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/lzma-xz-5.1.3a.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---
***compile errors***
* `xz-5.1.3alpha/src/common/mythread.h`
```
 :85:1:error: unknown type name 'sigset_t'
```
* `sigset_t` is however defined in android
   * `arch-arm/usr/include/asm/signal.h:typedef unsigned long sigset_t;
`

* **cause**
   * **unknown** 2015-05-06


---
* **code change**
   * `none as yet`: 


---
2014-05-06: Mark Johnson, Berlin Germany

---
