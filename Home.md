# Mar.datawrangling

Nov 8, 2017 - Mike McMahon (mike.mcmahon@dfo-mpo.gc.ca)

This is an R-package containing tools for extracting data from the Maritimes fisheries science databases.  Most functions are specific to these databases, and will not be useful to anyone without the appropriate permissions. 

The purpose of this package is to:

  1. enable authorized users to extract the data they need for local use; 
  2. faciliate the generation of meaningful datasets from the observer database without forcing a knowledge of SQL;
  3. faciliate the combination of extracted data into a single entity that is easy to work with (e.g. R, excel, ArcGIS).

## Installing this package
In R, you first need to install the devtools package, then you can install this package directly from github.  In practice, this looks like:
```R
> require(devtools)
> install_github('Maritimes/Mar.datawrangling')
Downloading GitHub repo Maritimes/Mar.datawrangling@master
from URL https://api.github.com/repos/Maritimes/Mar.datawrangling/zipball/master
Installing Mar.datawrangling
....
Reloading installed Mar.datawrangling
> 
```
That's it!
Don't forget to `require(Mar.datawrangling)` to use it.

## Working with this package
Please note that this package itself does not include any data, but only facilitates extraction for authorized users. 

### Function Families
There are 3 general families of functions, and these are described below.
  
#### [general_use](general_use)
These can be used by anyone working with data - they are not specific to the DFO data that this package can extract

#### [DFO-specific Functions (dfo_extractions)](dfo_extractions)
These are designed to work specifically with the DFO datasets that can be extracted using this tool.  Without access to thes underlying data, these will not be useful to you (unless you're learning how to code badly)

#### [internal](dfo_extractions#internal) 
These are used internally by the "dfo_extractions" functions.  There are very few good reasons to run these directly

### Available Data
At present, this package works with the following Maritimes databases:

Name | parameter | Abstract
---|---|------------------------------------------------------------------------
Groundfish/RV/Ecosystem Surveys | `db='rv'` | Bottom Trawl Surveys conducted in shore waters off south west Nova Scotia
Pre 70s Groundfish/RV/Ecosystem Surveys | `db='rvp70'` | Bottom Trawl Surveys conducted in shore waters off south west Nova Scotia conducted prior to 1970
Industry Surveys Database | `db='isdb'` | DFO at-sea fish catch observations from commercial fishing vessels operating in the North West Atlantic. 
Cape Chidley | `db='chid'` | Exploratory fishing surveys of the benthic fish fauna at 900-1800m.
Redfish | `db='redfish'` | A survey using stratified random design with day/night replication targeting deep sea redfish 
MARFIS | `db='marfis'` | A Policy and Economics Branch database that houses information on the fisheries \n\tof the Scotia-Fundy region, including data related to catch and effort. 
COMLAND (1967-1985) | `db='comland67'` | Commercial Landings (1967-1985) - like MARFIS, but earlier.
COMLAND (1986-2001) | `db='comland86'` | Commercial Landings (1986-2001) - like MARFIS, but earlier.  This is separated from the 1967 - 1985 COMLAND data due to differences in the code tables.


### GUIs too gooey?
Some people love to be able to select options from lists, while others hate any attempt at a GUI ("Graphical User Interface").  Which side of this argument you're on is often determined by your level of familiarity with the data and its structure.

#### Pro-GUI
For folks who don't know R, are doing one-off extractions, or just like GUIs, one is generally available.  For example, just typing `giddyup()` will bring up the first box below, and the user will be walked through the sequential steps of:

  1. selecting a datasource, 
  2. downloading the data (if necessary, and if permissions allow), and 
  3. filtering that data.  

`giddyup()`

![giddyup()](images/gui1.PNG)

If you want to get fancy, you can type something like `giddyup(db='chid')` to fast-track the data selection and loading, and jump right into filtering the data.

![giddyup()](images/gui2.PNG)

A bonus for working with the GUI is that since filtering occurs between each selection, you should never be able to choose options for which no data exists. The downside is that the filtering can be slow with huge datasets.

#### Anti-GUI
A good reason for not liking GUIs is that they interfere with embedding code in scripts.  For this reason, everything that can be done with the GUI can also be done without it, providing you are familiar enough with the data to do it properly.  For example, you might want to create a script that loops through a bunch of species or strata or something, and process data in bulk.  Pointing and clicking to accomplish this would be infuriating for this.

The script below extracts data, filters it for only the catches of American Plaice, that took place from 2000 on within "mySpecialPolygon.shp", and provides us with the average speed of the tow and the average number of Plaice caught by year.  I don't know why you'd ever want to do this particular analytic, but the point is you can!

```R
get_data(db='rv', force.extract = T, 
    fn.oracle.username="your.username", 
    fn.oracle.password = "your.password", 
    fn.oracle.dsn = "yourdsn")
clip_by_poly(db='rv', clip.poly = "C:\GIS\mySpecialPolygon.shp")
GSMISSIONS=GSMISSIONS[GSMISSIONS$YEAR>=2000,]
GSSPECIES=GSSPECIES[GSSPECIES$CODE == 40,]
self_filter()
my_df=summarize_catches()
aggregate(cbind(TOTNO, SPEED)~YEAR, my_df, FUN = mean)
aggregate(cbind(TOTNO, SPEED)~YEAR, my_df, FUN = mean)
   YEAR     TOTNO    SPEED
1  2000  9.947368 3.526316
2  2001  8.500000 3.597500
3  2002 13.217391 3.527826
4  2003 11.000000 3.490000
5  2004  6.750000 3.566667
6  2005 25.717647 3.287882
7  2006  8.931034 3.512759
...
>
```
A bonus for working without the GUI is that the data only goes through the filtering process once, so it is faster.  The downside is that you can easily end up with options that provide no data.
