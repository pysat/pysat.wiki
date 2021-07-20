The longer term vision for pysat is to make the package suitable for working with any combination of data. As pysat is intended to support the development of highly robust and verifiable scientific analysis and processing packages, pysat must produce each of its features with high quality unit tests and documentation.

This document provides a broad and long term vision of pysat. Specific tasks associated with this roadmap may be found within the posted [Issues](https://github.com/pysat/pysat/issues) as well as the [Projects](https://github.com/pysat/pysat/projects) tab.

 ## Generality
pysat was initially designed for space-science data sets however pysat's feature set works well on other types of data as well. Thus, space-science specific features will be generalized as appropriate. For instance, pysat's orbit iteration will be upgraded to operate as a generalized real-time data pagination based upon custom user supplied conditions.

 ## User Experience

 ## Performance
 While it is critical for scientific outputs to be correct, results that are equally correct but calculated quicker make it easier for scientists to fully explore a data set. A benchmarking solution will be implemented and used to identify areas with slow performance that could potentially be improved upon. 

 ## Data Support
 The instrument class current supports both pandas and xarray formats, covering one and multi-dimensional data that can be loaded into memory. Even larger data sets would require that pysat integrate a data format such as Dask. To cover the needs of any potential user, an ideal solution would be for pysat to implement a clear public mechanism for users to add their own data formats. Commonalities observed after integrating dask, pandas, and xarray should provide a viable path forward for this generalization.


 ## File Support



# Constellation Class

