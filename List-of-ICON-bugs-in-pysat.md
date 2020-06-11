### icon_euv

No bugs found.

### icon_fuv

No bugs found for `day` tag.

For `night` tag:
```
/Users/jklenzing/code/core/pysat/pysat/_meta.py:490: UserWarning: Array elements are  disallowed in meta.  Dropping input : Valid_Range
  key)))
```

### icon_ivm

No bugs found.

### icon_mighti

For `los_wind_green` and `los_wind_red` tags:
```
/Users/jklenzing/code/core/pysat/pysat/_meta.py:490: UserWarning: Array elements are  disallowed in meta.  Dropping input : Valid_Range
  key)))
/Users/jklenzing/code/core/pysat/pysat/_meta.py:490: UserWarning: Array elements are  disallowed in meta.  Dropping input : Bin_Location
  key)))
```
For `vector_wind_green` and `vector_wind_red` tags:
```
/Users/jklenzing/code/core/pysat/pysat/_meta.py:490: UserWarning: Array elements are  disallowed in meta.  Dropping input : Valid_Range
  key)))
```
For `temperature` tag:
```
~/code/core/pysat/pysat/utils/_core.py in load_netcdf4(fnames, strict_meta, file_format, epoch_name, units_label, name_label, notes_label, desc_label, plot_label, axis_label, scale_label, min_label, max_label, fill_label)
    442             if file_format == 'NETCDF4':
    443                 loadedVars[epoch_name] = pds.to_datetime((1E6 *
--> 444                                                           time_var).astype(int))
    445             else:
    446                 loadedVars[epoch_name] = pds.to_datetime((time_var *

TypeError: can't multiply sequence by non-int of type 'float'
```