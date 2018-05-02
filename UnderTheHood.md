# Maritimes/Mar.datawrangling - Under The Hood

April 27, 2018 - Mike McMahon (mike.mcmahon@dfo-mpo.gc.ca)

## Internal Functions

### `data_tweaks()` 

You will probably never call this function directly.  This function is the place to put operations that are not global in scope, but should only be performed on particular tables from a particular database.  Unless run manually, these functions are only run following the extraction of data.  They tend to be used for general housekeeping operations (e.g. formatting dates or coordinates to better work with the package), or so they can do analyses that make informative information always available (e.g. calculate distance between positions, add columns with the catch amounts of sought species next to the amounts of the actual caught species). Other useful fields can be calculated for each dataset here once, rather than doing conversions each time a particular dataset is loaded.

### `load_datasources()`

When the package is loaded (i.e. `library(Mar.datawrangling)` or `require(Mar.datawrangling)`), this function runs, creating an object called `ds_all`. This object contains all of the information related to the different datasources.  When new databases are added, new filters are required, or relationships between data tables are necessary, this is where those changes should be made.  This is a configuration file that holds all of the information about all of the different known datasources.  When new datasources are added, they get an entry in this file.  Specifically, this file contains information about:

* datasource names
* datasource schemas
* the tables required by the package
* table_cat - the primary level of information for each db (not necessarily catch level)
* table_det - extended details about the primary table
* table_pos - the table holding positional information
* field_drops - identifies housekeeping fields that will be excluded from summarized data (e.g. "OWNER_GROUP") 
* field default (not used)
* field_private (not used)
* table_err_roracle - some records in the ISDB have weird characters in them, and the presence of these characters causes an error in roracle that prevents them from being extracted at all.  By identifying them, we can skip these records (n=2) during extraction.  These records are still extracted if you use rodbc.
* joins - this stores all of the table relationships within a given db
* filters - this determines the filters that are available for each db

## Additional Information

* [Extracting/Loading Data](get_data.md)
* [Filtering Data](filtering.md)
* [Handy Tricks](HandyTricks.md)
* [Next Steps](NextSteps.md)
* [Under the Hood](UnderTheHood.md)
    