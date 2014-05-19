---
[<-- 'List of Themes'] (Home#themes) 

[<-- 'List of Projects'] (Home#projects) 

---
**jssqlite 20120209**

The **original** source code can be found in the `archive` directory
* [[`javasqlite-20120209.tar.gz` - 550.5 kB |https://github.com/geopaparazzi/libjsqlite-spatialite-android/blob/master/archive/javasqlite-20120209.tar.gz ]]

* **Note**:
   * this code has been adapted, due to changes in `spatialite` starting with version
      * `4.1.0`
         * where `spatialite_init` was declared **DEPRECATED**
```
This function is now DEPRECATED because is not reentrant (not thread safe);
 use spatialite_init_ex() for all new development.
```
```c
/* definition to expand macro then apply to pragma message */
#define VALUE_TO_STRING(x) #x
#define VALUE(x) VALUE_TO_STRING(x)
#define VAR_NAME_VALUE(var) #var "="  VALUE(var)
// print out values
#pragma message(VAR_NAME_VALUE(HAVE_SPATIALITE41))
#pragma message(VAR_NAME_VALUE(HAVE_RASTERLITE2))
/*
#if HAVE_SPATIALITE41 == 1
 /* Since 4.1.1: spatialite_init(1) is now DEPRECATED because is not reentrant (not thread safe) */
 /* Initializes a SpatiaLite connection. */
    void *cache = spatialite_alloc_connection();
    spatialite_init_ex((sqlite3 *)h->sqlite,cache,0);
#pragma message(VAR_NAME_VALUE(HAVE_SPATIALITE41))
#if HAVE_RASTERLITE2 == 1
    /* Initializes the (Rasterlite2) library */
    rl2_init((sqlite3 *)h->sqlite,0);
#pragma message(VAR_NAME_VALUE(HAVE_RASTERLITE2))
#endif
*/
```
---
* **used by**:
   * [['Android_R4.2.0.mk - for Spatialite 4.2.0, with Rasterlite2'|Android_R4.2.0.mk]]
      * same as [[`jsqlite-20120209.mk`|jsqlite-20120209.mk]] **plus** support for
         * [['rasterlite2-4.2.0.mk - Rasterlite2 - with Spatialite 4.2.0-dev'|Rasterlite2---rasterlite2-4.2.0.mk]]

---
* **code changes**:
   * TODO

---
2014-05-05: Mark Johnson, Berlin Germany

---
