The required standard output format can be seen here: https://github.com/JRowanJordan/CalvingMIP/wiki/Experiment-4  

For exp4, the simulation time is 1000 years, and we need to include yearly eight line profiles (Time1) and 100 yearly 2d snapshot results (Tim100) in NetCDF output file.  I still have some issues as follows:

1. As for the 100 yearly snapshot:  
(1) I changed the variable names of ismip6 .xml files to the exp4 required variable output names  
(h-->lithk, sftgif-->iarea, sftgrf-->iareagr, sftflf-->iareafl, tendlifmassbf-->tendlicalvf)..  
(2) I modified the start data and time unit (second-->year), and deleted some irrelevant variables  
(3) However, I don't know how to caculate area of the four quadrants (iareatotalNW/iareatotalNE/iareatotalSW/iareatotalSE)
  

2. The most importantly, How can we export the eight profiles every year every 10 km along the eight experimental profiles of the Thule domain into .nc file?   We only have their coordinates.