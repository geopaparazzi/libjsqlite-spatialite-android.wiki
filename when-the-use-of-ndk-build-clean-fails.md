
[<-- 'List of Themes'] (Home#themes) 

---
Notes: when the use of `ndk-build clean` fails:
* This is a bug in ndk **r8e**. Works correctly in `r9c`
   * How to fix it:
      * Edit the file $(ndk_dir)build/core/build-binary.mk
      * Change the line
      <pre>
$(cleantarget): PRIVATE_CLEAN_FILES := ($(my)OBJS)
**to**
$(cleantarget): PRIVATE_CLEAN_FILES :=  ***$***($(my)OBJS)
</pre>
         * after that it should work correctly
<pre>
Clean: geos [armeabi]
Clean: gnustl_shared [armeabi]
Clean: gnustl_static [armeabi]
Clean: iconv [armeabi]
Clean: jsqlite [armeabi]
Clean: proj [armeabi]
Clean: spatialite [armeabi]
Clean: sqlite [armeabi]
Clean: geos [armeabi-v7a]
...
Clean: proj [x86]
Clean: spatialite [x86]
Clean: sqlite [x86]
</pre>
* it is important to use `ndk-build clean` before making major configuration changes
   * avoids something in the project getting `confused` ...


---
2014-05-04: Mark Johnson, Berlin Germany

---