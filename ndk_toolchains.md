---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**Creating toolchains from the installed ndk**

The original documentation for this theme can be found here:
* [`Building Open Source Projects Using Standalone Toolchains`](https://developer.android.com/ndk/guides/standalone_toolchain.html#building_open_source_projects_using_standalone_toolchains)

---
* Goal is to call **./configure** for a specific project, using a specific target 
   * **armeabi-v7a**  32-bit  
   * **arm64-v8a**    64-bit
   * **x86_64**       64-bit
      * such as this project that contains **arm** specific source code not used in X86
         * [`pixman-0.34.0.mk`](pixman-0.34.0.mk)

---

***NDK***

First you must download the latest ndk from here:

   * [`NDK Downloads`](https://developer.android.com/ndk/downloads/index.html)

```c
wget https://dl.google.com/android/repository/android-ndk-r16b-linux-x86_64.zip
```
At the time of writing it is version **r16b**

I have placed this in
***long/path/to/adt-bundle-linux/archive***

and unziped the archive to 
**long/path/to/adt-bundle-linux/ndk**

so that you now have a directory called:
   * **long/path/to/adt-bundle-linux/ndk/android-ndk-r16b**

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