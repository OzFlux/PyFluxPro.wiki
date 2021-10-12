Welcome to the PyFluxPro wiki!  This wiki is intended to help new users of PyFluxPro (PFP) become familiar with how the software works and what options are available.

PyFluxPro takes data recorded at a flux tower and processes this data to a final, gap-filled product with Net Ecosystem Exchange (NEE) partitioned into Gross Primary Productivity (GPP) and Ecosystem Respiration (ER).  Note that PyFluxPro does not process turbulence data, typically recorded at 10 or 20 Hz, to fluxes averaged over 30 or 60 minutes.  You will need to use EddyPro (available from LI-COR), EasyFlux-PC (available from Campbell Scientific) or another flux processing package (EdiRE, TK3 etc) to process the turbulence data to average fluxes before using PyFluxPro to quality control, post-process, gap fill and partition these data.

The flux tower data can come from a Campbell Scientific system (including the new EasyFlux-DL systems), a LI-COR GHG system or something you have built yourself.  The input flux data can be in the form of an Excel workbook (the easiest way) or one or more CSV files if you really hate Excel.  Output from PyFluxPro is mainly as netCDF files (https://www.unidata.ucar.edu/software/netcdf/) with the option to convert these to Excel workbooks if this is preferred.

You can use the side bar to the right to navigate through this Wiki.  But please be patient, this is still under construction.  If you have suggestions or comments or want to offer help, contact Peter Isaac (pisaac.ozflux@gmail.com).

