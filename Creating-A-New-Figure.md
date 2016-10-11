# Overview

A figure contribution consists of several pieces. The example should contain fully reproducible, commented code. 

Required content for each figure:

1. ***Data**** - A dataset that is hosted on the web (on viz-library or other site)
2. ***Code*** - Code used to create the figure from the *data* input
3. ***Image*** - Final image (PNG)
4. ***Tags*** - A text file containing tags separated by commas
5. ***README.md*** - Documentation for figure

*Data guidelines:
Data sources should adhere to Rho's [Open Source data guidelines](https://github.com/RhoInc/open-source-handbook#data-guidelines):

>No private or confidential data should be included in an open source project or it's associated examples. Guidelines include:
> - No private or confidential data
> - No personal identifiers
> - De-identified data from Federal studies may be used if the data has already been released publicly and there are no embargoes on data sharing
> - When in doubt, consider using publicly available data for examples.

# Process to create a new figure:

1. Clone the viz-library repository. 

2. [R FIGURES ONLY:] If you are working on an R figure, open viz-library.Rproj and work within the project.

3. Document data source:
   - If data cannot be accessed via the web, save a csv file under viz-library/data with corresponding name
   - Add entry in viz-library/data/README.md to specify name and source of dataset.  This is an ongoing list of data sets that we are using for the figures.

4. Create new figure folder:
   - Navigate to folder corresponding to relevant programming language folder (R-examples, SAS-examples, etc.)
   - Choose a folder name by combining the next available 3 digit number, plot type, and graphics library
         - If you are creating an existing figure using a different library, you may reuse the folder number
   - Example folder names: 001-density-lattice, 001-density-ggplot, 032-scatter-sgplot


5. Create folder files:
   - *Code*: Save the code file and ensure it has the same name as parent folder. Code file extension reflects relevant programming software (.sas file, .R file, etc).  Code sources data from the web or from a graphics library. Code should be commented and indented appropriately.  Features highlighted by the README should be commented in the code. 

   - *Image*: Save the final image of the plot saved as a .PNG.  Image file should have the same name as parent folder.  

   - *Tags*: List tags separated by commas within a .txt file.  Text file has name as parent folder except with "_tags" appended on the end (001-density-lattice_tags.txt).  Tags should be 1 or 2 word phrases that describe features of the plot.

   - *README.md*: Document figure within a markdown file called README.md.  Order of README:
         - Title
         - Author & date
         - Image of plot (direct pull from the PNG file)
         - Description of plot
         - Key features of plot 
         - Code for plot (direct copy/paste from the code file)

6. Push your work to the repo.