# Maritimes/Mar.datawrangling - Next Steps

April 27, 2018 - Mike McMahon (mike.mcmahon@dfo-mpo.gc.ca)

## Filtering Combined with Analyses

The script illustrates extracting and filtering data for the catches of American Plaice that took place from 2000 on within "mySpecialPolygon.shp", and provides us with the average speed of the tow and the average number of Plaice caught by year.  I don't know why you'd ever want to do this particular analytic, but the point is you can!

```R
get_data(db='rv', data.dir = "/some/folder")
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

## Spatial Filtering (Single Year)

As a more complex example, let's imagine you want to know where all of the sets were done each year, but are particularly interested in the "Haddock Box".   The example below first filters the data to the 2017 Summer Surveyand saves the results as "allsets".  It then clips it to a geographic area, and saves those remaining records as "catch".  Plotting "catch" and "allsets" together shows which sets occurred in the selected polygon.

```R
library(Mar.datawrangling)

#identify spatial data, and prepare it
clip.poly = "/home/mike/sf_Documents/GIS/PED/haddockBox.shp"
coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- rgdal::readOGR(dsn =coastline.poly, verbose = FALSE)
theClip <- rgdal::readOGR(dsn =clip.poly, verbose = FALSE)

#get the data and apply our desired filters
get_data('rv', data.dir = "/some/folder")
GSXTYPE = GSXTYPE[GSXTYPE$XTYPE == 1,]
GSMISSIONS = GSMISSIONS[GSMISSIONS$YEAR == 2017 & GSMISSIONS$SEASON == "SUMMER",]
self_filter()

#grab all of the sets prior to filtering just by the "clip.poly"
allsets = Mar.utils::df_to_sp(GSINF)

#filter the remaining data by the clip.poly, and grab the reduced dataset
GSINF = clip_by_poly(df=GSINF, clip.poly = clip.poly)
self_filter()
catch = Mar.utils::df_to_sp(df=GSINF)

#Plot our results 
sp::plot(main = "All Sets (2017); Manual", theCoastline, col='green')
sp::plot(allsets[!(allsets$SETNO %in% catch$SETNO),], col='blue', add=T)
sp::plot(theClip, add=T)
sp::plot(catch, col="red", add=T)
```
 ![Single Year Plot](images/nextsteps/plot1.png) 
 
## Filtering Combined with Analyses (Many Years)

That's great, but if we want to do a particular extraction repeatedly (e.g. for each year, for each species...), we can get fancy, and put things in a loop.

The following code does evrything that the code above does, but loops through it, generating a series of plots showing the locations of the survey sets inside the area each year.

```R
clip.poly = "/home/mike/sf_Documents/GIS/PED/haddockBox.shp"
coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- rgdal::readOGR(dsn =coastline.poly, verbose = FALSE)
theClip <- rgdal::readOGR(dsn =clip.poly, verbose = FALSE)

doByYear<-function(theyear)
  {
  get_data('rv', data.dir = "/some/folder")
  GSXTYPE <<- GSXTYPE[GSXTYPE$XTYPE == 1,]
  GSMISSIONS <<- GSMISSIONS[GSMISSIONS$YEAR == theyear & GSMISSIONS$SEASON == "SUMMER",]
  self_filter()
  allsets = Mar.utils::df_to_sp(GSINF)
  catch <<- Mar.utils::df_to_sp(clip_by_poly(df=GSINF, clip.poly = clip.poly))
  sp::plot(main = paste("Sets (",theyear,"); Function", sep=""), theCoastline, col='green')
  sp::plot(allsets[!(allsets$SETNO %in% catch$SETNO),], col='blue', add=T)
  sp::plot(theClip, add=T)
  sp::plot(catch, col="red", add=T)
}
years = c(2010:2013)
for (i in 1:length(years)) doByYear(years[i])
```
2010 |  2011 |  2012 |  2013   |
 ---|---|---|---|
 ![2010 Sets](images/nextsteps/2010sets.png)  | ![2011 Sets](images/nextsteps/2011sets.png)  | ![2012 Sets](images/nextsteps/2012sets.png)  | ![2013 Sets](images/nextsteps/2013sets.png)  |

For a final example, maybe we want to plot the relative catch weights of the 2017 Summer survey for 3 different species.  This is a bit more complex, but each step is relatively straighforward.

```R
coastline.poly = "/home/mike/sf_Documents/GIS/BaseData/Coastline/NAtlCoastline_clip.shp"
theCoastline <- rgdal::readOGR(dsn =coastline.poly, verbose = FALSE)

doBySpp<-function(theSpp)
  {
  get_data('rv', data.dir = data.dir)
  GSXTYPE <<- GSXTYPE[GSXTYPE$XTYPE == 1,]
  GSMISSIONS <<- GSMISSIONS[GSMISSIONS$YEAR == 2017 & GSMISSIONS$SEASON == "SUMMER",]
  GSSPECIES <<- GSSPECIES[GSSPECIES$CODE ==theSpp,]
  self_filter()
  
  #get the catch data onto the set locations and turn it into spatial data
  allCatch <- merge(GSINF, GSCAT, all.x=T)

  if (nrow(allCatch)==0)next
  allCatch <-  Mar.utils::df_to_sp(Mar.utils::df_qc_spatial(allCatch))
  
  #prepare for a simple interpolation
  x<-allCatch@data$LONGITUDE
  y<-allCatch@data$LATITUDE
  z<-allCatch@data$TOTWGT
  z[is.na(z)]<-0
  s=akima::interp(x,y,z, duplicate = "strip", nx=100, ny=100)
  
  #hideous hack to get the extent correct
  sp::plot(main = paste("2017 ", GSSPECIES$COMM[1], sep=""), theCoastline, col='white',border='white') 
  fields::image.plot(s, add=T)
  sp::plot(theCoastline, col='green', add=T)
}
spp = c(12,13,14)
for (i in 1:length(spp)) doBySpp(spp[i])
```
2017 White Hake |  2017 Red Hake |2017 Silver Hake |   
 ---|---|---|
 ![2017 White Hake](images/nextsteps/white.png)  | ![2017 Red Hake](images/nextsteps/red.png)  |![2017 Silver Hake](images/nextsteps/silver.png)  |
 
## Additional Information

* [Extracting/Loading Data](get_data.md)
* [Filtering Data](filtering.md)
* [Handy Tricks](HandyTricks.md)
* [Next Steps](NextSteps.md)
* [Under the Hood](UnderTheHood.md)
    