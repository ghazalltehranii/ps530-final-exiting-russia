# Does Public Shaming Push Firms Out? Replicating and Extending "Exiting Russia"

Final paper for PS 530 (Fall 2026), Ghazal Tehrani. The paper replicates Table 4, Model 5 of Wellhausen and Zhu (2026), "Exiting Russia," *American Political Science Review*, and extends it with a check of inference based on 19 industry clusters.

## How to reproduce the paper

1. Download the authors' replication files from the APSR Dataverse: https://doi.org/10.7910/DVN/GTUD8P (click "Access Dataset," then "Download ZIP").
2. Unzip the files into a folder called `data` inside this project, so that `data/master_exit_russia.dta` exists.
3. In R, install the packages: `install.packages(c("haven", "dplyr", "sandwich", "lmtest", "knitr", "rmarkdown"))`.
4. Open `ps530-final.Rproj` in RStudio, open `final_paper.qmd`, and click Render. Every number, table and figure is rebuilt from the data; the first render takes a few minutes because of the simulations.

`final_paper.pdf` is the rendered paper.
