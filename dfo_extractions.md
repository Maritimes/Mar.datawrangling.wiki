# DFO-specific Functions

The primary purpose of this package is to facilitate access and filtering of a number of Maritimes databases.  As such, it assumes you're within the network and have a valid username and password.  If you don't meet these requirements, you can still use the [General Use Functions](general_use).

## Core Functions

The heavy lifters for this application are:

    1. get_data()
    2. data_filter() (only for GUIs)
    3. self_filter()
    4. summarize_data()
    
### get_data()
If you've never extracted the data (or have your working directory set incorrectly), running `get_data()` will result in something like:
```R
get_data('rv')
Looked in '/home/mike/git/Maritimes/Mar.datawrangling/data' for required *.rdata files, but you are missing the following:
[1] "RV.GSCAT"      "RV.GSDET"      "RV.GSINF"      "RV.GSMISSIONS" "RV.GSSPECIES"  "RV.GSSTRATUM"  "RV.GSXTYPE"   

Press E to extract all the data, or any other key to cancel: 
```
If you choose to extract the data, it will quickly verify that you have permission on the tables you selected.  If you don't have permission for all, execution will halt, and inform you of which tables you need to request access to.  Otherwise, it will procees to do the extraction (and then load the extracted data).

If you already have the data, you'll see this instead:
```R
> get_data('rv')

Loading data...

Loaded RV.GSCAT... 
Loaded RV.GSINF... 
Loaded RV.GSDET... 
Loaded RV.GSMISSIONS... 
Loaded RV.GSSTRATUM... 
Loaded RV.GSXTYPE... 
Loaded RV.GSSPECIES... 

2 seconds to load...
```
#### Extraction options - RODBC or ROracle?

Two different packages might come to mind when extracting data from Oracle using R - RODBC and ROracle.  RODBC seems to be much more common, but extractions using ROracle are about 5x faster.  For this reason, this package can use either.  RODBC is used by default, but the parameter `use.pkg = 'roracle'` allows the user to use ROracle instead.

For RODBC to work, please install the "MAR BIO ODBC Configuration" application from the DFO Application Catalogue.  It will say that installation failed, but it generally works anyways.  Please ensure that you are set to use 32-bit R, or you'll see a message that says something about an "architecture mismatch".  You can get RODBC working with 64-bit R, but that's beyond the scope of this document.

### data_filter() <a name='data_filter'></a>
(If you hate GUIs, you don't need to use this function -- see [self_filter](#self_filter) )

Once the data is extracted via get_data(), you can filter it with `data_filter()`.  This function results in a GUI that presents the user with a series of select boxes through which the user can filter the loaded data.  While the function doesn't return anything itself, the data that remains in the global environment will have been altered by the user's selections.  Since the format of the data is almost identical to what is present in the source database, many legacy SQL queries should still work via the sqldf package.  

Following is an illustration of how the act of filtering might appear (though available options will change depending on your other selections, especially the value of `db`).

initial filters | choosing a survey type | choosing a season | done?
---|---|---|---
  ![Filter List](images/filt1.png) | ![Survey Types](images/filt4.png) | ![Mission Season](images/filt6.png) | ![All Done](images/filt7.png)

Maybe at this point we realize that we still wanted to filter by the species caught - notice that all filters are available again below - we're applying new filters on top of already-filtered data.  What you might not notice is that the data available in the filters has been limited to only data for which values exist (e.g. Blue whales won't be available in the species list if no blue whales were ever caught).

 apply another filter |  choosing a species 
 ---|---
 ![Species Caught](images/filt_2_1.png)  | ![Species Caught](images/filt_2_2sm.png) 
  
 Here's what our data looks like now - notice that there is just one record for GSXTYPE, one record for GSMISSIONS (we chose 2016, and summer) and 3 records for GSSPECIES.  GSINF, GSCAT and GSDET have all been filtered to match our selections.  

  ![Results](images/filt_2res.png) | 

***So filter-y!*** 

If at any point you need to return the filtered data to its original, unfiltered state, run `get_data()`, and the filtered data will be replaced with the original versions that you extracted.

### self_filter() <a name='self_filter'></a>
If you use the GUI, you probably won't need to manually touch `self_filter()`.  If you do your own subsetting of the data, you'll need it.  This function is aware of all of the relationships that exist between the tables of your datasource.  `self_filter()` is what allows you to filter all of the other tables appropriately when you alter the data.  For example, if you limit the species table to a single species, running `self_filter()` is what's going to get rid of catch records that didn't catch that species, detail records for other species, sets that didn't catch that species, and even missions where that species was never seen.  `self_filter()` gets run automatically when you use `data_filter()`, but if you manually subset the data, you need to run it yourself in order to make sure all of the other tables are in sync with your subsets.

```R
GSMISSIONS=GSMISSIONS[GSMISSIONS$YEAR>=2000,]
GSSPECIES=GSSPECIES[GSSPECIES$CODE == 40,]
self_filter()
```

### summarize_data() & save_data()<a name='s_data'></a>
These functions are similar in that they both take the data you have available, and flatten it into a single object.  `summarize_data()` turns it into a big dataframe, and save_data() does the same thing, but save the output onto your desktop as a csv, shapefile or rds file (or all three).

## Behind the Scenes  functions (aka "internal)<a name='internal'></a>

These functions are critical, but there's no good reason to run them individually unless you're fixing all of my bugs for me.

    1. data_tweaks() 
    2. load_datasources()

### data_tweaks()
This function is the place to put operations that are not global in scope, but should only be performed on particular tables from a particular database.  Unless run nmanually, these functions are only run following the extraction of data.  They tend to be used for general housekeeping operations (e.g. formatting dates or coordinates to better work with the package), or so they can do analyses that make informative information always available (e.g. calculate distance between positions, add columns with the catch amounts of sought species next to the amounts of the actual caught species).

### load_datasources()
This function gets loaded when the package loads, and it populates an object called `ds_all` contains all of the information related to the different datasources.  When new databases are added, new filters are required, or relationships between data tables are necessary, this is where those changes should be made. 
