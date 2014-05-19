First RasterLite2 Image from spatialite database shown in `geopaparazzi`

[<-- `Android_R4.2.0.mk` ] (Android_R4.2.0.mk)

---
* Retrieve a portion of the Raster-Image
   * as `TILE`
      * `GeopackageTileDownloader` 
         * should be renamed to 
            * `SpatialRasterTileDownloader` 

```cpp
// executeJob
...
if (mapType.equals("RasterLite2"))
{
 tileQuery=mapType;
 int zoomLevel = tile.zoomLevel;
 int tileX = (int) tile.tileX;
 int tileY = (int) tile.tileY; 
 double[] tileBounds = Utilities.tileLatLonBounds(tileX, tileY, zoomLevel, Tile.TILE_SIZE);
 rasterBytes = spatialDatabaseHandler.getRasterTileBounds(rasterTable,tileBounds,tileSize);
}
...
```
* `SpatialiteDatabaseHandler` 
```cpp
    /**
     * Retrieve rasterlite2 image of a given bound and size.
     *
     * https://github.com/geopaparazzi/Spatialite-Tasks-with-Sql-Scripts/wiki/RL2_GetMapImage
     * @param table the table to use.
     * @param tileBounds [west,south,east,north] [minx, miny, maxx, maxy] bounds.
     * @param i_tile_size default 256 [Tile.TILE_SIZE].
     * @return the image data as byte[]
     */
    @Override
    public byte[] getRasterTileBounds(SpatialTable rasterTable,double[] tileBounds, int i_tile_size)  {
        byte[] bytes=SpatialiteUtilities.rl2_GetMapImageTile(db_java,rasterTable.getSrid(),rasterTable.getTableName(),tileBounds,i_tile_size);
        if (bytes != null) {
         return bytes;
        }
        return null;
    }

```
* Area around Brandenburger Tor at Zoom 16
   * with `SpatialView` of geometries of 1912

* ![geopaparazzi - Zoom 16](images/RasterLite2/20140519.Rasterlite2.Zoom_16.png)
   * slower than the mbtiles rendering
      * about the same as when downloading from an online service
   * black line around tiles starting at zoom level 17-20
     
---

2014-05-19: Mark Johnson, Berlin Germany

---