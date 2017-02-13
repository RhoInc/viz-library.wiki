# Overview

The purpose of this library is to showcase examples of statistical graphics created at Rho.  All Rho employees are welcome and encouraged to contribute.  Please contact [Becca Krouse](mailto:rebecca_krouse@rhoworld.com) if you would like to get involved. 

Examples are fully reproducible, organized by programming language, and named based on plot type and plotting library.  

# Content for a figure

Each example consists of several required pieces: 

1. ***README.md*** -  Documentation for figure, using a [standard format](#readme format)
2. ***Data*** - A public dataset that is hosted on the web (on viz-library or other site)
3. ***Code*** - Fully reproducible, commented code used to create the figure from the *data* input
4. ***License.md*** - License information for the figure. Rho's default is the MIT license. 
5. ***Example Output*** saved as ***example.html*** or ***example.png*** - a file showing the final output of the example. 

The library combines these 5 to automatically generate: 

***index.html*** - A single page pulling all of the content above together. 
 
*Data guidelines:
Data sources should adhere to Rho's [Open Source data guidelines](https://github.com/RhoInc/open-source-handbook#data-guidelines):

>No private or confidential data should be included in an open source project or it's associated examples. Guidelines include:
> - No private or confidential data
> - No personal identifiers
> - De-identified data from Federal studies may be used if the data has already been released publicly and there are no embargoes on data sharing
> - When in doubt, consider using publicly available data for examples.

## Inspiration

Some of the ideas behind this library are inspired by the [R Graph Catalog](https://github.com/jennybc/r-graph-catalog). We are also inspired by the beautiful graphics produced at Rho on a daily basis. 