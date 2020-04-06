### Import of point cloud as '.laz' files fails

**Reason:**
Bugs in an external library may lead to failed read of LAZ files. As soon as the external external library updates we will update it in RSDB. ('.las' files are read without external library.)

**Solution:**
Convert LAZ files to LAS files and import LAS files in RSDB.  
laszip is needed for Format conversation from LAZ to LAS. It can be found here: [https://github.com/LAStools/LAStools.github.io/tree/master/download](https://github.com/LAStools/LAStools.github.io/tree/master/download)  
download file: `laszip-cli.exe` or `laszip.exe` or `laszip64.exe`