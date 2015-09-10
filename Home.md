![SPG_logo](https://raw.githubusercontent.com/wiki/mtop/speciesgeocoder/images/SpeciesGeoCoder_logo_400px.png)

***
WHAT IS SPECIESGEOCODER? SpeciesGeoCoder is a free software package for coding species occurrences into user-defined units for e.g. biogeographic analyses. The background and goals of the package are described in the following pre-print: http://biorxiv.org/content/early/2014/09/17/009274

WHICH VERSIONS ARE AVAILABLE? There are three ways of using the packages: 
1) the one available here and written in Python
; 2) another package written solely in R: https://cran.rstudio.com/web/packages/speciesgeocodeR/ 
; 3) a web interface which allows the analysis of data online: https://portal.bils.se/tools/speciesgeocoder

MORE DETAILS: SpeciesGeoCoder utilises the GDAL library (http://www.gdal.org/) for fast analysis of geoTIFF files, which allows for the easy and fast coding of species into user-defined operational units. These units may be of any size and be purely spatial (i.e., polygons) such as political units (countries, states), conservation areas, realms, biomes, ecoregions, islands, biodiversity hotspots, and areas of endemism; but they may also be defined as a combination of several criteria, including altitudinal ranges. This flexibility allows scoring species into complex categories, such as those encountered in topographically and ecologically heterogeneous landscapes. The various outputs of SpeciesGeoCoder include quantitative biodiversity statistics, global and local distribution maps, and Nexus files that can be directly used in many phylogeny-based applications for ancestral state reconstruction, investigations on biome evolution, and diversification rate analyses. 
***
### [Installing and running](https://github.com/mtop/speciesgeocoder/wiki/Installing-and-running)
How to download and install the program and running a simple analysis using the example data.

### [Tutorials](https://github.com/mtop/speciesgeocoder/wiki/Tutorials)
This page contains general tutorials for running the program and generating input polygons.

### [Example input data](https://github.com/mtop/speciesgeocoder/wiki/Example-data)
This page describes the example data distributed with SpeciesGeoCoder.

### [Outputs](https://github.com/mtop/speciesgeocoder/wiki/Outputs)
Describing SpeciesGeoCoder primary and optional outputs including:
* species area coding (primary)
* result plots (optional)
* species migrations trough time (optional)

***