The longer term vision for pysat is to make the package suitable for working with any combination of data. As pysat is intended to support the development of highly robust and verifiable scientific analysis and processing packages, pysat must produce each of its features with high quality unit tests and documentation.

This document provides a broad and long term vision of pysat. Specific tasks associated with this roadmap may be found within the posted [Issues](https://github.com/pysat/pysat/issues) and [Projects](https://github.com/pysat/pysat/projects).

An item being on the roadmap does not mean that it will necessarily happen. During the implementation or testing periods we may discover issues that limit the feature.

 # Generality
pysat's data support is currently focused on space-science data sets, however, pysat's feature set works well on other types of data as well. Where appropriate, space-science specific features will be generalized for a wider audience. 

AGB: does it matter where we started?

RAS: Updated

 ## Data Support
 The Instrument class currently supports both pandas and xarray formats, covering one and multi-dimensional data that can be loaded into memory. Even larger data sets would require that pysat integrate a data format such as Dask. To cover the needs of any potential user, an ideal solution would be for pysat to implement a clear public mechanism for users to add their own data formats. Commonalities observed after integrating dask, pandas, and xarray should provide a viable path forward for this generalization.

AGB: "an ideal solution would be for pysat to implement a clear public mechanism for users to add their own data formats" <- This seems like a lot of work and hard to support.

RAS: "This is a long term vision document, and as noted it is an ideal. Like pandas, I've added a note that just because it is here doesn't mean users should hold their breath in anticipation"

 ## Multiple Data Sources
 The Instrument class is designed to work on a single data source at a time. For multiple data sources pysat is developing a Constellation class that operates on multiple Instrument objects and will include methods designed to assist in merging multiple data sets together. The Constellation class will feature compatibility with the simpler Instrument object when possible. However, given the additional complexity when working with multiple sources this may not always be possible. Long term, we intend on providing functionality that can merge a Constellation into a 'live' Instrument object for greatest compatibility.

 ## Metapackage
The minimal barriers to entry in open source software allows for a large variety of packages, each with its own approach to a problem. A disadvantage of the setup is the variety of packages may not have been developed with interoperability in mind, presenting challenges when attempting to combine these disparate packages towards a common goal. pysat's versatility when coupling to data sources may be used to connect these isolated packages together using pysat an intermediary. Once a package is connected to pysat then that functionality becomes available to all packages that incorporate pysat as a source. The value and functionality of this large scale pysat metapackage increases exponentially with every new connection. 

AGB: This just describes what happens when you have community buy-in for a package.  How is this describing where we're going?

RAS: The plan above doesn't actually require buy-in for pysat to integrate a suite of tools into a larger functional package. It reflects pysat's design and technical capabilities. Being able to use pysat as a tool to address one of the fundamental issues in open source development is a valuable feature.

 ## File Support
pysat currently supports tracking both data and metadata, as well as the ability to create netCDF4 files, and is capable of maintaining compliance with the SPDF/ISTP formatting requirements for NASA satellite missions. Support for creating different types of files, as well as a variety of file standards, needs to be enhanced to support a broader array of research areas.  

AGB: "the formatting requirements for NASA satellite missions" <- does this have a name?
AGB: "equalized across all underlying data formats" <- ?

RAS: Updated

 ## Data Iteration
 pysat currently features orbit iteration, a feature that transparently provides complete orbits (across day/file breaks) calculated in real time. A variety of orbit types are supported, each of which maps to a method looking for a particular signal in the data to trigger upon. However, the current variety of orbit types is insufficient to address community needs. The underlying class is capable of iterating over a wider variety conditions though this type of functionality is not currently available to users. Improving access to this area enables generalized real-time data pagination based upon custom user supplied conditions. Ensuring good performance under a variety of conditions requires upgrading and generalizing pysat's data cacheing as well as the orbit iteration interface.

AGB: Should non-orbit data iteration possibilities be considered here?  What would that look like?

RAS: I'm not exactly sure. Any discrete event. This is a forward looking generalization of pysat and I was thinking of non-space science data sets. 
***

 ## Performance
 While it is critical for scientific outputs to be correct, results that are equally correct but calculated quicker make it easier for scientists to fully explore a data set. A benchmarking solution will be implemented and used to identify areas with slow performance that could potentially be improved upon. 

 ## Testing
Unit tests confirming pysat behaves as expected is fundamental to the scientific goals of the project. While unit test coverage is high,  a general review of all the unit tests needs to be performed. In particular, unit tests written early in the project need to be brought up to project standards. The test suite needs additional organization as many files are too long. Further, tests need to be expanded to ensure that more combinations of features are engaged at once to ensure interoperability. 

 # User Experience
Providing a consistent, versatile, and easy to use interface is a core feature for pysat. The user experience encompasses all interactions with the package, from the code itself, to the unit tests that help ensure robustness, as well as the available documentation.

AGB: This scope seems too big.  At a minimum, I wouldn't include unit tests here.  I also think performance should be separate.

 ## Documentation
Robust, accurate, consistent, comprehensive, and easy to understand documentation is essential for any project presented to the community to build upon. While great strides were made with the release of pysat v3.0, additional review and expansion of examples and discussion would be helpful to users. 

 ## pysatPenumbra Modules
The development of analysis packages built on pysat has historically revealed areas for improvement. Active engagement with these publicly developed packages helps ensure pysat's solutions are practical and responsive to community requirements. 

AGB: Throughout, the roadmap seems very general; I expected it to provide the desired destination and expected path to get there.  That might be a misunderstanding on my part.

RAS: I looked at numpy (https://numpy.org/neps/roadmap.html) and pandas (https://pandas.pydata.org/about/roadmap.html) for examples of NumFocus approved roadmaps. I thought a general, high-level view would be a place to start. For more specific breakdowns my thinking was/is that the projects and issues tracker in GitHub are better for that than a wiki.

The NumFocus docs on roadmap are 'A project roadmap is an important document for fiscally sponsored projects because it shows that the project is mature enough to have a longer-term vision. This is also a crucial item for attracting significant funding to a project.'
My approach was more marketing than technical.