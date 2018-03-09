---
[<-- 'List of Themes'](Home#themes) 

[<-- 'List of Projects'](Home#projects) 

---
**libxml2-2.9.8.mk - for Spatialite and Rasterlite2**

The original source code archive can be found in the `archive` directory
* [`libxml2-2.9.8.tar.gz` - 3.0 MB](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/archive/libxml2-2.9.8.tar.gz)

---
* [`libxml2-2.9.8.mk`](https://raw.github.com/geopaparazzi/libjsqlite-spatialite-android/master/libjsqlite-spatialite-android/spatialite-android-library/jni/libxml2-2.9.8.mk)
   * **dependent on**
      * [`iconv-1.15.mk`](iconv-1.15.mk) 


---

***flags settings***

```
xml2_flags := \
 -DHAVE_CONFIG_H=1 \
 -D HAVE_ERRNO_H=0 \
 -DLIBXML_THREAD_ENABLED=1
```

***code changes***
* in `trio.c`
   * ` /* # define USE_LOCALE */`
      * to prevent the following errors:

```
error: 'struct lconv' has no member named 'decimal_point'
error: 'struct lconv' has no member named 'thousands_sep'
error: 'struct lconv' has no member named 'grouping'
```


---
2018-03-09: Mark Johnson, Berlin Germany

---
