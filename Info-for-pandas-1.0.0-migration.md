From https://pandas.pydata.org/pandas-docs/stable/whatsnew/v1.0.0.html#backwards-incompatible-api-changes

- Requirements
  - Python 3.6.1
  - numpy 1.13.3

- Definite changes needed for pysat
   - The pandas.datetime class is now deprecated. Import from datetime instead (GH30610) 
      - Created Issue

- Possible changes to pysat
   - DataFrame.rename now only accepts one positional argument
   - arrays.IntegerArray now uses pandas.NA rather than numpy.nan as its missing value marker (GH29964).