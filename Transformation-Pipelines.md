### 1.  GPM weather data to Topoflow Climate :
Data transformation to generate [TopoFlow](https://github.com/peckhams/topoflow36)-ready precipitation files (RTS) from [Global Precipitation Measurement (GPM)](https://gpm.nasa.gov/data-access/downloads/gpm) data sources

#### List of parameters:

```
* input_dir: path to input directory (GPM netCDF files)
* temp_dir: path to temporary directory
* output_file: path to output file
* var_name: variable name
* DEM_bounds: bounding box
* DEM_xres_arcsecs: x-resolution
* DEM_yres_arcsecs: y-resolution
```
#### Sample files
* Configuration file: [Download](https://github.com/mintproject/MINT-Transformation/blob/master/examples/topoflow4/topoflow_climate.yml). 
* Sample GPM netCDF file: [Download](https://drive.google.com/file/d/1NQsWHwctdiF8UfMGqaxuc9lpDSVxOcvG/view).
* Complete GPM dataset (netCDF format): [Download](https://gpm.nasa.gov/data-access/downloads/gpm)

### 2.  ISRIC SoilGirds to Topoflow Soil:
Data transformation to generate [TopoFlow](https://github.com/peckhams/topoflow36)-ready precipitation files (RTS) from [ISRIC SoilGrids](https://soilgrids.org/) data sources

#### List of parameters:

```
* input_dir: path to input directory (ISRIC soil files)
* output_dir: path to output directory
* layer: soil layer
* DEM_bounds: bounding box
* DEM_xres_arcsecs: x-resolution
* DEM_yres_arcsecs: y-resolution
```
#### Sample files
* Configuration file: [Download](https://github.com/mintproject/MINT-Transformation/blob/master/examples/topoflow4/topoflow_soil.yml). 
* Sample ISRIC SoilGrids folder: [Download](https://drive.google.com/file/d/1of2qK2hPrZSItBgjhEHYa7TGze7OO2pK/view?usp=sharing).
* Complete ISRIC SoilGrids dataset: [Original](https://soilgrids.org/) or [MINT-Server](https://data.mint.isi.edu/files/raw-data/ISRIC/)

### 3.  GLDAS2CyclesFunc:
Data transformation to generate [Cycles](https://github.com/PSUmodeling/Cycles)-ready input files (RTS) from [GLDAS](https://ldas.gsfc.nasa.gov/data) weather data sources

#### List of parameters:

```
* start_date: start date of GLDAS data
* end_date: end date of GLDAS data
* gldas_path: path to GLDAS data directory
* output_prefix: prefix for output files
* latitude: latitude (either lat/long or coord_file need to be provided)
* longitude: longitude
* coord_file: path to coordinate file (contains a list of lat/long for many locations)
```

#### Sample files
* Configuration file: [Download](https://github.com/mintproject/MINT-Transformation/blob/master/examples/gldas2cycles). 
* Complete GLDAS dataset: [Download](https://data.mint.isi.edu/files/raw-data/GLDAS/)