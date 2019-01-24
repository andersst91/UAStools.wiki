### Welcome to the UAStools wiki!

UAStools is a package developed to provide useful tools for working with remote sensing data set, specifically in reference to field-based, agriculture research plots. Currently, the plotshpcreate.R function is availible to construct a multi-polygon shapefile (.shp) of a  reasearch trial, with individual polygons defining specific research plot. 

## Installing UAStools: 
install.packages("devtools")  
library("devtools")  
devtools::install_github("andersst91/UAStools")  
library("UAStools")  

## Infile: 

The Infile for plotshpcreate.R requires four columns (Additional columns are permitted but wont be utilize):
*  [,3]  **Plot**         The number of each plot (numeric) 
*  [,4]  **Barcode**      A unique identifier for each plot (character)  
*  [,9]  **Range**        The range [also called row] number of each plot in the experimental grid (numeric)
*  [,10] **Row**          The row [also called column] number of each plot in the experimental grid (numeric)

It is recommend have repeated Barcodes and Plot numbers if there are multi-row plots (mrowplot>1) as the plotshpcreatre function accounts for this redundancy within the function.  


    > head(SampleInfile)  
       Loc Test Plot       Barcode                       Stock                Pedigree Entry Rep Range Row
    1 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT     1   1     4 255
    2 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT    NA   1     4 256
    3 CS17 G2FE    2 CS17-G2FE-002 16.2.19716.04555.0000000.m1            2369/LH123HT    NA   1     4 257
    4 CS17 G2FE    2 CS17-G2FE-002 16.2.19716.04555.0000000.m1            2369/LH123HT    NA   1     4 258
    5 CS17 G2FE    3 CS17-G2FE-003    16.2.19716.04052.0000000 NILASQ4G31I06S2/LH123HT    NA   1     4 259
    6 CS17 G2FE    3 CS17-G2FE-003    16.2.19716.04052.0000000 NILASQ4G31I06S2/LH123HT    NA   1     4 260 


## AB Line: 
* **Plotshpcreate was developed for UTM coordinates. Please convert to UTM before attempting to use plotshpcreate.**  
* Plotshpcreate builds plot polygons based on the A point as a reference and utilized the plot locations in the rectangular grid (Range, Row) of the experimental design to calculate the appropriate geo-locations for the polygon corners.  
* The location of the "A" is specific, and must lie at the bottom left corner of the first plot.  More specifically, within the middle of the preceding alley and in the middle of the inter row space to the left of of the first plot (Figure 1).  
* The B point is less specific, but should be place in the same inter-row space to accuractely capture the angle (i.e. deviation from South/North orientation) of the field (Figure 2).   

### **Figure 1.** Example of proper coordinates of the A point.
!["A" point example](https://i.imgur.com/2gW7ZVS.jpg)

### **Figure 2.** Example of AB line.
![AB line example](https://i.imgur.com/ARvm1uf.jpg)