## Overview of PyFluxPro

### General

PyFluxPro takes data recorded at a flux tower and process this data to a final, gap-filled product with Net Ecosystem Exchange (NEE) partitioned into Gross Primary Productivity (GPP) and Ecosystem Respiration (ER).  The starting point is an Excel workbook containing flux tower data typically averaged over 30 or 60 minutes.  The finish point is a collection of netCDF and Excel files containing gap filled and partitioned data at the tower time step and daily, monthly, annual and cumulative summaries.  PyFluxPro can be used interactively, allowing users to fine tune the processing at each stage after reviewing plots of the intermediate data, or in a batch mode, where multiple processing stages can be linked together and performed without supervision.

Further descriptions of PyFluxPro are contained in 2 documents included in the PyFluxPro/docs directory: the Powerpoint presentation "An_Introduction_to_PyFluxPro.pptx" and a paper from the Biogeosciences OzFlux Special Issue in 2017 "bg-14-2903-2017.pdf".

### Processing Levels

PyFluxPro is built around 6 processing stages:

1. Level 1 (L1) - reads data from an Excel workbook, combines it with user-specified metadata and writes the data and metadata to an L1 netCDF file.
2. Level 2 (L2) - reads the L1 netCDF file, applies the user specified quality control measures to the data, plots the pre- and post-quality controlled data (described in the Level 2 section) and writes the quality controlled data to an L2 netCDF file.
3. Level 3 (L3) - reads the L2 netCDF file, applies the user specified post-processing to the quality controlled data (described in the Level 3 section), plots the post-processed data and writes it to an L3 netCDF file.
4. Level 4 (L4) - reads the L3 netCDF file, gap fills the meteorological data using ancillary data from automated weather stations (AWS), numerical weather prediction (NWP) models and climatology, plots the gap-filled data and writes it to an L4 netCDF file.
5. Level 5 (L5) - reads the L4 netCDF file, applies the u* filter to the selected flux data, gap fills the flux data using a neural network (SOLO) or Marginal Distribution Sampling (MDS), plots the gap-filled data and writes it to an L5 netCDF file.
6. Level 6 (L6) - reads the L5 netCDF file, derives ER from the nocturnal, u*-filtered NEE data, trains 3 respiration models on the observed ER (SOLO, Lloyd-Taylor and Lasslop et al), partitions the gap-filled NEE into GPP and ER using the observed and modelled ER.

Levels 1 to 3 are typically done in chunks of a single year.  Yearly L3 files can then be concatenated to a single file containing multiple years before applying the L4, L5 and L6 processing.  However, PyFluxPro is flexible enough to allow users to process single years through all steps or to use multiple-year files for all stages.  The user is free to process their data in whatever time chunks make sense to them.

### Control Files

PyFluxPro uses text-based control files to specify which quality control and processing options are to be applied to which variables.  The control files can be edited by the user within the application with a rich set of context-sensitive menus to guide the users choice of options.

The typical workflow for all processing levels is to open the appropriate control file in PyFluxPro, edit the control file using the right-click, context-sensitive menu or direct editing via the GUI to reflect the users processing choices, save any changes and then run PyFluxPro with the edited control file.

Detailed explanations of the control files and how to edit them are given in the sections for each processing level.