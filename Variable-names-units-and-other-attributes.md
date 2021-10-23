## Variable names, units and other attributes

### Introduction

Everyone who runs a flux tower has their favourite, usually unique, home-made convention when it comes to naming variables and the syntax used for units.  Sometimes, they'll even invent a different convention for each tower in a network.  Sometimes, they'll get so carried away with their cleverness that they'll use completely different ways of writing the same unit **within the same data logger program**.

Sadly, such creativity has to be curtailed in the interests of simplicity and time saving.  And such creativity has to firmly suppressed if we are to produce a homogeneous data set across multiple sites while meeting rigous convention standards such as Climate and Forecasting Metadata Conventions.

To this end, PyFluxPro imposes rules on variable naming, ways of expressing units and requires some other variable attributes (e.g. long_name and standard_name) to be chosen from controlled vocabularies.  This section describes these rules.

Table 1: Variable name prefix, units, long_name and standard_name attributes for common variables in PyFluxPro.

| Name        | Units                            | long_name                           | standard_name                                         |
| ----------- | -------------------------------- | ----------------------------------- | ----------------------------------------------------- |
| AH          | g/m^3                            | Absolute humidity                   | mass_concentration_of_water_vapor_in_air              |
| CO2         | umol/mol                         | CO2 concentration                   | mole_fraction_of_carbon_dioxide_in_air                |
|             | mg/m^3                           | CO2 concentration                   | mass_concentration_of_carbon_dioxide_in_air           |
| EC          | dS/m                             | Electrical conductivity (soil)      |                                                       |
| ER          | umol/m^2/s                       | Ecosystem respiration               |                                                       |
| ET          | mm                               | Evapotranspiration                  |                                                       |
| Fa          | W/m^2                            | Available energy                    |                                                       |
| Fco2        | umol/m^2/s                       | CO2 flux                            | surface_upward_mole_flux_of_carbon_dioxide            |
|             | mg/m^2/s                         | CO2 flux                            |                                                       |
| Fco2_single | umol/m^2/s                       | CO2 flux (storage)                  |                                                       |
| Fe          | W/m^2                            | Latent heat flux                    | surface_upward_latent_heat_flux                       |
| Fg          | W/m^2                            | Ground heat flux                    | downward_heat_flux_at_ground_level_in_soil            |
| Fh          | W/m^2                            | Sensible heat flux                  | surface_upward_sensible_heat_flux                     |
| Fld         | W/m^2                            | Down-welling longwave               | surface_downwelling_longwave_flux_in_air              |
| Flu         | W/m^2                            | Up-welling longwave                 | surface_upwelling_longwave_flux_in_air                |
| Fm          | kg/m/s^2                         | Momentum flux                       | magnitude_of_surface_downward_stress                  |
| Fn          | W/m^2                            | Net radiation                       | surface_net_downward_radiative_flux                   |
| Fsd         | W/m^2                            | Down-welling shortwave              | surface_downwelling_shortwave_flux_in_air             |
| Fsu         | W/m^2                            | Up-welling shortwave                | surface_upwelling_shortwave_flux_in_air               |
| GPP         | umol/m^2/s                       | Gross primary productivity          |                                                       |
| H2O         | mmol/mol                         | H2O concentration                   | mole_fraction_of_water_vapor_in_air                   |
| L           | m                                | Monin-Obukhov length                |                                                       |
| NEE         | umol/m^2/s                       | Net ecosystem exchange              |                                                       |
| NEP         | umol/m^2/s                       | Net ecosystem productivity          |                                                       |
| PAR         | umol/m^2/s                       | Photosynthetically active radiation | surface_downwelling_photosynthetic_photon_flux_in_air |
| Precip      | mm                               | Rainfall                            | thickness_of_rainfall_amount                          |
| RH          | percent                          | Relative humidity                   | relative_humidity                                     |
| SH          | kg/kg                            | Specific humidity                   | specific_humidity                                     |
| SHD         | kg/kg                            | Specific humidity deficit           |                                                       |
| Sws         | m^3/m^3                          | Soil water content                  | volume_fraction_of_condensed_water_in_soil            |
| Ta          | degC                             | Air temperature                     | air_temperature                                       |
| Ts          | degC                             | Soil temperature                    | soil_temperature                                      |
| Tv          | degC                             | Virtual temperature                 | virtual_temperature                                   |
| U           | m/s                              | Wind speed, east component          | eastward_wind                                         |
| V           | m/s                              | Wind speed, north component         | northward_wind                                        |
| VP          | kPa                              | Vapour pressure                     | water_vapor_partial_pressure_in_air                   |
| VPD         | kPa                              | Vapour pressure deficit             | water_vapor_saturation_deficit_in_air                 |
| W           | m/s                              | Wind speed, vertical component      |                                                       |
| Wd          | degrees                          | Wind direction                      | wind_from_direction                                   |
| Ws          | m/s                              | Wind speed                          | wind_speed                                            |
| ps          | kPa                              | Surface air pressure                | surface_air_pressure                                  |
| time        | days since 1800-01-01 00:00:00.0 | time                                | time                                                  |
| ustar       | m/s                              | Friction velocity                   |                                                       |

