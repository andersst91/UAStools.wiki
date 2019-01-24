# Combining Multi-row Plots into a Single Polygon

If you have multi-row plots they can be combined by indicating:  
Note: Barcodes must be identical for adjacent rows for combining purposed.

    > head(SampleInfile)  
       Loc Test Plot       Barcode                       Stock                Pedigree Entry Rep Range Row
    1 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT     1   1     4 255
    2 CS17 G2FE    1 CS17-G2FE-001    16.2.19716.04067.0000000 NILASQ4G31I11S3/LH123HT    NA   1     4 256
 

nrowplot>1  
multirowind=F   



Adacent rows identified as the same Infile$Barcode within the infile will be combined to create a single polygon for each plot.

    plotshpcreate(A=c(746374.266,3382152.489), #Point A c(Easting_0.0,Northing_0.0)
                  B=c(746476.259,3382265.951), #Point B c(Easting_1.0,Northing_1.0)
                  infile=SampleInfile,
                  outfile="Ind_Multirow_plots",
                  nrowplot=2,
                  multirowind=F)
