# Using "Reassign LAS Classification From Vegetation Height"

This tool is meant to allow users to reclassify a LAS file that was height filtered using the BCAL Lidar Tools.

## Usage:  
  * Select the input file(s).  
  * Enter the ground threshold below which points will be classified as ground (Classification 2)
  * Enter the canopy threshold above which points will be classified as unclassified (Classification 1)
  * Select the output directory. The output files will be saved in the new directory with the same name as the input files.

## Notes:  
  * This tool requires data that files are in the LAS format.  
  * This tool requires data to be previously height filtered using the BCAL height filtering tool or the Assign Vegetation Height tool.
