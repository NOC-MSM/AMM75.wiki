# Create the coordinates file
1. Use the AMM15 coordinates file to create a coarsened version, i.e. 1.5 km --> 7.5 km
See PROCESSING_CODE/DOMAIN_CFG/coarsen_amm15_coordinates.ipynb

2. Now use the AMM15 bathymetry to crease a coarsened bathymetry
See PROCESSING_CODE/Coarsen_bathy.ipynb 
This notebook does not get you all the way. I manually smoothed sections of coastline, removed isolated wet points and opened up the channels to the Baltic.

3. Correct a few bugs
See PROCESSING_CODE/touch_up_amm75_domain_files.ipynb

