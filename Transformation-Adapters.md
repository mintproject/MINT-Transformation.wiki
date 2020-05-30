#### 1.  Topoflow4ClimateWriteFunc:
Transform GPM weather netCDF4 files to rts/rti files that can be used as input for Topoflow. Perform cropping, regridding and resampling using GDAL.

##### List of parameters:

```
* input_dir: path to input directory (GPM netCDF files)
* temp_dir: path to temporary directory
* output_file: path to output file
* var_name: variable name
* DEM_bounds: bounding box
* DEM_xres_arcsecs: x-resolution
* DEM_yres_arcsecs: y-resolution
```
Sample configuration file can be found [here](https://github.com/mintproject/MINT-Transformation/blob/master/examples/topoflow4/topoflow_climate.yml). A sample GPM netCDF file can be found [here](https://drive.google.com/file/d/1NQsWHwctdiF8UfMGqaxuc9lpDSVxOcvG/view).

#### 2.  Topoflow4SoilWriteFunc:
Transform ISRIC soil files to rts/rti files that can be used as input for Topoflow. Perform cropping, regridding and resampling using GDAL.

##### List of parameters:

```
* input_dir: path to input directory (ISRIC soil files)
* output_dir: path to output directory
* layer: soil layer
* DEM_bounds: bounding box
* DEM_xres_arcsecs: x-resolution
* DEM_yres_arcsecs: y-resolution
```
Sample configuration file can be found [here](https://github.com/mintproject/MINT-Transformation/blob/master/examples/topoflow4/topoflow_soil.yml). A sample ISRIC soil folder can be found [here](https://drive.google.com/file/d/1of2qK2hPrZSItBgjhEHYa7TGze7OO2pK/view?usp=sharing).

#### 3.  GLDAS2CyclesFunc:
Transform GLDAS data to the input format needed for Cycles. 

##### List of parameters:

```
* start_date: start date of GLDAS data
* end_date: end date of GLDAS data
* gldas_path: path to GLDAS data directory
* output_prefix: prefix for output files
* latitude: latitude (either lat/long or coord_file need to be provided)
* longitude: longitude
* coord_file: path to coordinate file (contains a list of lat/long for many locations)
```
Sample configuration and input files can be found [here](https://github.com/mintproject/MINT-Transformation/blob/master/examples/gldas2cycles). You can download the complete GLDAS dataset (2000-2019) [here](https://data.mint.isi.edu/files/raw-data/GLDAS/) to run the full transformation pipeline.