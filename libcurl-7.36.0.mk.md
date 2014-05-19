---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**curl 7.36.0 - for Rasterlite2**

The original source code archive can be found in the `archive` directory
* [[`curl-7.36.0.tar.bz2` - 2.8 MB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/curl-7.36.0.tar.bz2 ]]

---
* [`libcurl-7.36.0.mk`] (https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/libjsqlite-spatialite-android/spatialite-android-library/jni/libcurl-7.36.0.mk)
   * **used by**:
      * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]


---
***compile errors***
* `curl-7.36.0/include/curl/curlrules.h`
```
:142:3: error: size of array '__curl_rule_01__' is negative
;152:3: error: size of array '__curl_rule_02__' is negative
```
* **cause**
<a name="error_cause"/>
   * during `./ configure` on 64-bit machine
      * `CURL_SIZEOF_CURL_OFF_T`
      * `CURL_SIZEOF_CURL_OFF_T`
         * were set to `8`
            * `sizeof(long)`
   * this is later check while compiling
     * and it seems that it should be `4`


---
* **code changes**
   * `curl-7.36.0/include/curl/curlbuild.h`
      * `#define CURL_SIZEOF_LONG 4`
      * `#define CURL_SIZEOF_CURL_OFF_T 4`

   * `curl-7.36.0/src/tool_xattr.c:25:66: fatal error: sys/xattr.h: No such file or directory`
      * `<linux/xattr.h>` instead of `<sys/xattr.h>`
`

---
2014-05-05: Mark Johnson, Berlin Germany

---
