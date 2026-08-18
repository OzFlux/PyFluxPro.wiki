## Level 6 - Partitioning NEE into GPP and ER
### Overview
Level 6, or L6 for short, is the stage where PyFluxPro partitions the net ecosystem exchange (NEE) into ecosystem respiration (ER) and gross primary productivity (GPP).  At L6, PyFluxPro also calculates evapo-transpiration (ET) from the latent heat flux and prepares summaries of the data at daily, monthly and annual time steps.  The summaries are output as both netCDF and Excel files.

As with other processing levels, options for the partitioning process are specified in a control file that can be edited in the PyFluxPro GUI.  Templates for L6 control files are in the PyFluxPro/controlfiles/templates/L6 folder.

The method used by PyFluxPro to partition NEE is as follows:

1. At L3, PyFluxPro will, if requested, add the storage term to Fco2, the turbulent flux of CO2.  The storage term can be;
   1. Estimated from profile measurements of CO2 concentration outside PyFluxPro and read in at L1 or;
   2. Estimated by PyFluxPro from the time derivative of the CO2 concentration at the height of the IRGA.
2. The estimation of the friction velocity (u\*) threshold is done after L3 post-processing and concatenating (if required) and before gap filling at L4 and L5.  PyFluxPro offers 2 methods for estimating the u\* threshold;
   1. Change Point Detection (CPD).
   2. Moving Point Threshold (MPT).

3. The storage corrected Fco2 is filtered for low turbulence conditions prior to gap filling at L5.
4. At L6, observed ER is taken to be the nocturnal, u\* filtered (done at L5), storage corrected (done at L3 if requested) CO2 flux, Fco2.
5. A respiration model is trained on this observed ER.  PyFluxPro offers 3 methods for modeling respiration:
   1. The SOLO neural network.  This method can use an arbitrary set of drivers to predict ER.
   2. The Lloyd-Taylor method (see Lloyd and Taylor, 199?).  This is similar to the night time method from FluxNet 2015 and uses the air temperature Ta as the driver.
   3. The Lasslop method (see Lasslop et al, 2010).  This is similar to the day time method from FluxNet 2015 and uses the air temperature Ta as the driver.
6. The respiration model trained on observed ER is then applied to the gap-filled time series of the driver(s) to predict ER for all time steps in the data set.  The final ER time series is constructed from the observations and the model predictions.
7. The final NEE time series is constructed from the observations, NEE values from the L5 gap filling during the day and predictions from the L6 ER model during the night.
8. GPP is then calculated from the NEE and ER time series as;
   GPP = -1\*NEE + ER

Two other quantities are calculated at L6:

1. Net ecosystem productivity (NEP) as;
   NEP = -1\*NEE
2. Evapo-transpiration (ET) as;
   ET = Fe/Lv
   where Lv is the latent heat of vapourisation.

Summaries of the gap filled and partitioned data are calculated at L6 as daily, monthly and annual averages or totals and as cumulative totals over individual years and the whole data set.  The summary data is output in both netCDF files and Excel workbooks.  The summaries provide quick access to averages and totals that are of interest to general researchers.

### Background

Partitioning refers to the estimation of Gross Primary Productivity (GPP) and Ecosystem Respiration (ER) from the measured Net Ecosystem Exchange (NEE) using the formula;
NEE = ER - GPP

As written above, there are an infinite number of GPP and ER values that can produce a single value of NEE and in order to solve this equation, we need to provide additional information.  The assumption that is usually made is that there is no photosynthesis (GPP=0) in the absence of shortwave radiation (Fsd=0).  Said differently, at night, we assume the measured NEE is simply ER with the provisos that the measured NEE has been corrected for storage and low turbulence conditions, when u\* is below a threshold value, have been removed.  Under these conditions;
ER = NEE

The above assumption yields a time series of intermittent ER observations for nocturnal, turbulent conditions.  However, we need an estimate of ER for all conditions (daytime and nocturnal including periods of low turbulence) to be able to use ER and the gap filled NEE to estimate GPP.  This is essentially an exercise in filling the gaps in the observed ER that proceeds by training a model of ER on the observations and then applying this model using the meteorological data that was gap filled at L4 to provide a time series of ER with values at every time step that blends observations and model predictions of ER.

PyFluxPro offers 3 methods for modeling ER:

1. Neural network - this uses the SOLO neural network, used at L5 to fill gaps in the flux data.
2. Lloyd-Taylor (a.k.a. night time method) - this uses the Arrhenius equation presented in Lloyd & Taylor 1990.
3. Lasslop (a.k.a. day time method) - this uses the combination of a light response function (GPP) and the Arrhenius equation from Lloyd & Taylor 1990 (ER) to model NEE.  This method is based on the Lasslop et al 2010 paper.

The partitioning of NEE then proceeds as follows:

1. The 3 methods for estimating ER provide 3 time series of blended observations and modeled ER; ER_SOLO, ER_LT and ER_LL.
2. The observed NEE is gap filled as follows;
   1. Missing NEE values during the day are gap filled using 1 of the methods available at L5.
   2. Missing NEE values at night are gap filled using the 3 time series of gap filled ER.
   3. This produces 3 time series of gap filled NEE based on the source of ER; NEE_SOLO, NEE_LT and NEE_LL.
3. GPP is then estimated from the 3 time series of ER and NEE; GPP_SOLO, GPP_LT and GPP_LL.

There are a number of subtle points arising from the partitioning approaches:

1. Eddy covariance is an inherently noisy measurement technique and this means that some day time observations of NEE will be positive and some nocturnal observations of NEE (assumed to be ER) will be positive.
   1. PyFluxPro assumes that negative NEE values at night (assumed to be ER) or positive values of NEE during the day are purely the result of random error in the observations.
   2. PyFluxPro does not remove negative NEE (or ER) values at night or positive NEE values during the day on the basis that doing so removes 1 half of the random noise distribution in NEE and so leads to bias by retaining the other half of the random noise distribution that happens to conform to our mental picture of how NEE (and ER) should behave.

#### Partitioning Methods

##### SOLO Neural Network



##### Lloyd-Taylor (night time method)



##### Lasslop (day time method)



### The L6 Control File



#### The Files Section

##### Description of the Files section

