## Format

The script operates under the assumption that each code cell in the notebook represents a "stage" for the dvc pipeline. An exception
is the first code cell, which can either be interpreted as a stage or as an import cell. 


Before each code cell, add a markdown cell directly above it which will contain the name of the stage which the code cell represents.
The format of the markdown cell should be *stage* {} with the name of the stage afterwards. All code cells must have a corresponding
markdown cell above it with the stage name except for the first code cell. If you choose not to provide a stage name for that cell,
it will be treated as an import cell and no stage will be created for it. However, if there is any code in the import cell that
are not import statements, an exceptionn will be thrown. Note that even if you chose to make the first code cell an import cell by 
not providing it a stage name, it is still ok for there to be import statements in other code cells. 

## Example

This notebook is an example where the first code cell is treated as an import cell, and all other code cells are labeled with a markdown cell above specifying the stage name plus any additional specifications.

This notebook is an example where the first code cell is not treated as an import cell such that all code cells are treated as a stage in the pipeline.
