---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**liblzma from xz-5.6.0 - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`xz-5.0.5.tar.bz2` - 621.1 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/xz-5.0.5.tar.bz2 ]]

---
* [`lzma-xz-5.0.5.mk`](https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/lzma-xz-5.0.5.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---
***compile errors***
* `xz-5.0.5/src/liblzma/common/common.h`
```
:92:27: error: expected ';', ',' or ')' before 'in'
:135:2: error: unknown type name 'lzma_code_function'
:208:32: error: expected ',' or ';' before 'lzma_attr_alloc_size'
:238:51: error: expected ';', ',' or ')' before 'in'

```
* **cause**
   * **unknown** 2015-05-06


---
* **code change**
   * `none as yet`: 


---
2014-05-06: Mark Johnson, Berlin Germany

---
