### Welcome to the MINT-Transformation wiki!
#### A framework to construct a transformation pipeline based on a given specifications

Our framework can incoporate general transformation libraries (e.g. **GDAL**, **xarray**) in form of wrapper functions and perform these implemented transformation operations. For instance, we already imported [Topoflow transformation notebook](https://github.com/peckhams/topoflow36/blob/master/TopoFlow_Utils_Demo1.ipynb) in our system.

Our framework also allows users to write format-independent transformation functions with the help of [D-REPR](https://github.com/usc-isi-i2/d-repr/). MINT-Transformation takes care of reading and writing data from/to different data formats while users can implement the transformations using a common graph-like representation.

List of currently supported adapters can be found [here](https://github.com/mintproject/MINT-Transformation/wiki/Transformation-Adapters).

The stream update version of the framework is coming soon. This update allows the pipeline to be run against large datasets of multiple TBs