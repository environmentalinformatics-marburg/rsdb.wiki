### Some layers are not listed on the web interface
**Reason:**
The list of layers may be not up to date, e.g. a RSDB task created a new layer.

**Solution:**
At some pages on the web interface is a "layer list reload"-button, e.g. on the "Layers"-tab on the top left. Just click this button.  
Alternatively you can reload the web interface by your browser, e.g. by pressing "F5".

### Import of point cloud as '.laz' files fails

**Reason:**
Bugs in an external library may lead to failed read of LAZ files. As soon as the external library updates we will update it in RSDB. ('.las' files are read without external library.)

**Solution:**
Convert LAZ files to LAS files and import LAS files in RSDB.  
laszip is needed for Format conversation from LAZ to LAS. It can be found here: [https://github.com/LAStools/LAStools.github.io/tree/master/download](https://github.com/LAStools/LAStools.github.io/tree/master/download)  
download file: `laszip-cli.exe` or `laszip.exe` or `laszip64.exe`

### Manually remove RSDB layers

**Reason:** 
You created lots of layers in RSDB and you want to remove a large number of the layers.  
*Note: Single layer removal is supported by the web interface.*

**Solution:**
Stop RSDB server. At RSDB folder there are subfolders containing the layers separated by layer type.

RSDB subfolders:
* `pointcloud` for PointCloud (point cloud data)
* `pointdb` for PointDB (obsolete type of point cloud data)
* `rasterdb` for RasterDB (raster data)
* `vectordb` for VectorDB (vector data: points, lines, polygons) (ROI and POI layers are implicit vector layers)

Within that subfolders, folders named with the layer IDs are contained.

Delete selected ID-folders to remove unneeded layers. *Make sure to only do this when RSDB is not running!* 
 
Start RSDB again. RSDB automatically recognizes removed folders and removes cataloging data of that layers.

### Uncovered issues

RSDB issues are managed on [GitHub](https://github.com/environmentalinformatics-marburg/rsdb/issues).  

If your issue is not listed on this current troubleshooting page check if the issue is listed already on [GitHub](https://github.com/environmentalinformatics-marburg/rsdb/issues).  
Otherwise you can create a **[new issue message](https://github.com/environmentalinformatics-marburg/rsdb/issues/new)**.
