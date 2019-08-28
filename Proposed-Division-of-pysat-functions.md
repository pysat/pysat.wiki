### pysat_core ###
- `_constellation`
- `_custom`
- `_files`
- `_instrument`
- `_meta`
- `_orbits`
- Test instruments (needed for unit tests)
  - `methods.testing`
  - `pysat_testing` (add flag to toggle between pandas and xarray)
  - `pysat_testing2d` (add flag to toggle between pandas and xarray)
- Test constellation objects
- `utils._core`
  - `set_data_dir`
  - `load_netcdf4`
- `utils.time`
  - `get_yrdoy` (used in instrument.py, cosmic_gps.py)
  - `parse_date` (used in _files.py, multiple instruments, should remain in core)
  - `season_date_range` (used in _instrument.py) -- rename to `create_date_range`
  - `create_datetime_index` (used in _files.py, multiple instruments)
- Estimated Travis CI time (without instruments): ~15 min
- Requirements
  - `numpy`
  - `pandas`
  - `xarray`

### Various pysat instrument/constellation groups ###
- Haven't broken these down yet
- Requirements
  - `requests`
    - cosmic_gps
    - cdaweb methods
    - sw data
  - `beautifulsoup4`
    - cdaweb methods
  - `lxml`
    - cdaweb methods

### pysat_mission_planning ###
- Currently (develop) just the pysat_sgp4 instrument.  Will be broken into multiple method files.
  - pysat_sgp4 instrument
  - pyglow methods
  - apexpy methods
  - aacgmv2 methods
- Open Questions
  - What is the best naming convention for these method files?
  - Since this is very heavy on dependencies and likely for advanced users, this could not be part of the standard install but installed with a flag
- Requirements
 - `matplotlib`
 - `numpy`
 - `pandas`
 - `apexpy`
 - `aacgmv2`
 - `ephem`
 - `sgp4`
 - `pyglow`
 - `pysat`
 - `pysatMagVect`

### pysat_model_utils ###
- Self-contained, easy to spin off
- Requirements
  - `numpy`
  - `pandas`
  - `scipy`
  - `pysat`

### pysat_ssnl ###
- Self-contained, easy to spin off
- Proposed Changes
  - Add `utils.computational_form` to _core.py in this subdirectory
- Estimated Travis CI time: 2-3 min
- Requirements
  - `matplotlib`
  - `numpy`
  - `pandas`
  - `xarray` (replaces deprecated `pandas.Panel`)
  - `pysat`

### pysat_ml ###
Machine learning interface for pysat

Carving this out for future discussions. Going to start cataloguing requirements for interfacing with ML toolkits. 


### TDB ###
- `utils._core`
  - `computational_form`
    - Used only in ssnl, could be moved there
- `utils.coords`
  - Mostly functions for the end user.  Some uses in instruments.  Only `numpy` and `pandas` required.
    - `adjust_cyclic_data` 
      - Not currently used in code
      - Could be kept in core
    - `update_longitude` 
      - Not currently used in code
      - Could be kept in core
    - `scale_units`
      - Used in `model_utils`
      - Could be part of model_utils or core
    - `geodetic_to_geocentric`
      - Used only in `geodetic_to_geocentric_horizontal`
    - `geodetic_to_geocentric_horizontal`
      - Not currently used in code
    - `spherical_to_cartesian`
      - Not currently used in code
    - `global_to_local_cartesian`
      - Not currently used in code
    - `local_horizontal_to_global_geo`
      - Used in `jro_isr`
  - `utils.stats`
    - `nan_circmean` and `nan_circstd` propose to `scipy`
    - `Median1d` is deprecated, delete
  - `utils.time`
    - `calc_freq`
      - used only in sw instruments, could be moved there
