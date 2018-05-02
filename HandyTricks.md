# Maritimes/Mar.datawrangling - Handy Tricks

April 27, 2018 - Mike McMahon (mike.mcmahon@dfo-mpo.gc.ca)

## Generally Useful Functions

### Flatten data - `summarize_data()`

Sometimes it's handy to roll up your data into a single file.  The `summarize_data()` function does this by joining together all  of the tables loaded by Mar.datawrangling.  The end result will have many columns (sometimes more than 70!).  It's clunky to work with, but ideal for having everything in one place.

### Save data as a shapefile - `save_data()`

The `save_data()` function allows you to quickly and easily make a csv and/or a shapefile of your data.

### Subset data to a geographic area - `clip_by_poly()`

This function takes either a db identifier or a dataframe and a polygon (i.e. a shapefile), and clips the data to the extent of the polygon. The polygon can be buffered as required to select nearby data as well.

The script illustrates extracting and filtering data for the catches of American Plaice that took place from 2000 on within "mySpecialPolygon.shp".

```R
get_data(db='rv', force.extract = T, 
    fn.oracle.username="your.username", 
    fn.oracle.password = "your.password", 
    fn.oracle.dsn = "yourdsn")
clip_by_poly(db='rv', clip.poly = "C:\GIS\mySpecialPolygon.shp")
GSMISSIONS=GSMISSIONS[GSMISSIONS$YEAR>=2000,]
GSSPECIES=GSSPECIES[GSSPECIES$CODE == 40,]
self_filter()
```

### Extract additional tables - `get_data_custom()`

Sometimes your needs are quite specific, and you know that a table exists that the package doesn't extract.  In this case you can use this function to extract other tables from the same schema.  In the example below, we are extracting GSWARPOUT and GSBOTTOMHYD, neither of which is included by default.
```R
get_data_custom(db='rv', data.dir = data.dir, tables = c("GSWARPOUT","GSBOTTOMHYD") )

```
*Note that any tables extracted in this way are NOT filtered by `data_filter()` or `self_filter()`.*

### Get Useful ISDB Fields - `get_isdbTripSet()`

This oddly-specific function takes a vector of FISHSET_IDs, and returns the corresponding trip and set number.  FISHSET_ID is a common identifier for the ISDB data, but it is not often used when describing the sets themselves.

```R
> get_isdbTripSet(FS_ID=head(ISSETPROFILE_WIDE$FISHSET_ID), data.dir)
  FISHSET_ID   TRIP_ID      TRIP SET_NO
1  100284730 100099999 MM16-JB09      1
2  100284731 100099999 MM16-JB09      2
3  100284732 100099999 MM16-JB09      3
4  100284733 100099977 MM16-JB04      1
5  100284734 100099977 MM16-JB04      2
6  100284735 100099977 MM16-JB04      3
```

### Clean the Environment - `cleanup()`

This simply allows you to quickly clean up the global environment by removing everything matching either a db identifier or a wildcard


### Find Orphaned Records - `qc_findorphans()`

This function facilitates QC'ing the data.  The Mar.datawrangling package has awareness of the relationships between the tables so that it can return relevant data.  Using this awareness, we can also capture the records that do NOT relate to other tables.  For example, we might want to find records that report catches for non-existant sets, or sets that occurred in missions we have no record of.

Not all orphans are bad, or unexected, though.  For example, this check will find that many records in the species table of the RV survey have never actually been caught.  This is because the species table is a lookup table - we have not caught all of the species that we could possibly encounter, but that doesn't mean that having such exotic species available in the list is wrong.

### [Next Step: Under the Hood](UnderTheHood.md)