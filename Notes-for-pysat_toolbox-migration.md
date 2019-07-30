From the last meeting:
- Load, store, and retrieve data as the core functionality
- ssnl, stats, model_utils, and some of coords to another package(s)


It looks like we can preserve the commit history of these routines using the method outlined below.

https://help.github.com/en/articles/splitting-a-subfolder-out-into-a-new-repository


### Open Questions ### 
- Where should pysat_sgp4 go?  This is the one routine requiring pyglow that I see.  Can we have instrument objects in a separate toolbox?