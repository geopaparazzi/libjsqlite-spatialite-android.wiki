---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**iconv-1.15.mk - for Spatialite and libxml2-2.9.8**

The original source code archive can be found in the `archive` directory
* [`libiconv-1.15.tar.gz` - 5.3 MB](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/libiconv-1.15.tar.gz )

---
* [`iconv-1.15.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/iconv-1.15.mk)
   * **used in**
      * [`spatialite-4.5.0.mk`](spatialite-4.5.0.mk)
      * [`libxml2-2.9.8.mk`](libxml2-2.9.8.mk)

***code changes***

* ***config.h***
   * **libiconv-1.15**
   * **libiconv-1.15/lib**
   * **libiconv-1.15/libcharset**

must be commented out:

```c
/* Define if you have <langinfo.h> and nl_langinfo(CODESET). */
/* #undef HAVE_LANGINFO_CODESET */
```

---
2018-03-09: Mark Johnson, Berlin Germany

---
