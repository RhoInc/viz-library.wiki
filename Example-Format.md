# Overview

Creating a viz-library example is straight forward. Just save your visualization as a webpage (`.html`) or an image (`.jpg`, `.jpeg` or `.png`) and then create a `package.json` that describes the key components of the visualization. 

# package.json specifications

Each example folder should have a [package.json](https://docs.npmjs.com/files/package.json) file which is  used to format the header for the example when the viz-library website is created (via `npm run build`). The parameters for the `package.json` used in the process are:

- [homepage](https://docs.npmjs.com/files/package.json#main) *(required)* - The path to your example that they user should see when the page is loaded. This can be an image or an html file.
- [main](https://docs.npmjs.com/files/package.json#main) *(required)*: The path the script that created your working example. Most typically an R or js file in our case. 
- [name](https://docs.npmjs.com/files/package.json#name) *(required)* - A short name for your example
- [version](https://docs.npmjs.com/files/package.json#version) *(required)* - use semantic versioning for each example. 
- label - A nicely formatted version of `name` above (e.g. "simple-barchart" -> "Simple Barchart"). *Note that this is a custom field that isn't in the npm package.json spec*
- [license](https://docs.npmjs.com/files/package.json#people-fields-a)
- [author](https://docs.npmjs.com/files/package.json#people-fields-author-contributors) 
- [description](https://docs.npmjs.com/files/package.json#description)
- [keywords](https://docs.npmjs.com/files/package.json#keywords) - include the programming language(s) (e.g. "R" or "js") 
- [dependencies](https://docs.npmjs.com/files/package.json#dependencies) - Links to any npm packages used to create the example
- rDependencies - References to any r packages used to create the example.  *Note that this is a custom field that isn't in the npm package.json spec, but follows the typical name:version format for npm dependencies.*
- dataDependencies - Array to data files used to create the example.  *Note that this is a custom field that isn't in the npm package.json spec, but uses a simple array of data paths instead of the typical name:version format for npm dependencies.*

# Example package.json

A typical `pacakge.json` for an example might look like this: 
```
{
  "homepage":"./example.html",
  "main": "simpleBarChart.js",
  "name": "simple-barchart-webcharts",
  "version": "1.0.0",
  "description": "This is a simple bar chart showing counts of medals won by country at the 2012 summer Olympics. Made with Webcharts.",
  "author": "Rho, Inc.",
  "license": "MIT",
  "keywords":["javascript","interactive","bar chart"],
  "dependencies": {
    "d3": "~3",
    "webcharts":"~1"
  },
  "dataDependecies":["./OlympicMedals2012.csv"]
}
```
