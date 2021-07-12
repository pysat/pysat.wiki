What is the name of your project? This question is required. *

 - Python Satellite Data Analysis Toolkit (pysat)

Please provide the url of your project's (primary) repo:

 - https://github.com/pysat/pysat

Your project's website:
(if applicable)
https://github.com/pysat

Please provide a summary description of your project in a few sentences: This question is required. *


 - pysat implements the general process of space science data analysis, from beginning to end, in an instrument-independent manner. This toolkit uses an Instrument object that enables systematic but versatile analysis of science data from a variety of platforms within a single easy-to-use interface, abstracting away all of the tedious file, data handling, and processing issues. Basic functions such as downloading, loading, and cleaning are included for all supported instruments/data sets. While incubated in a space science environment, pysat is capable of processing the world's data.  

Does your project have a logo? This question is required. *

 - Yes.

Your project's Twitter handle or other social media handles/urls:
(if applicable)
@pysatDevelopers

Why do you want your project to join NumFOCUS? This question is required. *

 - pysat is currently part of the pythonHelioPhysics Community (pyHC), along with SunPy and others, with a focus on heliophysics space science. pysat currently includes space science as a primary data mission but is capable of operating within a larger data community. An association with NumFOCUS would help pysat achieve its mission of making loading, processing, and analyzing the world's data easier.
 - The founder and lead developer is leaving a tenure-track position to start a sole proprietorship. A planned proposal to the NSF, in collaboration with pyHC, to expand pysat's capability to easily form metapackages across multiple science domains, using pyHC as the initial testing ground, is not currently possible without an associated non-profit entity capable of submitting NSF proposals. 
 - While integration with the larger NumFOCUS community has been intended for several years, the previous pysat v2.x and earlier series contained all of the data sources and analysis tools within a single monolithic package. The transition to v3.0 has focused on making community adoption and use a priority, thus making an application now more appropriate. 

Are you applying for Fiscal Sponsorship or Affiliation? This question is required. *
For more information, see https://numfocus.org/projects-overview

 - Fiscal Sponsorship

How does your project relate to or integrate with the existing ecosystem of NumFOCUS tools? This question is required. *

 - pysat builds upon numpy, scipy, pandas, and xarray packages.
 - pysat serves the near-Earth space environment, a space science community whose research and development needs are not currently represented in NumFOCUS through Astropy or SunPy.  
 - pysat can load and interact with all kinds of time-dependent data, not just near-Earth space data sets
 - The recent pysat v3.0 release re-scoped pysat to enable it to act as a framework for disparate data management and analysis projects. 

Describe how your project furthers the NumFOCUS mission: This question is required. *
https://numfocus.org/community/mission

 - pysat directly enables the open development and use of open-source software when processing scientific measurements from satellite and ground-based missions for use in publications, consistent with the NumFOCUS mission to 'promote open practices in research, data, and scientific computing.' pysat is/has been used for processing scientific satellite measurements for multiple missions, including outputs from the Ion Velocity Meter on the National Aeronautics and Space Administration (NASA) Ionospheric Connections Explorer (ICON), National Oceanic and Atmospheric Administration (NOAA)/National Space Organization (NSPO) Constellation Observing System for Meteorology, Ionosphere, and Climate-2 (COSMIC-2), NASA Coupled Ion Neutral Dynamics Investigation (CINDI) on the Communication/Navigation Outage Forecasting System (C/NOFS), NASA Scintillation Observations and Response of the Ionosphere to Electrodynamics (SORTIE) CubeSat, as well as upcoming CubeSat missions. pysat is also being used as a foundational tool for integrating a variety of data sets into a next generation space weather prediction system as part of Defense Advanced Research Projects Agency (DARPA) funded work managed at the Naval Research Laboratory (NRL). The pysat ethos and original feature set is more completely described in the Journal of Geophysical Research - Space Physics as the cover article in June 2018, https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2018JA025297. JGR-Space Physics is a leading journal in the field and has not traditionally been a journal for software publications.

 - A relationship with NumFOCUS could introduce pysat to a wider community and contribute to 'make impactful discoveries for a better world' using open source technologies. pysat's feature set has been developed and refined for more than a decade and is a highly capable package for working with data. The current pysat ecosystem includes data source support plugins for pysat such as pysatNASA, pysatMadrigal, pysatCDAAC, pysatModels, and pysatSpaceWeather, as well as some analysis (pysatSeasons, pysatModels), visualization (pysatKamodo), and satellite mission support (pysatMissions) packages that build on top of pysat. While the content of space science data may be different than in other industries, the general challenges when working with data scales across domains. pysat's design enables interaction with, and analysis of, data from almost any source. Expanding pysat's features and range of readily available data support packages directly furthers the NumFOCUS mission of promoting 'open practices in research, data, and scientific computing.'

How many active contributors does your project currently have? This question is required. *

 - Four

Any comments you’d like to make on the number of your active contributors:
 - Contributions distributed across pysat itself as well as the penumbra of packages that provide pysat with data sources, or those that use pysat as an Instrument independent analysis tool.

