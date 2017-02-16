#Build Proccess
`npm run build` scrapes data from the examples saved in `viz-library` and then creates web pages using a simple template. In particular, it does the following: 

- Scrapes metadata for each example folder and saves it [here](https://github.com/RhoInc/viz-library/blob/master/util/web/data/examples.js).
- Creates a thumbnail (`thumb.png`) for each example folder that (a) doesn't have `thumb.png` and (b) has at least one image file.
- Creates an `index.html` file for each example folder that doesn't contain the following text in it's README.md: `[comment]: <> (---NO AUTO INDEX---)`. **This overwrites old `index.html` files**
- Creates an overall `index.html` file for in the root project directory that links to the examples accessible [here](https://rhoinc.github.io/viz-library/)

