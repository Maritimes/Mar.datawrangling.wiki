# General Use Functions

While most functions of this package are specific to the DFO databases, several functions are flexible enough to be useful for other things.

Function Name | Description
---|----------------------------------------------------------------------------
aggregator() | This function takes a dataframe and the number of minutes to aggregate by, and returns the mean, count and sum for specified fields 
. | ![Agg_before](images/Agg_before.png)  ![Agg_After](images/Agg_after.png)
cleanup() | This simply allows you to quickly clean up the global environment by removing everything matching either a db identifier or a wildcard
clip_by_poly() |  This function takes either a db identifier or a dataframe and a polygon (i.e. a shapefile), and clips the data to the extent of the polygon.  The polygon can be buffered as required to select nearby data as well.
df_qc_spatial() | This function identifies points that aren't in the northern hemisphere (i.e. LAT between 0 and 90) and aren't in the western hemisphere (i.e. LON between 0 and 180).  By default, it returns the "good" points, but the "return.bad" flag allows it to return only the "bad" points. 
df_to_sp() | This function takes a dataframe with coordinates and converts in to a spatialpointsdataframe. 
prepare_shape_fields() | Shapefiles are limited in the naming conventions of the fields - they can only be 10 characters, and must be devoid of special characters that are allowed in R. This function attempts to ensure that the shortened names that result from calls to writeOGR() can still be understood and are not simply truncated.
save_data() |  This function takes either a dataframe or all of the data you've filtered, and rolls it up into a csv, shapefile or rds file (or all three!) for continued analysis
