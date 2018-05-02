# Maritimes/Mar.datawrangling

April 27, 2018 - Mike McMahon (mike.mcmahon@dfo-mpo.gc.ca)

This is an R-package containing tools for extracting data from the Maritimes fisheries science databases.  
*These functions are specific to these databases, and will not be useful to anyone without the appropriate permissions.* 

The purpose of this package is to:

  1. enable authorized users to extract the data they need for local use; 
  2. faciliate the generation of meaningful datasets from the observer database without forcing a knowledge of SQL;
  3. faciliate the combination of extracted data into a single entity that is easy to work with (e.g. R, excel, ArcGIS).

## Approach
* Generic enough to allow for multiple data sources (e.g. groundfish, marfissci, observer databases, etc)
* GUI available if desired, but not necessary (can still embed components in scripts)
* R package (like you'd install from CRAN)
    + includes documentation
    + brings in required packages
    + no configuration necessary

## How it Works
*  Connects to Oracle, and extracts data locally (only if necessary)
    + local copies of data load faster; 
    + allows people to work from home

* Configuration file contains all of the information about the various data sources, e.g.
    + what tables exist, 
    + how they are linked (primary/foreign relationships), 
    + fields that might be good to allow filtering on...
* If using the GUI, a series of popups allow you to filter the data
* Following the application of filters, a series of merges are done within the data to drop all records that no longer apply.	

## Available Data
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
Stomach Database | `db='stomach'` | Stomach Contents Database
Atlantic Salmon Enumeration Facility Database | `db='asef'` | Tagged salmon records at fishways

## Using the Application

### Installation
In R, you first need to install the devtools package, then you can install this package directly from github.  In practice, this looks like:

```R
library(devtools)
install_github('Maritimes/Mar.datawrangling')

Downloading GitHub repo Maritimes/Mar.datawrangling@master
from URL https://api.github.com/repos/Maritimes/Mar.datawrangling/zipball/master
Installing Mar.datawrangling
....
Reloading installed Mar.datawrangling
> 
```
(If you don't already have it, this package will also install the more general-purpose [Maritimes/Mar.utils package](https://github.com/Maritimes/Mar.utils/wiki/home).)

That's it!
Don't forget to `library(Mar.datawrangling)` to use it.

### First Run

```R
library(Mar.datawrangling)
# Select the datasource you want and
# choose where you want the data stored
get_data('rv', data.dir ="path/to/where/you/want/your/data") 
```
You will now be prompted for your oracle credentials
Assuming you have them, you'll see something like...

```R
Looked in '/some/folder' for required *.rdata files, but you are missing the following:
[1] "RV.GSCAT"      "RV.GSDET"      "RV.GSINF"      "RV.GSMISSIONS" "RV.GSSPECIES"  "RV.GSSTRATUM"  "RV.GSXTYPE"   

Press E to extract all the data, or any other key to cancel: 
```
Assuming the directory stated above is an appropriate place, you would type "E" to extract the data.

#### Permissions

Only after you've elected to extract the data does the package verify that you are actually allowed to view the data you indicated.
```R
Successfully connected to Oracle via RODBC

Verifying access to RV.FGP_TOWS_NW2 ... success
Verifying access to RV.GSCAT ... success
Verifying access to RV.GSDET ... success
Verifying access to RV.GSINF ... success
Verifying access to RV.GSMISSIONS ... success
Verifying access to RV.GSSPECIES ... success
Verifying access to RV.GSSTRATUM ... success
Verifying access to RV.GSXTYPE ... success
...
```
If *any* of these checks say "failed", instead of "success", you will not be able to do the extractions.  Please check with Mike.McMahon@dfo-mpo.gc.ca to see if you can get permissions to the problematic Oracle objects.

#### Subsequent Runs

Once you've done a successful extraction, you can always load the data using the same command,  `get_data()`.  This includes cases where you've applied a filter incorrectly and want to restore the data in the environment back to its virgin state.  If you feel the data is out of date and need updating, you can do `get_data(force.extract = T)`.

```R
Loading data...

Loaded RV.GSCAT...  (Data modified 45 days ago.)
Loaded RV.GSINF...  (Data modified 45 days ago.)
Loaded RV.GSDET...  (Data modified 45 days ago.)
Loaded RV.GSMISSIONS...  (Data modified 45 days ago.)
Loaded RV.GSSTRATUM...  (Data modified 45 days ago.)
Loaded RV.GSXTYPE...  (Data modified 45 days ago.)
Loaded RV.GSSPECIES...  (Data modified 45 days ago.)
Loaded RV.FGP_TOWS_NW2...  (Data modified 45 days ago.)

5 seconds to load...
```
### GUI vs scripting 
Some people love to be able to select options from lists, while others hate any attempt at a GUI ("Graphical User Interface").  Which side of this argument you're on is often determined by your level of familiarity with the data and its structure.

#### GUI
For folks who don't know R, are doing one-off extractions, or just like GUIs, one is generally available.  For example, just typing `get_data()` will list all of the available datasets, and download the one selected (assuming you are inside the network with appropriate permissions).

If you already know what you want, you can type something like `get_data(db='chid')` to load the data immediately and jump right into filtering the data.

```R
#the following command will load a prompt that will list all of the available data and start a download
get_data()

#if you've already downloaded data, you should probably add the data.dir so that new downloaded data will go to the same place
get_data(data.dir = "/wherever/your/data/is")

#to start filtering the data via a GUI, do this:
data_filter()
```

The `data_filter()` function will lead you through a series of popups you can use to filter the data.  Each time you pick one, it will be applied immediately.  For example, if you select that you want data for haddock, then every record that can't be linked to a haddock catch will be discarded.  The convenience of having the data constantly filtered is tempered by the slowness of the application.  When the databases have millions of records, this process can be very slow.

A bonus for working with the GUI is that since filtering occurs between each selection, you should never be able to choose options for which no data exists. The downside is that the filtering can be slow with huge datasets.

#### Working with the Data (script)

A good reason for not liking GUIs is that they interfere with embedding code in scripts.  For this reason, everything that can be done with the GUI can also be done without it, providing you are familiar enough with the data to do it properly.  Filtering data is simply a matter of overwriting the existing data objects with subsetted versions, and then running `self_filter()` when you're done.  For example, you might want to create a script that loops through a bunch of species or strata or something, and process data in bulk.  Pointing and clicking to accomplish this would be infuriating for this  .A bonus for working without the GUI is that the data only goes through the filtering process once, so it is faster.  The downside is that you can easily end up with options that provide no data.

`self_filter()` is the part of the application that uses the known relationships between the objects and gets rid of those that you've filtered away.  It's a bit of a slow process, and when you run the GUI, `self_filter()` is applied after each selection.  If you know exactly wat you want, you can do all of your subsetting at once, and then just run the `self_filter()` at the end.  This is significantly faster, but does make it possible to filter away all of your data.

Following is an example of what you might include in a script to extract all of the
Cod data for the Summer 2017 survey.

```R
library(Mar.datawrangling)
get_data('rv')
GSSPECIES = GSSPECIES[GSSPECIES$CODE ==10,]
GSMISSIONS = GSMISSIONS[GSMISSIONS$YEAR == 2017 & GSMISSIONS$SEASON == 'SUMMER',]
self_filter()

```
The script illustrates extracting and filtering data for the catches of American Plaice that took place from 2000 on within "mySpecialPolygon.shp", and provides us with the average speed of the tow and the average number of Plaice caught by year.  I don't know why you'd ever want to do this particular analytic, but the point is you can!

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
As a more complex example, let's imagine you want to know where all of the sets were done each year, but are particularly interested in the "Haddock Box".  Without going into the spatial component of what it happening too  much, you might do:

```R
library(Mar.datawrangling)

#identify spatial data, and prepare it
clip.poly = "/home/mike/sf_Documents/GIS/PED/haddockBox.shp"
coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- readOGR(dsn =coastline.poly, verbose = FALSE)
theClip <- readOGR(dsn =clip.poly, verbose = FALSE)

#get the data and apply our desired filters
get_data('rv')
GSXTYPE = GSXTYPE[GSXTYPE$XTYPE == 1,]
GSMISSIONS = GSMISSIONS[GSMISSIONS$YEAR == 2017 & GSMISSIONS$SEASON == "SUMMER",]
self_filter()

#grab all of the sets prior to filtering just by the "clip.poly"
allsets = df_to_sp(GSINF)

#filter the remaining data by the clip.poly, and grab the reduced dataset
GSINF = clip_by_poly(df=GSINF, clip.poly = clip.poly)
self_filter()
catch = df_to_sp(clip_by_poly(df=GSINF, clip.poly = clip.poly))

#Plot our results 
plot(main = "All Sets (2017); Manual", theCoastline, col='green')
plot(allsets[!(allsets$SETNO %in% catch$SETNO),], col='blue', add=T)
plot(theClip, add=T)
plot(catch, col="red", add=T)
```

That's great, but if we want to do a particular extraction repeatedly (e.g. for each year, for each species...), we can get fancy, and put things in a loop.

```R
setwd("/home/mike")
library(Mar.datawrangling)
library(rgdal)

clip.poly = "/home/mike/sf_Documents/GIS/PED/haddockBox.shp"
coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- readOGR(dsn =coastline.poly, verbose = FALSE)
theClip <- readOGR(dsn =clip.poly, verbose = FALSE)

doByYear<-function(theyear)
  {
  get_data('rv')
  GSXTYPE <<- GSXTYPE[GSXTYPE$XTYPE == 1,]
  GSMISSIONS <<- GSMISSIONS[GSMISSIONS$YEAR == theyear & GSMISSIONS$SEASON == "SUMMER",]
  self_filter()
  allsets = df_to_sp(GSINF)
  catch <<- df_to_sp(clip_by_poly(df=GSINF, clip.poly = clip.poly))
  plot(main = paste("Sets (",theyear,"); Function", sep=""), theCoastline, col='green')
  plot(allsets[!(allsets$SETNO %in% catch$SETNO),], col='blue', add=T)
  plot(theClip, add=T)
  plot(catch, col="red", add=T)
}
years = c(2014:2017)
for (i in 1:length(years)) doByYear(years[i])
```
For a final example, maybe we want to plot the relative catch weights of the 2017 Summer survey for 3 different species.  This is a bit more complex, but each step is relatively straighforward.

```R
setwd("/home/mike")
library(Mar.datawrangling)
library(rgdal)
library(fields)
library(akima)

coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- readOGR(dsn =coastline.poly, verbose = FALSE)

doBySpp<-function(theSpp)
  {
  get_data('rv')
  GSXTYPE <<- GSXTYPE[GSXTYPE$XTYPE == 1,]
  GSMISSIONS <<- GSMISSIONS[GSMISSIONS$YEAR == 2017 & GSMISSIONS$SEASON == "SUMMER",]
  GSSPECIES <<- GSSPECIES[GSSPECIES$COMM ==theSpp,]
  self_filter()
  
  #get the catch data onto the set locations and turn it into spatial data
  allCatch <- merge(GSINF, GSCAT, all.x=T)
  allCatch <-  df_to_sp(df_qc_spatial(allCatch))
  
  #prepare for a simple interpolation
  x<-allCatch@data$LONGITUDE
  y<-allCatch@data$LATITUDE
  z<-allCatch@data$TOTWGT
  z[is.na(z)]<-0
  s=interp(x,y,z, duplicate = "strip")
  
  #hideous hack to get the extent correct
  plot(main = paste("2017 ", theSpp, sep=""), theCoastline, col='white',border='white') 
  image.plot(s, add=T)
  plot(theCoastline, col='green', add=T)
}
spp = c("GULF STREAM FLOUNDER","REDFISH UNSEPARATED","HALIBUT(ATLANTIC)")
for (i in 1:length(spp)) doBySpp(spp[i])
```
