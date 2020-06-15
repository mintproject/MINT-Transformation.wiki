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
* Complete ISRIC SoilGrids dataset: [Original](https://soilgrids.org/) | [MINT-Server](https://data.mint.isi.edu/files/raw-data/ISRIC/)

### 3.  GLDAS to Cycles:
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

### 4.  GLDAS woreda daily all variables aggregation:
Data transformation to crop and aggregate daily values of all standard variables for all woredas from [GLDAS](https://ldas.gsfc.nasa.gov/gldas) data sources and return a CSV file.

#### List of parameters:

```
* gldas_dataset_id: DataCatalog dataset ID for GLDAS
* agg_function: Operation to be used for aggregation. Values can be ("sum", "average", "count")
* agg_time_period: Time period for aggregation. Values can be ("minute", "hour", "day", "month", "year")
* range_start_time: Start time to filter Resources for DataCatalog GLDAS Dataset (can also be "null" to leave this end open) name
* range_end_time: End time to filter Resources for DataCatalog GLDAS Dataset (can also be "null" to leave this end open)
* range_step_time: ISO 8601 duration string representing the step (or timedelta) to loop from range_start_time to range_end_time
* shapefile_dataset_id: DataCatalog Dataset ID for Shapefile with woredas
* csv_output_file: Filename for output CSV
```
#### Sample files
* Configuration file: [Download](https://github.com/mintproject/MINT-Transformation/blob/master/examples/aggregation/average_daily_all_variables.yml). 

### 5.  GLDAS woreda monthly 1 variable aggregation:
Data transformation to crop and aggregate daily values of all standard variables for all woredas from [GLDAS](https://ldas.gsfc.nasa.gov/gldas) data sources and return a CSV file.

#### List of parameters:

```
* gldas_dataset_id: DataCatalog dataset ID for GLDAS
* agg_function: Operation to be used for aggregation. Values can be ("sum", "average", "count")
* agg_time_period: Time period for aggregation. Values can be ("minute", "hour", "day", "month", "year")
* range_start_time: Start time to filter Resources for DataCatalog GLDAS Dataset (can also be "null" to leave this end open) name
* range_end_time: End time to filter Resources for DataCatalog GLDAS Dataset (can also be "null" to leave this end open)
* range_step_time: ISO 8601 duration string representing the step (or timedelta) to loop from range_start_time to range_end_time
* gldas_variable_name: GLDAS Standard Variable name for which aggregation is to be performed
* shapefile_dataset_id: DataCatalog Dataset ID for Shapefile with woredas
* crop_region_xmin: Target region bounding box xmin coordinate
* crop_region_ymin: Target region bounding box ymin coordinate
* crop_region_xmax: Target region bounding box xmax coordinate
* crop_region_ymax: Target region bounding box ymax coordinate
* crop_region_label: Target region label
* csv_output_file: Filename for output CSV
```
#### Sample files
* Configuration file: [Download](https://github.com/mintproject/MINT-Transformation/blob/master/examples/aggregation/average_monthly_precipitation_rate.yml). 