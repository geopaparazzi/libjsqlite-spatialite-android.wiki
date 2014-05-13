---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**libxml2-2.9.1.mk - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`libxml2-2.9.1.tar.gz` - 898.5.4 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/libxml2-2.9.1.tar.gz ]]

---
* [`libxml2-2.9.1.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/libxml2-2.9.1.mk)
   * **dependent on**
      * [[`iconv-1.13.1.mk`|iconv-1.13.1.mk]] 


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
2014-05-05: Mark Johnson, Berlin Germany

---
