# Important Infile Format
Barcodes must be unique across all observations if nrowplot=1. 
* If every observation of the infile has a unique barcode use: nrowplot==1.  

Barcodes must be identical across adjacent rows in a plot if trial consists of multi-row plots (see table below).  
  

    > head(SampleInfile)  
       Loc Test Plot       Barcode                       Stock                Pedigree Entry Rep Range Row
    1 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT     1   1     4 255
    2 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT    NA   1     4 256


## _**ALL EXAMPLES ASSUME DEFAULT FOR ALL ARGUMENTS NOT SHOWN IN CODE EXAMPLE**_

## Ex.1) Single Row Plots
If the trial consists of single row plots a polygon will be created for each observation if each barcode is unique per observation.  

If nrowplots=1 results in an error below, the infile$Barcode are not unique across observations.

    Error in validObject(res) :   
      invalid class “SpatialPolygons” object: non-unique Polygons ID slot values

    
**Executable:**  

    #For this example, the plot number in the barcode was replaced with Range_Row
    SampleInfile$Barcode<-paste(SampleInfile$Loc,"-",SampleInfile$Test,"-",SampleInfile$Range,"_",SampleInfile$Row,sep="")

    plotshpcreate(A=c(746374.266,3382152.489), #Point A c(Easting_0.0,Northing_0.0)
                  B=c(746476.259,3382265.951), #Point B c(Easting_1.0,Northing_1.0)
                  infile=SampleInfile,
                  outfile="Ind_plots",
                  nrowplot=1)

![ind_plots](https://i.imgur.com/vxtRVHV.jpg)


## Ex.1) Retaining Adjacent Rows in a Plot as Single Polygons

If you have multi-row plots plotshpcreate can create individual .shp files for each row in a plot but subsetting barcodes. 
Barcode subsetting is numbered left to right by grid location of adjacent rows within a plot.    

nrowplot= # of adjacent rows in each plot (must be >1)
multirowind=T   

**Executable:**  

    plotshpcreate(A=c(746374.266,3382152.489), #Point A c(Easting_0.0,Northing_0.0)
                  B=c(746476.259,3382265.951), #Point B c(Easting_1.0,Northing_1.0)
                  infile=SampleInfile,
                  outfile="Ind_Multirow_plots",
                  nrowplot=2,
                  multirowind=T)

![Multi-row-ind](https://i.imgur.com/0oepDS7.jpg)

## Ex.1) Combining Multi-row Plots into a Single Polygon

If you have multi-row plots they can be combined by indicating:  

nrowplot= # of adjacent rows in each plot (must be >1)
multirowind=F   

Adjacent rows identified as the same Infile$Barcode within the infile will be combined to create a single polygon for each plot.

**Executable:**  

    plotshpcreate(A=c(746374.266,3382152.489), #Point A c(Easting_0.0,Northing_0.0)
                  B=c(746476.259,3382265.951), #Point B c(Easting_1.0,Northing_1.0)
                  infile=SampleInfile,
                  outfile="Ind_Multirow_plots",
                  nrowplot=2,
                  multirowind=F)

![Combine plot example](https://i.imgur.com/mOrezNn.jpg)