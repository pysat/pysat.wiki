Code versioning should be done relatively frequently.  In general, if ~5k lines of code have been changed (added or subtracted) a merge of develop into master should be triggered.  This merge requires at least one review, but in general as many eyes should be on this code as possible.  

A merge review for critical bugs can be requested, even if the code minimum has not been met.

The full range of semantic versioning can and should be used, including major update (1.x.x -> 2.0.0), minor update (2.0.x -> 2.1.0) and patch (2.0.0 -> 2.0.1).

Once a pull into master is triggered, pulls into develop are put on hold (except for critical bugs and other things caught in the review).