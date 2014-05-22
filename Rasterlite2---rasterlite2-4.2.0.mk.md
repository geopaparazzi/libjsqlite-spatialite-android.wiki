[<-- 'List of Themes'] (Home#themes) 


[<-- 'List of Projects'] (Home#projects) 

---

The source code used here is based of the **development** version extracted on
* 2014-05-02
* [[`20140502.librasterlite2-4.2.0.tar.bz2` - 14.4 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/20140502.librasterlite2-4.2.0.tar.bz2 ]]

---
* used in project make file [[`Android_R4.2.0.mk`|Android_R4.2.0.mk]]
   * make file `rasterlite2-4.2.0.mk`
      * reference in project make file [[`jsqlite-R4.2.0.mk`|jsqlite-R4.2.0.mk]]

---
* [`rasterlite2-4.2.0.mk`](https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/rasterlite2-4.2.0.mk)
   * **dependent on**:
      * [[`sqlite-3080100.mk`|sqlite-3080100.mk]]
      * [[`libgeotiff-1.4.0.mk`|libgeotiff-1.4.0.mk]]
         * which is depends on
            * [[`proj4-4.8.0.mk`|proj4-4.8.0.mk]]
            * [[`libtiff-4.0.3.mk`|libtiff-4.0.3.mk]]
            * [[`libjpeg-8d.mk`|libjpeg-8d.mk]]
      * [[`giflib-5.0.6.mk`|giflib-5.0.6.mk]]
      * [[`cairo-1.12.14.mk`|cairo-1.12.14.mk]]
         * ***code changes***
         * [[`pixman-0.32.4.mk`|pixman-0.32.4.mk]]
      * [[`libpng-1.6.10.mk` | libpng-1.6.10.mk]]
      * [[`libwebp-0.4.0.mk`|libwebp-0.4.0.mk]]
         * ***code changes***
      * [[`libxml2-2.9.1.mk`| libxml2-2.9.1.mk]]
         * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]]
      * [[`libcurl-7.36.0.mk`|libcurl-7.36.0.mk]]
      * [[`lzma-xz-5.1.3a.mk`|lzma-xz-5.1.3a.mk]]

---
***flags settings***

```bash
# comment out TARGET_CPU in config.h - will be replaced with TARGET_ARCH_ABI
spatialite_flags := \
 -DOMIT_FREEXL \
 -DTARGET_CPU=\"$(TARGET_ARCH_ABI)\" \
 -Dfdatasync=fsync \
 -DSQLITE_ENABLE_RTREE=1 \
 -DSQLITE_OMIT_BUILTIN_TEST=1

# comment out TARGET_CPU in config.h - will be replaced with TARGET_ARCH_ABI
rasterlite2_flags := \
 -DTARGET_CPU=\"$(TARGET_ARCH_ABI)\" \
 -O
```
---
**needed code changes**
* `rl2paint.c`
   * `rl2paint.c:56:25: fatal error: cairo/cairo.h`
      * changed `cairo/cairo.h` to
         * `cairo.h`
      * the same for 
         * `cairo-svg.h`
         * `cairo-pdf.h`

---
**Note:**
* when compiled, `rasterlite2.c` receives the following errors:

```
/tmp/ccBXOaPj.s: Assembler messages:
/tmp/ccBXOaPj.s:254: Error: branch out of range
```

* to resolve this it must be compiled
   * without `-g` and `-O` added (which overrides  -g):
      * `rasterlite2_flags := -O` in `rasterlite2-4.2.0.mk`

* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

---
2014-05-05: Mark Johnson, Berlin Germany

---

