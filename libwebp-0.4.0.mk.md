---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**libwebp-0.4.0.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`libwebp-0.4.0.tar.gz` - 887.9 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/libwebp-0.4.0.tar.gz ]]

---
* [`libwebp-0.4.0.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/libwebp-0.4.0.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---

***flags settings***

```bash
ifeq ($(TARGET_ARCH),x86)
 LOCAL_CFLAGS   := $(webp_flags)
else 
 ifeq ($(TARGET_ARCH),mips)
  LOCAL_CFLAGS   := $(webp_flags)
 else
  LOCAL_CFLAGS   := -mfpu=neon $(webp_flags)
 endif
endif
```

* after source files:
   * ``LOCAL_STATIC_LIBRARIES := cpufeatures` to `libwebp-0.4.0.mk`
      * and add to the **end of** `Android_R4.2.0.mk`
         * `$(call import-module,android/cpufeatures`


---
***code changes*** [2014-05-14: no longer needed]
* `cpu.c`
   * added `machine/`
      * `#include <machine/cpu-features.h>`
         * this is ***not needed*** after adding
            * `LOCAL_STATIC_LIBRARIES := cpufeatures` to `libwebp-0.4.0.mk`

* this later caused to following while compiling for `armeabi-v7a`:
   * `libwebp-0.4.0/src/dsp/cpu.c`
```c
:60:3: error: unknown type name 'AndroidCpuFamily'
:63:27: error: 'ANDROID_CPU_FAMILY_ARM' undeclared (first use in this function)
:64:34: error: 'ANDROID_CPU_ARM_FEATURE_NEON' undeclared (first use in this function)
```
* added
   * `LOCAL_STATIC_LIBRARIES := cpufeatures`to ``libwebp-0.4.0.mk``
      * `#include <cpu-features.h>` in `libwebp-0.4.0/src/dsp/cpu.c`
         * compiled and linked for
            * `armeabi`
         * `armeabi-v7a` : Assembler messages:
            * `[armeabi-v7a] Compile thumb  : webp <= dec_neon.c`
            * `Error: selected processor does not support Thumb mode`  ...
               * resolved after adding `-mfpu=neon`
      * and add to the **end of** `Android_R4.2.0.mk`
         * `$(call import-module,android/cpufeatures`

```c
[armeabi-v7a] StaticLibrary  : libwebp.a
[armeabi-v7a] SharedLibrary  : libjsqlite.so
[armeabi-v7a] Install        : libjsqlite.so => libs/armeabi-v7a/libjsqlite.so
```

* at the moment we are happy
   * `[x86]` is now compiling

---
2014-05-14: Mark Johnson, Berlin Germany

---
