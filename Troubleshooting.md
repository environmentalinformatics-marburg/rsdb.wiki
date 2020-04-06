### Import of point cloud as LAZ files fails

**Reason:**
Bugs in an external library may lead to failed read of LAZ files. As soon as the external external library updates we will update it in RSDB. (LAS files are read without external library.)

**Solution:**
Convert LAZ files to LAS files and import LAS files in RSDB.