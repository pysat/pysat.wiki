From the last meeting:
- Load, store, and retrieve data as the core functionality
- ssnl, stats, model_utils, and some of coords to another package(s)


It looks like we can preserve the commit history of these routines using the method outlined below.

https://help.github.com/en/articles/splitting-a-subfolder-out-into-a-new-repository


### Open Questions ### 
- Where should pysat_sgp4 go?  This is the one routine requiring pyglow that I see.  Can we have instrument objects in a separate toolbox?

STUFFF

Jeff: we can migrate toolbox packages into their own subdirectories in pysat, and then split those out into new repositories.  This keeps the commit history and contributions in the migration.
AGB: I like that
RS: agrees

AGB: THINGS.  nan circular stats should go into scipy (BLAHHHHHHHHHHHHHH)

AGB: Jeff did a good job identifying things to pull out

Jeff: are there other things that should be in bigger packages?  Once things are split out they are going to evolve.  The other thing is that once we split it out, we will need to add deprecation warnings.  Also, separating issues.

Russell: Setup requirements?

Jeff: Yes, once 3.0 is released.  

Russell: But instruments have a lot of dependencies that we need to get rid of

AGB: dang, why? We need a list of all of those

Jeff: pysat_sgp4 is an instrument planning Instrument

Russell: change the way instruments are imported?

ALL: Break out the instruments by type/group/whatever.  These would be their own package/module that are imported by default unless you install the operational mode.  The operational install wouldn't have any instruments.  The different packages/modules would be brought into the instrument namespace so that functionality doesn't change.  Have a 'general' module where unsorted/new instruments can go into (possibly moved in the future).
