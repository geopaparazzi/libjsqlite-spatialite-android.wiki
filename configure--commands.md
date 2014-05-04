
[<-- 'List of Themes'] (Home#themes) 

---
`./configure` commands:
* as a general rule, most projects can be configured with:
   * `./configure --build=x86_64-pc-linux-gnu --host=arm-linux-eabi`
* with `sqlite`this rule does ***NOT*** apply.
   * amalgamation: there is no `./configure` file
   * needed settings must be done in the `sqlite-*.mk` files
* with `spatialite`this rule does ***NOT*** apply.  [spatialite-users: 2014-01-02]
   * you must adapt the `./configure` depending on the GEOS-related settings
      * `GEOS < 3.3.0`
         * `./configure --build=x86_64-pc-linux-gnu --host=arm-linux-eabi`
            * please note: these versions are nowadays completely obsolete and always impliy: `--disable-geosadvanced=yes`
      * `GEOS 3.3.x`
         * <pre>./configure --build=x86_64-pc-linux-gnu --host=arm-linux-eabi
            --enable-geosadvanced=yes</pre>
            * but always implies: `--disable-geostrunk=yes`
      * `GEOS > 3.4.x`
         * <pre>./configure --build=x86_64-pc-linux-gnu --host=arm-linux-eabi
           --enable-geosadvanced=yes --enable-geostrunk=yes</pre>
            * (e.g. suppprting the Delaunay Triangulation)
   * for Android, it may be better to set this in the `spatialite-*.mk` files
      * at the moment I am glad that it works at all

* version shown in geopaparazzi:
   * <pre>[javasqlite[20120209],spatialite[4.1.1],proj4[Rel. 4.8.0, 6 March 2012],
   geos[3.4.2-CAPI-1.8.2 r3921],
   spatialite_properties[HasIconv[1],HasMathSql[1],HasGeoCallbacks[0],HasProj[1],
   HasGeos[1],HasGeosAdvanced[1],HasGeosTrunk[1],HasLwGeom[0],
   HasLibXML2[0],HasEpsg[1],HasFreeXL[0]]]
   </pre>

---
2014-05-04: Mark Johnson, Berlin Germany

---