This page is deprecated.  See Tracker at https://github.com/pysat/pysat/projects/15

| Current Instruments | Home in 3.0.0 | Status |
|-----|------|------|
| champ_star | | |
| cnofs_ivm | pysatNASA | |
| cnofs_plp | pysatNASA | |
| cnofs_vefi | pysatNASA | |
| cosmic_gps | pysatCDAAC | |
| demeter_iap | pysatCNES | |
| dmsp_ivm | pysatMadrigal | |
| icon_ivm | pysatNASA | |
| icon_euv | pysatNASA | |
| icon_fuv | pysatNASA | |
| icon_mighti | pysatNASA | |
| iss_fpmu | pysatNASA | |
| jro_isr | pysatMadrigal | |
| omni_hro | pysatNASA | |
| rocsat1_ivm  | pysatNASA | |
| sport_ivm   | pysatNASA | |
| superdarn_grdex | pysatSuperDARN | |
| supermag_magnetometer | pysatSuperMag | |
| sw_dst | pysatIndices | |
| sw_kp | pysatIndices | |
| sw_f107 | pysatIndices | |
| timed_saber  | pysatNASA | |
| timed_see  | pysatNASA | |
| ucar_tiegcm |pysatModels | Migrated |

| Instruments in Development | Home in pysat 3.0.0 | status |
|---|---|---|
| de2 | pysatNASA | trouble-shooting load for some instruments |
| erg |  | Need to transition to xarray |
| gold | pysatNASA | Need to fix loading of 4D data |
| maven_ngims | pysatNASA | Needs to structure data better |

| Removed Instruments | Home in 3.0.0 | Status |
|-----|------|------|
| pysat_sgp4 | pysatMissions | Migrated |

Proposed packages:
- pysatModels
  - In development, will include models and tools
- pysatNASA
  - Will include NASA instruments through CDAWeb and PDS
  - Should this include JAXA data (ie, ERG) that uses same methods?
- pysatSpaceWeather (pysatSWx?)
  - Space Weather indices?