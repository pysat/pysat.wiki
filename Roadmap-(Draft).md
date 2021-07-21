The longer term vision for pysat is to make the package suitable for working with any combination of data. As pysat is intended to support the development of highly robust and verifiable scientific analysis and processing packages, pysat must produce each of its features with high quality unit tests and documentation.

This document provides a broad and long term vision of pysat. Specific tasks associated with this roadmap may be found within the posted [Issues](https://github.com/pysat/pysat/issues) as well as the [Projects](https://github.com/pysat/pysat/projects) tab.

 # Generality
pysat was initially designed for space-science data sets however pysat's feature set works well on other types of data as well. Where appropriate, space-science specific features will be generalized for a wider audience. 

 ## Data Support
 The Instrument class current supports both pandas and xarray formats, covering one and multi-dimensional data that can be loaded into memory. Even larger data sets would require that pysat integrate a data format such as Dask. To cover the needs of any potential user, an ideal solution would be for pysat to implement a clear public mechanism for users to add their own data formats. Commonalities observed after integrating dask, pandas, and xarray should provide a viable path forward for this generalization.

 ## Multiple Data Sources
 The Instrument class is designed to work on a single data source at a time. For multiple data sources pysat is developing a Constellation class that operates on multiple Instrument objects and will include methods designed to assist in merging multiple data sets together. The Constellation class will feature compatibility with the simpler Instrument object when possible, however, given the additional complexity when working with multiple sources this may not always be possible. Long term we intend on providing functionality that can merge a Constellation into a 'live' Instrument object for greatest compatibility.

 ## Metapackage

 ## File Support

 ## Data Iteration
 pysat currently features orbit iteration, a feature that transparently provides complete orbits (across day/file breaks) calculated in real time. A variety of orbit types are supported, each of which maps to a method looking for a particular signal in the data to trigger upon. Improving access to this area enables generalized real-time data pagination based upon custom user supplied conditions. Ensuring good performance under a variety of conditions requires upgrading and generalizing pysat's data cacheing.

 # User Experience
Providing a consistent, versatile, and easy to use interface is a core feature for pysat. The user experience encompasses all interactions with the package, from the code itself, to the unit tests that help ensure robustness, as well as the available documentation.

 ## Performance
 While it is critical for scientific outputs to be correct, results that are equally correct but calculated quicker make it easier for scientists to fully explore a data set. A benchmarking solution will be implemented and used to identify areas with slow performance that could potentially be improved upon. 

 ## Documentation

 ## Testing


