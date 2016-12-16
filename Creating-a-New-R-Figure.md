## Process to create a new figure:

1. Clone the viz-library repository.  Make a new branch. 

2. Open viz-library.Rproj and work within the project.

3. Document data source:
   - If data cannot be accessed via the web, save a csv file under viz-library/data with corresponding name.
   - Add entry in viz-library/data/README.md to specify name and source of dataset.  This is an ongoing list of data sets that we are using for the figures.

4. Create new figure folder:
   - Decide on a name for your figure.  Figure name can be multiple words separated by '-'.
   - Run the following code in your R console: 

     ```r
     source('scripts/createFigure.R')
     createFigure('my-new-figure')
     ```

5. Edit R file and generate PNG, tags, and README.md
   - Navigate to your new folder.
          - If not sourcing data from the web, save your data file in the folder.
   - Open the R file.  
   - Edit the yaml header.
   - Replace the figure dummy code with your own. (Please DO NOT delete the comments "Figure code" and "Save Figure").  Be sure to comment your code as appropriate.
   - Save the R file, then run the full code.  **Be sure to save the file first.**

6. Push your work to the branch.  Create a new pull request.