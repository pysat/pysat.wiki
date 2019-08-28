Tentative Agenda
- The Road to pysat_core
   - Checking out writeup on the wiki
   - season_date_range will be renamed to create_date_range
   - create_datetime_index: name is ok, consistent with proposed name
   - Discussion on testing directory situation - potential fix in open pulls (fix may not be required related to RS' user error)
   - Should we have a single large module for instruments, or submodules?
      - Alternate, pysatNASA, pysatMadrigal, one module for each main data source
         - Group by planet (pysatMars, pysatJupiter, pysatSaturn) - revised: pysatPlanetary) For the FUTURE! When there are enough instruments to be broken off.
      - Let's go for submodules
   - pysatMissionPlanning
     - OK
   - pysatModelUtils
     - OK
   - pysatBinAverage (instead of pysatSSNL)
     - AB scope this outside this meeting
     - It should be renamed
     - We should have thinking time and another meeting on this alone

   - TBD
      - utils.coords : we should leave these in Pysat for now
         - scale units move to utils._core
      - utils.stats
         - AGB has proposed the methods to scipy. Add deprecation warning to current methods.
   
 
Actions
  JK - work on code (move some modules to make reorg easy). Add some deprecation warnings.

  RS - work on organization name - see if we can get it from GitHub. Work on open pulls.

  AB - 

- Open Issues and Milestones
 - discuss open and old issues