As pysat expands into multiple core packages, the test instruments should be standardized and clarified for ease of use in other packages, including those contributed by the community.  The convention of starting with pysat_testing and adding more info is only going to get more complicated as more use cases are added.  Examples of uses that are currently being expanded upon:

1) The use of pysat_testing in pysatMissions to test the routines to add empirical model data to a sample spacecraft
2) The use of multiple test instruments in pysatModels to test the various interpolation routines

Additionally, all of the current test instruments assume an orbiting platform.  Some new use cases have been added with the new packages.  Open issues related to instrument test objects:

- multi_file_day testing -- https://github.com/pysat/pysat/issues/266
  - A boolean switch is needed to toggle the multi_file_day mode of pysat_testing
- time dependence in 2D testing instruments -- https://github.com/pysat/pysat/issues/359
  - the `sat_id` tag can currently be set to a numeric string to set the total number of points.  This should be standardized throughout the test instruments and perhaps expanded to use better defined keywords.
- pandas_format as an optional input -- https://github.com/pysat/pysat/issues/301
  - `pysat_testing` and `pysat_testing_xarray` are essentially the same instrument with different outputs.  They could be combined to simplify the code.

The following are proposed

1) Most of the simplified methods, including `list_files` and `download`, should be moved to `methods.testing` and imported into the instruments similar to the cdaweb methods.  This will reduce code redundancy and simplify future test instruments as required.
2) The platform name should simply be "testing".  This opens up options for naming the various test instruments.
3) The `pysat_testmodel` instrument in pysatModels can be moved here and renamed `testing_model`.
4) `pysat_testing` and `pysat_testing_xarray` can be combined into a single instrument named `testing_basic`.  A keyword would be used to modify the output format.
5) `pysat_testing2d_xarray` becomes `testing_orbitalND`.  The output of this is xarray.  
6) Drop `pysat_testing2d`.  Pandas recommends 2d data should be stored in xarray rather than hacking pandas format. 