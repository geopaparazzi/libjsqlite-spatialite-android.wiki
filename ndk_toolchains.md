---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**Creating toolchains from ndk**

The original source code archive can be found in the `archive` directory
* [`Building Open Source Projects Using Standalone Toolchains`](https://developer.android.com/ndk/guides/standalone_toolchain.html#building_open_source_projects_using_standalone_toolchains)

---
* [`freetype-2.6.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/freetype-2.6.mk)
   * **used by**:
      * [`cairo-1.14.2.mk for Rasterlite2 - with Spatialite 4.2.0-dev`](cairo-1.14.2.mk)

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
2018-03-11: Mark Johnson, Berlin Germany

---