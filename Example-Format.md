#Overview
Requirements for each of the 5 components of an example is provided below. 

#Example Requirements

## README.md

The readme.md file has the most strict requirements. Readme.md files in each example folder are required to use the header template described below. Additional information can be added beneath the header at the example owner's discretion. The standard header facilitates the automatic creation of the [index page](https://rhoinc.github.io/viz-library/) that allows users to browse all examples with filters on language, library, etc. 

The readme is also used to automatically create an `index.html` file for each example. **This will overwrite an existing `index.html` file.** If you do *not* want the `index.html` file to be automatically created, just put the following line somewhere in the readme.md: `[comment]: <> (---NO AUTO INDEX---)`.

There are 7 fields in the standard README.md header for a given example: 

1. Title - Name of the example.
2. Languages - Programming languages used.
3. Libraries - Primary libraries used.
4. Description - Short description.
7. Tags - comma-separated list of tags. 
5. Data - location of the data file. 
6. Code - comma-separated list of source code files.
7. Results - location of the results file.

For example, here is the header for [project 0001](https://github.com/RhoInc/viz-library/blob/master/examples/0001-density-lattice/README.md)

```md

**Title:** Density Plot 

**Languages:** R

**Libraries:** lattice

**Description:** Customized density plot created using lattice combining paneling, grouping, custom annotations and some simple data manipulation.

**Data:** https://cdn.rawgit.com/RhoInc/viz-library/master/examples/0000-sample-data/ChickWeight.csv

**Code:** 0001-density-lattice.R

**Results:** 0001-density-lattice.png

**Tags:** density plot, lattice, r, groups, means, annotated, faceted  

[comment]: <> (---END OF HEADER---)

```

Example creators can add more markdown content describing the chart after `[comment]: <> (---END OF HEADER---)` line. 

## Example output

A single file providing the output for the example should be provided by the user. The file can be either a webpage (`example.html`) or an image (`example.png`). 

## Code

A single file containing the code to create the example should be saved in the folder. For now, there are no naming requirements, the library, just looks for a the first file with one of the following extensions:
- r
- js
- sas

##index.html

A file pulling together all of the details about an example including the readme description, example output and code. Can be compiled by the example owner (just put `Generate Index: false` in the readme header) or created automatically when [building]() the viz library pages. 

##thumbnail.jpg

A 200x100 pixel thumbnail for the examples home page. Will be created automatically an image file (.png or .jpg) exists and `thumbnail.png` does not. 
