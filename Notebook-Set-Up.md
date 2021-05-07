**Downloading/Installation**
** You only need to do these steps once to download it, if you already have the code downloaded along with the conda environment, go to step 2 **

Internet Required

1. Download repository from GitHub

2. Open terminal (command line prompt) 

_Ubuntu terminal for Windows/Azure_

3. Follow instructions on “Installation” in the readme and install packages

[[images/readme.png]]

**Setting up the Notebook**
4. Start conda environment

_conda activate gis_

5. Open Jupyter Notebook

* Go in the folder where “biomass-mangrove” installed
_cd full_path/biomass-mangrove_

* For azure: _cd /mnt/f/biomass-mangrove_

* To double check if you’re the right file, you can type run “ls” and you should see the correct folders 

_jupyter notebook_

* For Azure: use _jupyter notebook --allow-root --no-browser --port=8889_

* copy/paste one of the links that begin with “http://” into Google Chrome to open Jupyter Notebook (ctrl+shift+c to copy)

[[images/azure.png]]


6. Once in Jupyter Notebook, go to the “est_biomass” folder

[[images/notebook.png]]

7. Open “calculate_biomass_cleaned.ipynb”

8. Select the “gis” kernel

[[images/kernel.png]]

9. Run through each cell block (shift+enter or ctrl+enter)

10. Enter input file paths

* DEM raster (tide calibrated)
* Mangrove/nonmangrove shapefile
* Desired output path for biomass raster 

11. Run final cell to implement script

12. Put the final layer into QGIS to make sure it ran correctly 





