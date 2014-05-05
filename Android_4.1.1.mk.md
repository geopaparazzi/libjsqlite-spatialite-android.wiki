---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**Android_4.1.1.mk - for Spatialite 4.1.1**

---
* to create this project:
   * replace `Android.mk` with `Android_4.1.1.mk` 
   * run
      * `ndk-build clean`
      * `ndk-build`

---
**Note**:
* with `ndk-build V=1` 
   * you can see where flags for compiling are being used
      * the `-g` comes first (from the original `Makefile` of the project) 
      * `-O` comes later, overriding `-g`

---
2014-05-05: Mark Johnson, Berlin Germany

---