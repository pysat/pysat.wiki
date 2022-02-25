### GitHub Release Text

Version: v3.0.1

Name: v3.0.1

pysatSeasons leverages the instrument independent support in pysat to construct several analysis routines over a range of dates or orbits.


### Changelog
- New Features
  - Added support for xarray data in the seasonal averaging functions in `pysatSeasons.avg`
  - Added support for xarray data in the occurrence probability functions in `pysatSeasons.occur_prob`
  - Added support for Constellations in `pysatSeasons.occur_prob`
  - Added support for Constellations in `pysatSeasons.plot`
  - Renamed `computational_form` to `to_xarray_dataset` and refocused.
- Deprecations
- Documentation
  - Improved docstrings throughout.
  - Updated documentation examples.
- Bug Fix
- Maintenance
  - Removed deprecated `pandas.Panel` from functions.
  - Removed old __future__ imports.
  - Removed use of `collections.deque` in `pysatSeasons.avg`.
  - Migrated to GitHub Workflows for CI testing.
  - Migrated from noses to pytest.
