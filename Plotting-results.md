If the plotting flag is switched on, a set of output graphics and tables will be produced and saved in the working directory:

\textbf{Barchart\_per\_polygon.pdf}\\
This file contains one barchart for each input polygon showing the total number of occurrences for each species in this polygon.\\
\textbf{Barchart\_per\_species.pdf}\\
This file contains one barchart per species, showing the relative number of occurrences in each input polygon.\\
\textbf{Heatplot\_coexistence.pdf}\\
This file contains a heat plot showing the co-existence pattern of all species in the analysis. This output is turned of by default. To turn it on, use  "coex = T" as argument of the SpeciesGeoCoder() function.\\
\textbf{Map\_samples\_overview.pdf}\\
This file contains  an overview map showing all input points and polygons.\\
\textbf{Map\_samples\_per\_polygon.pdf}\\
This file contains one map for each input polygon, showing all occurrence points included in the polygon color-coded for species.\\
\textbf{Map\_samples\_per\_species.pdf}\\
This file contains one map  for each input species showing all polygons and all occurrence points of this species. Point samples classified to any polygon are shown in blue, unclassified samples are shown in red.\\
\textbf{Number\_of\_species\_per\_polygon.pdf}\\
This file contains a barchart indicating the number of species per polygon.\\
\textbf{Species\_classification.nex}\\
This is a nexus file containing the area coding for each species (1 = occurrence, 0 = absence) for biogeographic analysis in combination with phylogenetic data.\\
\textbf{Sample\_classification\_to\_polygon.txt}\\
This is a summary table showing the classification for each sample point.\\
\textbf{Species\_occurrence\_per\_polygon.txt}\\
This is a summary table showing the presence or absence of every species in the input polygons.\\
\textbf{Species\_number\_per\_polygon.txt}\\
This is a table summarizing the number of species for each polygon.\\
\textbf{Unclassified\_samples.txt}\\
This file contains a map showing all samples that could not be classified to any of the input polygons.\\