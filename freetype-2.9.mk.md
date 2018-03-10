---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**freetype-2.9 - for cairo-1.14.12**

The original source code archive can be found in the `archive` directory
* [`freetype-2.9.tar.gz` - 2.5 MB](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/freetype-2.9.tar.gz)

---
* [`freetype-2.9.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/freetype-2.9.mk)
   * **used by**:
      * [`cairo-1.14.12.mk for Rasterlite2 - with Spatialite 4.5.0-dev`](cairo-1.14.12.mk)

---

***flags settings***
```c
 freetype_flags := \
 -DDARWIN_NO_CARBON \
 -DFT2_BUILD_LIBRARY \
 -fPIC \
 -DPIC
```


---
2018-03-10: Mark Johnson, Berlin Germany

---