Input data at Level 3 are Level 2 data but can be imported data from other netCDF files too. E.g. extra file for EddyPro or EasyFlux data output.
The L3 processing is as follows:
1. Read the Level 2 netCDF4 file; make a copy of the L2 data - ds3 = copy.deepcopy(ds2)
1. Set some attributes for this level - pfp_utils.UpdateGlobalAttributes(cf, ds3, "L3")
1. Check to see if we have any imports - pfp_gf.ImportSeries(cf,ds3)
1. Apply linear corrections to the data - pfp_ck.do_linear(cf,ds3)
1. Parse the control file for information on how the user wants to do the post processing - l3_info = pfp_compliance.ParseL3ControlFile(cf, ds3)
1. Merge whatever humidities are available
1. Merge temperatures
   1. Get the air temperature from the CSAT virtual temperature
   1. Merge the HMP and corrected CSAT data
   1. Check units
1. Calculate humidities (absolute, specific and relative) from whatever is available
1. Merge the 7500 CO2 concentration
1. Update/Calculate meteorological variables
1. Calculate fluxes from covariances section
   1. Check to see if the user wants to use the fluxes in the L2 file
   1. Check the covariance units and change if necessary
   1. Do the 2D coordinate rotation
   1. Do the Massman frequency attenuation correction
   1. Calculate the fluxes
   1. Approximate wT from virtual wT using wA (ref: Campbell OPECSystem manual)
   1. Correct the H2O & CO2 flux due to effects of flux on density measurement CO2 and Fc section
   1. Convert CO2 units if required
   1. Calculate Fc storage term - single height only at present
   1. Convert Fc and Fc_storage units if required
   1. Merge Fc and Fc_storage series if required
   1. Correct Fc for storage term - only recommended if storage calculated from profile available
1. Radiation section
   1. Merge the incoming shortwave radiation
   1. Calculate the net radiation from the Kipp and Zonen CNR1
1. Wind speed and direction section
   1. Combine wind speed from the Wind Sentry and the SONIC
   1. Combine wind direction from the Wind Sentry and the SONIC
1. Soil section
   1. Correct soil heat flux for storage (... either average the raw ground heat flux, soil temperature and moisture and then do the correction (OzFlux "standard") or correct the individual ground heat flux measurements (James' method))
1. Calculate the available energy
1. Create new series using MergeSeries or AverageSeries
1. Calculate Monin-Obukhov length
1. Re-apply the quality control checks (range, diurnal and rules)