What is your project doing to attract and/or mentor new contributors and maintainers? This question is required. *
 - Dr. Jonathon Smith used pysat as a student for his dissertation in space science at the University of Texas at Dallas (UTD). (Should I mention I wasn't on his committee?) After graduating he started working with the team by attending the pysat developer meetings and later, started making code contributions to the pysatNASA package, replacing support for pysatCDF in favor of CDFLib when loading CDF files. At a recent development meeting he volunteered/was assigned his first core pysat task, adding performance tracking.
 - Participated in heliospheric community hackathons
 - Reaching out to developers of other projects where collaboration may be possible (e.g., SPRINTS, Kamodo, Resen). Worked with Asher Reimer to get pysat integrated into Resen, a package intended to make creating reproducible scientific environments easier. Worked with Asher Pembroke, the originator of Kamodo, a NASA Community Coordinated Modeling Center (CCMC) tool for access, interpolation, and visualization of space weather models and data in python, which resulted in pysatKamodo, a coupling of pysat as a generalized data source within Kamodo. Initial talks have begun with SPRINTS as part of a potential collaborative funding proposal.
 - Several pysat developers first started as pysat users. A longer term plan for attracting additional contributors starts with attracting new users. Thus, we share pysat updates and research successes at community conferences. The next workshop is planned with a Python group at NASA Goddard Space Flight Center after the release of v3.0.1 to cover, in depth, how to add new instrument data sets to pysat.
 - In a similar vein, attracting new developers requires both a pool of interested scientists as well as a coupling of software development efforts to more traditional areas of career credit. While more established scientists may be able to couple existing projects with open source development this can present a greater challenge for students and early career researchers. The first overview of community developed Python packages in our field was led by Dr. Angeline Burrell, a pysat core developer, https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2018JA025877. Some of the pysat also developers host the 'Snakes on a Spaceship' annual session at the CEDAR Workshop. This Python focused session was founded by the pysat team in 2016 and has continued on to involve non-pysat members of the ionospheric Python community. This session include tutorials in each session to help students and scientists improve their development skills as well as provide a platform for other community packages to share their results. There were 4 independent workshop events at this years CEDAR covering Python and open, reproducible science. In 2016 there was only one. 
 - v3.x addressed community concerns about overhead, making pysat suitable for space physics research and space weather operations
 - Worked with senior undergraduate CS students at UTD to extend pysat as part of their final design project. The group constructed the first incarnation of the Constellation class, intended to making working with a group of data sets easier.
 - Mentored Gayatri Iyer (graduate student) during a summer project to couple satellite measurements into an assimilative modeling system Thermosphere-Ionosphere-Electrodynamics General Circulation Model (TIE-GCM) at the University Corporation for Atmospheric Research (UCAR) in Colorado using pysat. Gayatri is now working at a fintech startup as a data scientist. Gayatri just recently emailed me about her latest position, noting "I would like to thank you for your guidance and patience with me when I was working on your projects. I learnt from you to be resilient, to try my best to learn anything I do not understand well and to have fun while doing that. May you continue to inspire and encourage more students."


AGB: I reworded this a bit, but I think it's missing the point.  What are we doing at CEDAR/GEM/MIST/NASA to get more people involved in *pysat* I think is the real question.  I don't think founding the Snakes session is really applicable since it's goal is to share all python tools with CEDAR, not to sell a single package.  So participating in Snakes is good for us, but we aren't trying to have a session where we make everyone use one tool (like the GEM SPEDAS session).  Perhaps refocus a bit (ideas below): 
- Share pysat updates and research successes at community conferences
- Participated in ionospheric community hackathons
- Did you work with Asher to get pysat in Resen?
- Participated in the Snakes paper
- v3.x addressed community concerns about overhead, making pysat suitable for space physics research and space weather operations
- Reaching out to developers of other projects where collaboration may be possible (e.g., SPRINTS, Kamodo, Resen)
- Mention the UTD student contribtutions 

Where do you host conversations about project development and governance (e.g. mailing lists, forums, etc.), and how many participants do you have?

 - GitHub wiki used to store meeting information and notes
 - Slack channel [Public Invitation Support In Progress]
 - Fortnightly developer meetings [MAYBE WE SHOULD ANNOUNCE THESE ON THE SLACK CHANNEL SO PEOPLE CAN REQUEST LOG-ON INFO][Sounds good]


What license(s) does your project currently use? This question is required. *

 - BSD 3-Clause "New" or "Revised" License

Does your project have a contributor Code of Conduct? This question is required. *

 - Yes.

Projects must adopt the NumFOCUS Code of Conduct or one similar in spirit. Please tell us how you plan to meet this requirement:
https://numfocus.org/code-of-conduct

 - Our current code of conduct is adapted from the Contributor Covenant version 1.4, and is in similar spirit to NumFOCUS. pysat will continue to be a good community member in the future and to follow appropriate best practices commensurate with resources available to the pysat team.

Your Name (First & Last): This question is required. *

Russell Stoneback

Your Email: This question is required. *


Questions or Comments:



OLD/MAYBE:

 - Some of the pysat developers host the 'Snakes on a Spaceship' annual session at the CEDAR Workshop. This Python focused session was founded by the pysat team in 2016 and has continued on to involve non-pysat members of the ionospheric Python community. This session include tutorials in each session to help students and scientists improve their development skills as well as provide a platform for other community packages to share their results.

 - One founding pysat member on session committee already replaced with a non-pysat developer. An additional seat just vacated with an open call made at last session.



 - Dr. Angeline Burrell was pysat's first external user and first additional core developer. Dr. Burrell first installed the package while at the University of Leicester supporting measurements from the Super Dual Auroral Radar Network (SuperDARN), an international collaboration of resources and scientists. Development began as part of funded work at The University of Texas at Dallas with Dr. Russell Stoneback. Dr. Burrell continued to use pysat as part of her scientific toolset while at NRL which eventually resulted in the coupling of pysat to NRL's research as part of the DARPA effort.

 - Dr. Jeff Klenzing (I forgot the precipitating event for pysat work. Sorry!)
